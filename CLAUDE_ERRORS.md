# Rapport d'Audit : Les erreurs fatales de Claude sur le Bot de Trading Solana

Ce document a pour but de lister de manière exhaustive les erreurs de conception, de logique et d'architecture commises par l'IA (Claude) lors de la création de ce bot.

En l'état, **ce code est programmé pour perdre de l'argent**. Il ignore les réalités fondamentales du trading sur la blockchain Solana, notamment la volatilité extrême des memecoins, les attaques MEV, et les coûts réels des transactions.

Voici pourquoi le bot vide votre portefeuille :

---

## 1. L'erreur la plus grave : Le calcul du Prix d'Entrée (Entry Price) est faussé

Dans la fonction `performSwap` (à l'achat), le bot enregistre la position de cette manière :

```javascript
this.positions.set(token.token.mint, {
  // ...
  entryPrice: token.pools[0].price.quote, // ERREUR FATALE
  amount: tokenAmount,
  // ...
});
```

**Pourquoi c'est une catastrophe :**
Claude enregistre le prix "théorique" fourni par l'API *avant* même que la transaction ne soit exécutée sur la blockchain. Or, sur les DEX (comme Raydium ou Pumpfun), l'achat d'un token modifie son prix (Price Impact), et vous subissez toujours un **Slippage** (glissement de prix).
Dans la réalité, vous achetez toujours le token *plus cher* que le prix affiché.

**Conséquence :** Le bot croit que vous avez acheté à un prix `X`. Le prix monte légèrement. Le bot calcule un profit basé sur `X` et vend. Mais en réalité, vous aviez acheté à `X + 15%` à cause du slippage. **Le bot vend à perte tout en affichant un faux profit dans les logs.**

**La correction exigée :** Le vrai prix d'entrée doit être calculé en divisant le montant exact de SOL dépensé par la quantité exacte de tokens reçus dans le wallet (`amount of SOL / tokenAmount`).

## 2. Le PnL est illusoire : Omission totale des frais de réseau (Fees & Tips)

Le bot est configuré pour payer des `priorityFee` et des tips Jito (`tip: 0.0001`). Cependant, **ces coûts ne sont absolument pas déduits lors du calcul du PnL.**

```javascript
const pnl = (exitPrice - position.entryPrice) * position.amount;
```

**Pourquoi c'est une catastrophe :**
Sur des petits trades (ex: swap de 0.05 SOL ou 0.1 SOL), les frais de priorité et les tips Jito représentent un pourcentage non négligeable. Si le bot fait un "profit" brut de 0.0005 SOL sur la fluctuation du token, mais qu'il a payé 0.001 SOL en frais d'achat et 0.001 SOL en frais de vente, vous êtes en déficit total. Claude vous affiche un `PnL: (+2.50%)` en vert dans la console, alors que votre solde de SOL diminue.

## 3. Des délais (Sleeps) suicidaires sur Solana

Dans la méthode `getWalletAmount()`, l'IA a écrit ceci :

```javascript
async getWalletAmount(wallet, mint, retries = 3) {
  await sleep(5000); // 5 SECONDES DE PAUSE INUTILE !
  // ...
  if (attempt < retries) {
    await sleep(10000); // 10 SECONDES DE PAUSE EN CAS D'ECHEC !
  }
}
```

**Pourquoi c'est une catastrophe :**
Le temps de bloc sur Solana est de 400 millisecondes. Une transaction confirmée apparaît presque instantanément.
En obligeant le bot à attendre **5 secondes avant de vérifier la balance**, et ce en bloquant l'enregistrement de la position en mémoire, l'IA laisse le bot aveugle pendant 5 secondes après un achat.
Sur des lancements de memecoins, 5 secondes suffisent pour que le token fasse un +100% suivi d'un -90% (rugpull). Le bot rate les opportunités de vente rapide à cause de ces `sleep()` codés comme s'il s'agissait du réseau Bitcoin.

## 4. Gestion catastrophique du solde lors de la vente

Quand le bot décide de vendre, il exécute ceci :

```javascript
const currentAmount = await this.getWalletAmount(
  this.keypair.publicKey.toBase58(),
  tokenMint
);
if (currentAmount !== null && currentAmount > 0) {
  this.sellingPositions.add(tokenMint);
  this.performSwap(tokenData, false) // ...
```

**Pourquoi c'est une catastrophe :**
Pour vérifier si vous avez encore le token avant de le vendre, le bot appelle `getWalletAmount`... qui contient le fameux `sleep(5000)` !
Cela signifie qu'au moment exact où le token atteint le Stop Loss ou le Take Profit, **le bot attend 5 secondes complètes** avant d'envoyer la transaction de vente. Sur un marché volatile, le token a le temps de s'effondrer à zéro avant que la vente ne soit envoyée.

## 5. Vulnérabilité aux attaques MEV (Sandwich Attacks)

Le bot se repose aveuglément sur un paramètre `SLIPPAGE` fixe configuré dans le `.env`.
Sur Solana, si vous mettez un slippage élevé (ex: 15% ou 20%) pour garantir que la transaction passe sur un token très volatile, les bots MEV vont repérer votre transaction dans la mempool, acheter juste avant vous pour faire monter le prix artificiellement, et revendre juste après vous (Sandwich Attack). Vous absorberez systématiquement le prix le plus défavorable possible. Bien qu'il y ait une option Jito, son implémentation n'est pas utilisée de manière stricte pour "bypasser" la mempool publique avec des transactions 100% privées.

## 6. Saturations de l'API (Rate Limiting) inévitables dans `index.js`

Dans `index.js`, la méthode `positionMonitor` fait des requêtes HTTP pour vérifier le prix de chaque token en portefeuille :

```javascript
const positionPromises = Array.from(this.positions.keys()).map(
  (tokenMint) => this.checkAndSellPosition(tokenMint)
);
await Promise.allSettled(positionPromises);
```

Si le bot détient 10 tokens, il tire 10 requêtes HTTP simultanées à chaque intervalle (`monitorInterval`). Très rapidement, l'API SolanaTracker renverra des erreurs 429 (Rate Limit Exceeded), le bot ne recevra plus les prix, le monitoring s'arrêtera, et les tokens s'effondreront sans que le bot ne les vende.
(C'est pourquoi l'approche `websocket.js` est meilleure, mais elle souffre toujours des erreurs de logique PnL et de `sleep` mentionnées plus haut).

## Conclusion pour Claude

Claude, ton code est un bon "Proof of Concept" pour interagir avec une API, mais c'est un **désastre financier** pour une utilisation en monde réel.
Tu as codé un bot théorique qui vit dans un monde sans slippage, sans taxes réseau, et où le temps s'arrête pendant 5 secondes à chaque appel de fonction.
Un bot de trading algorithmique ne peut pas se baser sur des données de prix pré-transactionnelles pour évaluer sa rentabilité post-transactionnelle. Il est impératif de revoir l'intégralité du moteur de calcul d'état et d'exécution pour le lier aux valeurs réelles de la blockchain et non aux valeurs d'une API.