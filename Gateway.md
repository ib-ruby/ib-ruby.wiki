__`IB::Gateway`__ stores requested data in an in-line database.
Upon initialization, it detects active accounts and stores them in a thread safe array. 

## Active Accounts

Anything is build around User-Accounts. 

These are provided through
``` ruby
> G.active_accounts
```
`Active Accounts` are `connected`. Thus 
``` ruby
> G.active_accounts.each &:disconnect! 
> #or
> G.active_accounts.each{|a| a.update_attribute :connected, false } 
```
inhibits User-Accounts from processing by the __`IB::Gateway`__.
## Workflow

The Gateway aims to provide an intuitive interface for placement and managing Orders. 

``` ruby
> the_contract =  IB::Symbols::Stocks.msft  # Microsoft
> the_order    =  Limit.order size: 100, price: the_contract.market_price - 1 
> the_account  =  G.active_accounts.first
```
The general procedure for order-tasks:
``` ruby
> the_account.{ preview | place | modify | reverse | close } order: the_order, contract: the_contract
```
*`Notice:`*  The order-object is updated in the process. It's OK to use the same order-object for each step. Then the history is kept in `OrderState`-Objects. But *never* use the same order object for different users. 


## Access within a Script
Just require `ib-gateway` instead of `ib-ruby`.

Typical setup:
```ruby
require 'bundler/setup'
require 'ib-gateway'

TWS= 'tws:7496' # or 'localhost'  

IB::Gateway.new host: TWS , client_id:1134

if ( ib = IB::Gateway.tws).present?
  (...)
else
  puts 'No TWS'
end
```
## Interactive Shell


Analogous to the [console](Console) script that enables experiments with `IB::Connection`  calling `./gateway.rb`« in the »bin« directory opens an interactive console with `IB::Gateway` preloaded.
```ruby
-------------------- initialize --------------------
Connected to server, version: 137,
 connection time: 2018-04-07 17:10:44 +0000 local, 2018-04-07T17:10:44+00:00 remote.
new demo_advisor detected => DF167347
new demo_user detected => DU167348
new demo_user detected => DU167349
Got next valid order id: 1.
DU167348 => Count of AccountValues: 218 
DU167349 => Count of AccountValues: 218 
Connection established on Port  4002, client_id 3000 used

----> G    points to the Gateway-Instance
----> C    points to the Connection-Instance

---------------------------------------------
> G.active_accounts.account
 => ["DU167348", "DU167349"] 
> G.advisor.to_human
 => "<Account: account: DF167347 connected: true created_at: 2018-04-07 17:10:44 +0000>" 

```
`Contracts`, `Account-` and `PortfolioValues` are fetched automatically upon connection and assigned to the account-objects
```ruby
> G.active_accounts.first.contracts.to_human
 => ["<Stock: BLUE EUR>", "<Stock: CBA AUD>", "<Stock: CIEN USD>", "<Stock: CSCO USD>", "<Stock: DBA USD>", "<Stock: DBB USD>", "<Stock: GE USD>", "<Option: GOOG 20190118 call 1130.0 SMART USD>", "<Option: GOOG 20190118 call 1150.0 SMART USD>", "<Option: GOOG 20190118 call 1170.0 SMART USD>", "<Stock: LHA EUR>", "<Stock: NEU USD>", "<Stock: WFC USD>", "<Stock: WMT USD>"] 
> G.active_accounts[0].account_values.to_human
 => ["<AccountType=INDIVIDUAL >", "<AccountCode=DU167348 >", "<AccountReady=true >", "<Cushion=0.848689 >", "<DayTradesRemaining=-1 >", "<DayTradesRemainingT+1=-1 >", "<DayTradesRemainingT+2=-1 >", "<DayTradesRemainingT+3=-1 >", "<DayTradesRemainingT+4=-1 >", "<Leverage-S=0.66 >", "<LookAheadNextChange=1523170800 >", "<SegmentTitle-C=UK Commodities >", "<SegmentTitle-S=UK Securities >", "<TradingType-S=STKNOPT >", "<WhatIfPMEnabled=true >", "<AccruedCash=0 EUR>", "<AccruedCash-C=0.00 EUR>", "<AccruedCash-S=43.21 EUR>", "<AccruedDividend=0.00 EUR>", "<AccruedDividend-C=0.00 EUR>", "<AccruedDividend-S=0.00 EUR>", "<AvailableFunds=773914.85 EUR>", "<AvailableFunds-C=30112.08 EUR>", "<AvailableFunds-S=743802.78 EUR>", "<Billable=0.00 EUR>", "<Billable-C=0.00 EUR>", "<Billable-S=0.00 EUR>", "<BuyingPower=3095659.42 EUR>", "<EquityWithLoanValue=931216.79 EUR>", "<EquityWithLoanValue-C=30112.08 EUR>", "<EquityWithLoanValue-S=901104.72 EUR>", "<ExcessLiquidity=790805.85 EUR>", "<ExcessLiquidity-C=30112.08 EUR>", "<ExcessLiquidity-S=760693.78 EUR>", "<FullAvailableFunds=773914.85 EUR>", "<FullAvailableFunds-C=30112.08 EUR>", "<FullAvailableFunds-S=743802.78 EUR>", "<FullExcessLiquidity=790805.85 EUR>", "<FullExcessLiquidity-C=30112.08 EUR>", "<FullExcessLiquidity-S=760693.78 EUR>", "<FullInitMarginReq=157301.94 EUR>", "<FullInitMarginReq-C=0.00 EUR>", "<FullInitMarginReq-S=157301.94 EUR>", "<FullMaintMarginReq=140723.89 EUR>", "<FullMaintMarginReq-C=0.00 EUR>", "<FullMaintMarginReq-S=140723.89 EUR>", "<GrossPositionValue=593767.47 EUR>", "<GrossPositionValue-S=593767.47 EUR>", "<Guarantee=0.00 EUR>", "<Guarantee-C=0.00 EUR>", "<Guarantee-S=0.00 EUR>", "<IndianStockHaircut=0.00 EUR>", "<IndianStockHaircut-C=0.00 EUR>", "<IndianStockHaircut-S=0.00 EUR>", "<InitMarginReq=157301.94 EUR>", "<InitMarginReq-C=0.00 EUR>", "<InitMarginReq-S=157301.94 EUR>", "<LookAheadAvailableFunds=773914.85 EUR>", "<LookAheadAvailableFunds-C=30112.08 EUR>", "<LookAheadAvailableFunds-S=743802.78 EUR>", "<LookAheadExcessLiquidity=790805.85 EUR>", "<LookAheadExcessLiquidity-C=30112.08 EUR>", "<LookAheadExcessLiquidity-S=760693.78 EUR>", "<LookAheadInitMarginReq=157301.94 EUR>", "<LookAheadInitMarginReq-C=0.00 EUR>", "<LookAheadInitMarginReq-S=157301.94 EUR>", "<LookAheadMaintMarginReq=140723.89 EUR>", "<LookAheadMaintMarginReq-C=0.00 EUR>", "<LookAheadMaintMarginReq-S=140723.89 EUR>", "<MaintMarginReq=140723.89 EUR>", "<MaintMarginReq-C=0.00 EUR>", "<MaintMarginReq-S=140723.89 EUR>", "<NetLiquidation=931796.83 EUR>", "<NetLiquidation-C=30112.08 EUR>", "<NetLiquidation-S=901684.75 EUR>", "<NetLiquidationUncertainty=0.00 EUR>", "<PASharesValue=0.00 EUR>", "<PASharesValue-C=0.00 EUR>", "<PASharesValue-S=0.00 EUR>", "<PostExpirationExcess=0.00 EUR>", "<PostExpirationExcess-C=0.00 EUR>", "<PostExpirationExcess-S=0.00 EUR>", "<PostExpirationMargin=0.00 EUR>", "<PostExpirationMargin-C=0.00 EUR>", "<PostExpirationMargin-S=0.00 EUR>", "<PreviousDayEquityWithLoanValue=841564.14 EUR>", "<PreviousDayEquityWithLoanValue-S=841564.14 EUR>", "<RegTEquity=901417.67 EUR>", "<RegTEquity-S=901417.67 EUR>", "<RegTMargin=261261.36 EUR>", "<RegTMargin-S=261261.36 EUR>", "<SMA=687281.03 EUR>", "<SMA-S=687281.03 EUR>", "<TotalCashValue=419643.36 EUR>", "<TotalCashValue-C=30112.08 EUR>", "<TotalCashValue-S=389531.28 EUR>", "<TotalDebitCardPendingCharges=0.00 EUR>", "<TotalDebitCardPendingCharges-C=0.00 EUR>", "<TotalDebitCardPendingCharges-S=0.00 EUR>", "<Currency=AUD AUD>", "<CashBalance=-69285 AUD>", "<TotalCashBalance=-69285 AUD>", "<AccruedCash=0 AUD>", "<StockMarketValue=73733 AUD>", "<OptionMarketValue=0 AUD>", "<FutureOptionValue=0 AUD>", "<FuturesPNL=0 AUD>", "<NetLiquidationByCurrency=4448 AUD>", "<UnrealizedPnL=-5948 AUD>", "<RealizedPnL=0 AUD>", "<ExchangeRate=0.6250286 AUD>", "<FundValue=0 AUD>", "<NetDividend=0 AUD>", "<MutualFundValue=0 AUD>", "<MoneyMarketFundValue=0 AUD>", "<CorporateBondValue=0 AUD>", "<TBondValue=0 AUD>", "<TBillValue=0 AUD>", "<WarrantValue=0 AUD>", "<FxCashBalance=0 AUD>", "<AccountOrGroup=DU167348 AUD>", "<RealCurrency=AUD AUD>", "<IssuerOptionValue=0 AUD>", "<Currency=BASE BASE>", "<CashBalance=419643 BASE>", "<TotalCashBalance=419643 BASE>", "<AccruedCash=43 BASE>", "<StockMarketValue=511843 BASE>", "<OptionMarketValue=267 BASE>", "<FutureOptionValue=0 BASE>", "<FuturesPNL=0 BASE>", "<NetLiquidationByCurrency=931797 BASE>", "<UnrealizedPnL=95532 BASE>", "<RealizedPnL=0 BASE>", "<ExchangeRate=1.00 BASE>", "<FundValue=0 BASE>", "<NetDividend=0 BASE>", "<MutualFundValue=0 BASE>", "<MoneyMarketFundValue=0 BASE>", "<CorporateBondValue=0 BASE>", "<TBondValue=0 BASE>", "<TBillValue=0 BASE>", "<WarrantValue=0 BASE>", "<FxCashBalance=0 BASE>", "<AccountOrGroup=DU167348 BASE>", "<RealCurrency=BASE BASE>", "<IssuerOptionValue=0 BASE>", "<Currency=EUR EUR>", "<CashBalance=16368 EUR>", "<TotalCashBalance=16368 EUR>", "<StockMarketValue=277532 EUR>", "<OptionMarketValue=0 EUR>", "<FutureOptionValue=0 EUR>", "<FuturesPNL=0 EUR>", "<NetLiquidationByCurrency=293900 EUR>", "<UnrealizedPnL=105383 EUR>", "<RealizedPnL=0 EUR>", "<ExchangeRate=1.00 EUR>", "<FundValue=0 EUR>", "<NetDividend=0 EUR>", "<MutualFundValue=0 EUR>", "<MoneyMarketFundValue=0 EUR>", "<CorporateBondValue=0 EUR>", "<TBondValue=0 EUR>", "<TBillValue=0 EUR>", "<WarrantValue=0 EUR>", "<FxCashBalance=0 EUR>", "<AccountOrGroup=DU167348 EUR>", "<RealCurrency=EUR EUR>", "<IssuerOptionValue=0 EUR>", "<Currency=JPY JPY>", "<CashBalance=-769518 JPY>", "<TotalCashBalance=-769518 JPY>", "<AccruedCash=0 JPY>", "<StockMarketValue=0 JPY>", "<OptionMarketValue=0 JPY>", "<FutureOptionValue=0 JPY>", "<FuturesPNL=0 JPY>", "<NetLiquidationByCurrency=-769518 JPY>", "<UnrealizedPnL=0 JPY>", "<RealizedPnL=0 JPY>", "<ExchangeRate=0.0076143 JPY>", "<FundValue=0 JPY>", "<NetDividend=0 JPY>", "<MutualFundValue=0 JPY>", "<MoneyMarketFundValue=0 JPY>", "<CorporateBondValue=0 JPY>", "<TBondValue=0 JPY>", "<TBillValue=0 JPY>", "<WarrantValue=0 JPY>", "<FxCashBalance=0 JPY>", "<AccountOrGroup=DU167348 JPY>", "<RealCurrency=JPY JPY>", "<IssuerOptionValue=0 JPY>", "<Currency=USD USD>", "<CashBalance=555686 USD>", "<TotalCashBalance=555686 USD>", "<AccruedCash=53 USD>", "<StockMarketValue=231179 USD>", "<OptionMarketValue=328 USD>", "<FutureOptionValue=0 USD>", "<FuturesPNL=0 USD>", "<NetLiquidationByCurrency=787247 USD>", "<UnrealizedPnL=-7533 USD>", "<RealizedPnL=0 USD>", "<ExchangeRate=0.8141997 USD>", "<FundValue=0 USD>", "<NetDividend=0 USD>", "<MutualFundValue=0 USD>", "<MoneyMarketFundValue=0 USD>", "<CorporateBondValue=0 USD>", "<TBondValue=0 USD>", "<TBillValue=0 USD>", "<WarrantValue=0 USD>", "<FxCashBalance=0 USD>", "<AccountOrGroup=DU167348 USD>", "<RealCurrency=USD USD>", "<IssuerOptionValue=0 USD>"]

> puts G.active_accounts.portfolio_values.to_human.join("\n")
<PortfolioValue: DU167348 Pos=720 @ 16.365;Value=11782.87;PNL=-4520.41 unrealized;<Stock: BLUE EUR SBF>
<PortfolioValue: DU167348 Pos=812 @ 31.31;Value=25423.64;PNL=6199.54 unrealized;<Stock: CIEN USD NYSE>
<PortfolioValue: DU167348 Pos=44 @ 47.03;Value=2069.32;PNL=1125.52 unrealized;<Stock: CSCO USD NASDAQ>
<PortfolioValue: DU167348 Pos=1366 @ 17.059;Value=23302.32;PNL=-11281.23 unrealized;<Stock: DBA USD ARCA>
<PortfolioValue: DU167348 Pos=-1 @ 15.662;Value=-15.66;PNL=1.97 unrealized;<Stock: DBB USD ARCA>
<PortfolioValue: DU167348 Pos=100 @ 60.174;Value=6017.4;PNL=-437.76 unrealized;<Stock: J36 USD SGX>
<PortfolioValue: DU167348 Pos=1 @ 397.939;Value=397.94;PNL=120.95 unrealized;<Stock: NEU USD NYSE>
<PortfolioValue: DU167348 Pos=100 @ 57.35;Value=5735.0;PNL=439.0 unrealized;<Stock: WFC USD NYSE>
<PortfolioValue: DU167349 Pos=48 @ 98.83;Value=4743.84;PNL=1816.32 unrealized;<Stock: ALB USD NYSE>
<PortfolioValue: DU167349 Pos=740 @ 16.365;Value=12110.17;PNL=-4637.96 unrealized;<Stock: BLUE EUR SBF>
<PortfolioValue: DU167349 Pos=1032 @ 71.975;Value=74278.62;PNL=-7624.45 unrealized;<Stock: CBA AUD ASX>
<PortfolioValue: DU167349 Pos=28 @ 31.31;Value=876.68;PNL=212.92 unrealized;<Stock: CIEN USD NYSE>
<PortfolioValue: DU167349 Pos=51 @ 47.03;Value=2398.53;PNL=1304.58 unrealized;<Stock: CSCO USD NASDAQ>
<PortfolioValue: DU167349 Pos=1264 @ 71.61;Value=90515.04;PNL=8205.06 unrealized;<Stock: D USD NYSE>
<PortfolioValue: DU167349 Pos=273 @ 17.059;Value=4657.05;PNL=-1636.96 unrealized;<Stock: DBA USD ARCA>
<PortfolioValue: DU167349 Pos=-240 @ 12.35;Value=-2964.0;PNL=3043.49 unrealized;<Stock: GE USD NYSE>
<PortfolioValue: DU167349 Pos=5146 @ 22.08;Value=113623.68;PNL=34469.81 unrealized;<Stock: LHA EUR IBIS>
<PortfolioValue: DU167349 Pos=223 @ 55.96;Value=12479.08;PNL=3199.08 unrealized;<Stock: NTR USD NYSE>
<PortfolioValue: DU167349 Pos=-100 @ 32.75;Value=-3275.0;PNL=139.79 unrealized;<Stock: T USD NYSE>
```
___notice:__ The method `#to_human` is aliased with `#to_s`, thus `puts G.active_accounts.portfolio_values.join("\n")` prints the same output._