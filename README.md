# The Floor

A mini stock exchange built in Python by Cole Snell and Chase Watkins for BTE320 at UMiami.

Traders send buy and sell orders. The Floor keeps an order book, matches a buyer and a seller when their prices meet, moves the cash and shares between them, and ends with a Pandas report on the trading session.

## How to run it
1. Open `trading_floor.ipynb` in Google Colab.
2. Click **Runtime -> Run all**.
3. The live demo is the last section of the notebook.

## How it works
| Part | What it does | Python concepts |
|---|---|---|
| `Trader` | One trader's account: name, cash and shares | Classes, private attributes (encapsulation) |
| `Order`, `LimitOrder`, `MarketOrder` | Buy and sell instructions, sorted by best price and then arrival time | Inheritance, polymorphism, `__lt__`, exceptions |
| `OrderBook` | Holds the orders waiting to trade and prints the book | Lists, sorting, `__str__` |
| `Exchange` | Checks each order and matches buyers with sellers | Inheritance, recursion, `assert` |
| `trade_report` | Trade log, VWAP, volume by trader and a price chart | Pandas, matplotlib |

## Speed (Big O)
When an order has to wait, its side of the book is re-sorted: O(n log n) for n waiting orders. Filling an incoming order looks at one waiting order per recursive call, so it is O(n) in the worst case. A real exchange would use a faster data structure, but this is plenty fast for a classroom market.
