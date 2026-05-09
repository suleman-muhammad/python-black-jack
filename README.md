# Blackjack 🃏

A console-based Blackjack game built in Python with full casino rules — Hit, Stand, Split, Double Down, and a betting system with balance tracking.

## 🎮 How to Play

```bash
python black_jack.py
```

You start with a balance of $200. Place your bet, get dealt two cards, and try to beat the dealer without going over 21.

## 🃑 Game Features

- **Hit** — Draw another card from the deck.
- **Stand** — Keep your current hand and let the dealer play.
- **Split** — If your first two cards match, split them into two separate hands, each with its own bet.
- **Double Down** — Available when your hand totals 9–11. Doubles your bet and draws exactly one more card.
- **Ace Handling** — Aces count as 11 unless that would bust you, then they count as 1.
- **Dealer AI** — Dealer must hit on anything below 17 and stand on 17 or above.

## ⚙️ How It Works

- **Deck** — 4 standard decks (52 cards) shuffled together.
- **Betting** — Place any bet within your current balance. Winning pays 2x your bet, ties return your bet.
- **Split Play** — Each hand is played independently. Wins and losses are calculated per hand.
- **Session Stats** — Tracks games played, wins, losses, ties, and running balance across rounds.

## 🛠️ Tech

- **Language:** Python 3
- **Dependencies:** None (standard library only)