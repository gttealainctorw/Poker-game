# 🃏 Royal Poker — Texas Hold'em + Monte Carlo Simulator

A fully playable Texas Hold'em poker game built in vanilla JavaScript, featuring a real-time Monte Carlo probability engine that estimates each player's win chances after every round.

## ▶️ How to Play
1. Download `royal_poker.html`
2. Open it in any browser (Chrome, Firefox, Safari)
3. That's it — no install, no server, no dependencies

> Just one file. Double click and play.

## 🎮 Features
- ♠ Full Texas Hold'em: Pre-flop, Flop, Turn, River
- 🎲 2–6 players with custom names
- 💰 Chip system with betting, raising, calling and folding
- 👁 Private card reveal — each player peeks their hand in secret
- 📊 Real-time win probability bars powered by Monte Carlo simulation
- 🏆 Full hand ranking: Royal Flush down to High Card
- 📈 Round-by-round probability history shown at the end

## 🧠 How the Monte Carlo Engine Works
After each round, the engine runs ~700 random simulations of all possible remaining cards and counts how often each player wins.

$$\hat{P}(\text{win}) = \frac{1}{N} \sum_{i=1}^{N} \mathbf{1}[X_i = \text{win}]$$

By the Law of Large Numbers:

$$\hat{P} \xrightarrow{N \to \infty} P$$

The more simulations, the closer the estimate gets to the true probability.

## 📁 Files
```
royal_poker.html       # The entire game — download and open in browser
```

## 🛠 Tech Stack
- **Game:** Vanilla HTML + CSS + JavaScript (zero dependencies)
- **Probability engine:** Monte Carlo simulation (pure JS)

## 📜 License
MIT — free to use, modify and share.
