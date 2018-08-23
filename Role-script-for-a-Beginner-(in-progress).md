# Role script for a Beginner
With this script we want to make us familiar with 
* the basic contracts, market data and orders of IB.
* the ruby console.rb
* creating some simple scripts 

## API Read: Request Top Market Data
We want to get current market prices for some futures and stocks and check different error messages.

^ Symbol      ^ CL      ^
| Sec Type    | FUT     |
| Last Trade Date    | 201810     |
| Exchange    | NYMEX   |
| Comp.Exch.  | |
| Currency    | USD     |
OK

^ Symbol      ^ GC      ^
| Sec Type    | FUT     |
| Last Trade Date    | 201812     |
| Exchange    | NYMEX   |
| Comp.Exch.  | |
| Currency    | USD     |
OK

^ Symbol      ^ SI      ^
| Sec Type    | FUT     |
| Last Trade Date    | 201812     |
| Multiplies  | 5000   |
| Exchange    | NYMEX   |
| Comp.Exch.  | |
| Currency    | USD     |
OK

^ Symbol      ^ CL      ^
| Sec Type    | FUT     |
| Last Trade Date    | 201810     |
| Exchange    | NYMEX   |
| Comp.Exch.  | |
| Currency    | USD     |
OK

^ Symbol      ^ ES ^
| Sec Type    | FUT     |
| Last Trade Date    | 201812     |
| Exchange    | GLOBEX |
| Comp.Exch.  | |
| Currency    | USD     |
OK

^ Symbol      ^ ZB      ^
| Sec Type    | FUT     |
| Last Trade Date    | 201812     |
| Exchange    | ECBOT|
| Comp.Exch.  | |
| Currency    | USD     |
OK

^ Symbol      ^ ZC      ^
| Sec Type    | FUT     |
| Last Trade Date    | 201812     |
| Exchange    | ECBOT|
| Comp.Exch.  | |
| Currency    | USD     |
OK

^ Symbol      ^ ES ^
| Sec Type    | FOP     |
| Last Trade Date    | 20180921 |
| Strike | 2750 |
| Put/Call | Put |
| Exchange    | GLOBEX |
| Comp.Exch.  | |
| Currency    | USD     |
OK

^ Symbol      ^ TSLA ^
| Sec Type    | OPT |
| Last Trade Date    | 20180921 |
| Strike | 300 |
| Put/Call | Put |
| Exchange    | SMART |
| Comp.Exch.  | |
| Currency    | USD     |
OK

^ Symbol      ^ IBM     ^
| Sec Type    | STK     |
| Exchange    | SMART   |
| Comp.Exch.  | ISLAND  |
| Currency    | USD     |
10000003 354 Requested market data is not subscribed.Error&BEST/STK/Top&BEST/STK/Top

^ Symbol      ^ DAX^
| Sec Type    | IND|
| Exchange    | DTB|
| Comp.Exch.  | |
| Currency    | EUR |
10000013 354 Requested market data is not subscribed.Error&DTB/IND/Top&DTB/IND/Top

## API Read: Get the option chain 

^ Symbol      ^ LB ^
| Sec Type    | STK     |
| Exchange    | SMART   |
| Comp.Exch.  | ISLAND  |
| Currency    | USD     |

^ Symbol      ^ ES ^
| Sec Type    | FOP     |
| Last Trade Date    | 20180921 |
| Exchange    | GLOBEX |
| Comp.Exch.  | |
| Currency    | USD     |
OK

## API Write: Setup some simple orders

## API Read/Write: Script to show the price of the next monthly approx. 30 delta puts of IBM, let the user make his choice and place the order

* get monthly expiry in the time frame [30,60] days
* display the option ask/bid prices and delta of the option closest to 30 delta + 1 strike up + 1 strike down
* let the user make his choice
* place the limit order for mid price

## API Read: Get current orders and cancel / modify one combo order (strangle)

## API Read/Write: Script to place a 15 delta strangle limit order, monthly expiry, min DD days from now, of /CL

* get first monthly expiry after DD days
* display the option prices and delta of the P and C option closest to 15 delta + 1 strike up + 1 strike down (6 pairs)
* let the user make his choice
* place the limit order for mid price
* let the user modify the order price for the smallest tick size up/down
