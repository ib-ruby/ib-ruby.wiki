__`IB::Gateway`__ stores requested data in an in-line database.
Upon initialization, it detects active accounts and stores them in a thread safe array. 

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
DU167348 :: Requesting AccountData 
DU167348 => Count of AccountValues: 218 
DU167349 :: Requesting AccountData 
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
> G.active_accounts.first.account_values.to_human
 => ["<AccountType=INDIVIDUAL >", "<AccountCode=DU167348 >", "<AccountReady=true >", "<Cushion=0.848689 >", "<DayTradesRemaining=-1 >", "<DayTradesRemainingT+1=-1 >", "<DayTradesRemainingT+2=-1 >", "<DayTradesRemainingT+3=-1 >", "<DayTradesRemainingT+4=-1 >", "<Leverage-S=0.66 >", "<LookAheadNextChange=1523170800 >", "<SegmentTitle-C=UK Commodities >", "<SegmentTitle-S=UK Securities >", "<TradingType-S=STKNOPT >", "<WhatIfPMEnabled=true >", "<AccruedCash=0 EUR>", "<AccruedCash-C=0.00 EUR>", "<AccruedCash-S=43.21 EUR>", "<AccruedDividend=0.00 EUR>", "<AccruedDividend-C=0.00 EUR>", "<AccruedDividend-S=0.00 EUR>", "<AvailableFunds=773914.85 EUR>", "<AvailableFunds-C=30112.08 EUR>", "<AvailableFunds-S=743802.78 EUR>", "<Billable=0.00 EUR>", "<Billable-C=0.00 EUR>", "<Billable-S=0.00 EUR>", "<BuyingPower=3095659.42 EUR>", "<EquityWithLoanValue=931216.79 EUR>", "<EquityWithLoanValue-C=30112.08 EUR>", "<EquityWithLoanValue-S=901104.72 EUR>", "<ExcessLiquidity=790805.85 EUR>", "<ExcessLiquidity-C=30112.08 EUR>", "<ExcessLiquidity-S=760693.78 EUR>", "<FullAvailableFunds=773914.85 EUR>", "<FullAvailableFunds-C=30112.08 EUR>", "<FullAvailableFunds-S=743802.78 EUR>", "<FullExcessLiquidity=790805.85 EUR>", "<FullExcessLiquidity-C=30112.08 EUR>", "<FullExcessLiquidity-S=760693.78 EUR>", "<FullInitMarginReq=157301.94 EUR>", "<FullInitMarginReq-C=0.00 EUR>", "<FullInitMarginReq-S=157301.94 EUR>", "<FullMaintMarginReq=140723.89 EUR>", "<FullMaintMarginReq-C=0.00 EUR>", "<FullMaintMarginReq-S=140723.89 EUR>", "<GrossPositionValue=593767.47 EUR>", "<GrossPositionValue-S=593767.47 EUR>", "<Guarantee=0.00 EUR>", "<Guarantee-C=0.00 EUR>", "<Guarantee-S=0.00 EUR>", "<IndianStockHaircut=0.00 EUR>", "<IndianStockHaircut-C=0.00 EUR>", "<IndianStockHaircut-S=0.00 EUR>", "<InitMarginReq=157301.94 EUR>", "<InitMarginReq-C=0.00 EUR>", "<InitMarginReq-S=157301.94 EUR>", "<LookAheadAvailableFunds=773914.85 EUR>", "<LookAheadAvailableFunds-C=30112.08 EUR>", "<LookAheadAvailableFunds-S=743802.78 EUR>", "<LookAheadExcessLiquidity=790805.85 EUR>", "<LookAheadExcessLiquidity-C=30112.08 EUR>", "<LookAheadExcessLiquidity-S=760693.78 EUR>", "<LookAheadInitMarginReq=157301.94 EUR>", "<LookAheadInitMarginReq-C=0.00 EUR>", "<LookAheadInitMarginReq-S=157301.94 EUR>", "<LookAheadMaintMarginReq=140723.89 EUR>", "<LookAheadMaintMarginReq-C=0.00 EUR>", "<LookAheadMaintMarginReq-S=140723.89 EUR>", "<MaintMarginReq=140723.89 EUR>", "<MaintMarginReq-C=0.00 EUR>", "<MaintMarginReq-S=140723.89 EUR>", "<NetLiquidation=931796.83 EUR>", "<NetLiquidation-C=30112.08 EUR>", "<NetLiquidation-S=901684.75 EUR>", "<NetLiquidationUncertainty=0.00 EUR>", "<PASharesValue=0.00 EUR>", "<PASharesValue-C=0.00 EUR>", "<PASharesValue-S=0.00 EUR>", "<PostExpirationExcess=0.00 EUR>", "<PostExpirationExcess-C=0.00 EUR>", "<PostExpirationExcess-S=0.00 EUR>", "<PostExpirationMargin=0.00 EUR>", "<PostExpirationMargin-C=0.00 EUR>", "<PostExpirationMargin-S=0.00 EUR>", "<PreviousDayEquityWithLoanValue=841564.14 EUR>", "<PreviousDayEquityWithLoanValue-S=841564.14 EUR>", "<RegTEquity=901417.67 EUR>", "<RegTEquity-S=901417.67 EUR>", "<RegTMargin=261261.36 EUR>", "<RegTMargin-S=261261.36 EUR>", "<SMA=687281.03 EUR>", "<SMA-S=687281.03 EUR>", "<TotalCashValue=419643.36 EUR>", "<TotalCashValue-C=30112.08 EUR>", "<TotalCashValue-S=389531.28 EUR>", "<TotalDebitCardPendingCharges=0.00 EUR>", "<TotalDebitCardPendingCharges-C=0.00 EUR>", "<TotalDebitCardPendingCharges-S=0.00 EUR>", "<Currency=AUD AUD>", "<CashBalance=-69285 AUD>", "<TotalCashBalance=-69285 AUD>", "<AccruedCash=0 AUD>", "<StockMarketValue=73733 AUD>", "<OptionMarketValue=0 AUD>", "<FutureOptionValue=0 AUD>", "<FuturesPNL=0 AUD>", "<NetLiquidationByCurrency=4448 AUD>", "<UnrealizedPnL=-5948 AUD>", "<RealizedPnL=0 AUD>", "<ExchangeRate=0.6250286 AUD>", "<FundValue=0 AUD>", "<NetDividend=0 AUD>", "<MutualFundValue=0 AUD>", "<MoneyMarketFundValue=0 AUD>", "<CorporateBondValue=0 AUD>", "<TBondValue=0 AUD>", "<TBillValue=0 AUD>", "<WarrantValue=0 AUD>", "<FxCashBalance=0 AUD>", "<AccountOrGroup=DU167348 AUD>", "<RealCurrency=AUD AUD>", "<IssuerOptionValue=0 AUD>", "<Currency=BASE BASE>", "<CashBalance=419643 BASE>", "<TotalCashBalance=419643 BASE>", "<AccruedCash=43 BASE>", "<StockMarketValue=511843 BASE>", "<OptionMarketValue=267 BASE>", "<FutureOptionValue=0 BASE>", "<FuturesPNL=0 BASE>", "<NetLiquidationByCurrency=931797 BASE>", "<UnrealizedPnL=95532 BASE>", "<RealizedPnL=0 BASE>", "<ExchangeRate=1.00 BASE>", "<FundValue=0 BASE>", "<NetDividend=0 BASE>", "<MutualFundValue=0 BASE>", "<MoneyMarketFundValue=0 BASE>", "<CorporateBondValue=0 BASE>", "<TBondValue=0 BASE>", "<TBillValue=0 BASE>", "<WarrantValue=0 BASE>", "<FxCashBalance=0 BASE>", "<AccountOrGroup=DU167348 BASE>", "<RealCurrency=BASE BASE>", "<IssuerOptionValue=0 BASE>", "<Currency=EUR EUR>", "<CashBalance=16368 EUR>", "<TotalCashBalance=16368 EUR>", "<StockMarketValue=277532 EUR>", "<OptionMarketValue=0 EUR>", "<FutureOptionValue=0 EUR>", "<FuturesPNL=0 EUR>", "<NetLiquidationByCurrency=293900 EUR>", "<UnrealizedPnL=105383 EUR>", "<RealizedPnL=0 EUR>", "<ExchangeRate=1.00 EUR>", "<FundValue=0 EUR>", "<NetDividend=0 EUR>", "<MutualFundValue=0 EUR>", "<MoneyMarketFundValue=0 EUR>", "<CorporateBondValue=0 EUR>", "<TBondValue=0 EUR>", "<TBillValue=0 EUR>", "<WarrantValue=0 EUR>", "<FxCashBalance=0 EUR>", "<AccountOrGroup=DU167348 EUR>", "<RealCurrency=EUR EUR>", "<IssuerOptionValue=0 EUR>", "<Currency=JPY JPY>", "<CashBalance=-769518 JPY>", "<TotalCashBalance=-769518 JPY>", "<AccruedCash=0 JPY>", "<StockMarketValue=0 JPY>", "<OptionMarketValue=0 JPY>", "<FutureOptionValue=0 JPY>", "<FuturesPNL=0 JPY>", "<NetLiquidationByCurrency=-769518 JPY>", "<UnrealizedPnL=0 JPY>", "<RealizedPnL=0 JPY>", "<ExchangeRate=0.0076143 JPY>", "<FundValue=0 JPY>", "<NetDividend=0 JPY>", "<MutualFundValue=0 JPY>", "<MoneyMarketFundValue=0 JPY>", "<CorporateBondValue=0 JPY>", "<TBondValue=0 JPY>", "<TBillValue=0 JPY>", "<WarrantValue=0 JPY>", "<FxCashBalance=0 JPY>", "<AccountOrGroup=DU167348 JPY>", "<RealCurrency=JPY JPY>", "<IssuerOptionValue=0 JPY>", "<Currency=USD USD>", "<CashBalance=555686 USD>", "<TotalCashBalance=555686 USD>", "<AccruedCash=53 USD>", "<StockMarketValue=231179 USD>", "<OptionMarketValue=328 USD>", "<FutureOptionValue=0 USD>", "<FuturesPNL=0 USD>", "<NetLiquidationByCurrency=787247 USD>", "<UnrealizedPnL=-7533 USD>", "<RealizedPnL=0 USD>", "<ExchangeRate=0.8141997 USD>", "<FundValue=0 USD>", "<NetDividend=0 USD>", "<MutualFundValue=0 USD>", "<MoneyMarketFundValue=0 USD>", "<CorporateBondValue=0 USD>", "<TBondValue=0 USD>", "<TBillValue=0 USD>", "<WarrantValue=0 USD>", "<FxCashBalance=0 USD>", "<AccountOrGroup=DU167348 USD>", "<RealCurrency=USD USD>", "<IssuerOptionValue=0 USD>"]

> puts G.active_accounts.portfolio_values.to_human.join("\n")
<PortfolioValue <DU167348>Pos:  720.00 ; Price: 16.88150025 Value: 12154.68; PNL: -4148.61 unrealized, Contract: <Stock: BLUE EUR>
<PortfolioValue <DU167348>Pos: 1004.00 ; Price: 71.5066681 Value: 71792.69; PNL: -7888.2 unrealized, Contract: <Stock: CBA AUD>
<PortfolioValue <DU167348>Pos:  812.00 ; Price: 26.1378002 Value: 21223.89; PNL: 1999.79 unrealized, Contract: <Stock: CIEN USD>
<PortfolioValue <DU167348>Pos:   44.00 ; Price: 44.70000075 Value: 1966.8; PNL: 1023.0 unrealized, Contract: <Stock: CSCO USD>
<PortfolioValue <DU167348>Pos: 1366.00 ; Price: 18.9685993 Value: 25911.11; PNL: -8672.45 unrealized, Contract: <Stock: DBA USD>
<PortfolioValue <DU167348>Pos:   -1.00 ; Price: 18.87590025 Value: -18.88; PNL: -1.25 unrealized, Contract: <Stock: DBB USD>
<PortfolioValue <DU167348>Pos: -500.00 ; Price: 14.3800001 Value: -7190.0; PNL: 5290.35 unrealized, Contract: <Stock: GE USD>
<PortfolioValue <DU167348>Pos:  100.00 ; Price: 52.52000045 Value: 5252.0; PNL: -44.0 unrealized, Contract: <Stock: WFC USD>
<PortfolioValue <DU167348>Pos:    1.00 ; Price: 402.82400515 Value: 402.82; PNL: 125.83 unrealized, Contract: <Stock: NEU USD>
<PortfolioValue <DU167348>Pos:  200.00 ; Price: 88.09999845 Value: 17620.0; PNL: 5677.0 unrealized, Contract: <Stock: WMT USD>
<PortfolioValue <DU167349>Pos:   48.00 ; Price: 96.53759765 Value: 4633.8; PNL: 1706.28 unrealized, Contract: <Stock: ALB USD>
<PortfolioValue <DU167349>Pos:  740.00 ; Price: 16.88150025 Value: 12492.31; PNL: -4255.82 unrealized, Contract: <Stock: BLUE EUR>
<PortfolioValue <DU167349>Pos: 1032.00 ; Price: 71.5066681 Value: 73794.88; PNL: -8108.19 unrealized, Contract: <Stock: CBA AUD>
<PortfolioValue <DU167349>Pos:   28.00 ; Price: 26.1378002 Value: 731.86; PNL: 68.1 unrealized, Contract: <Stock: CIEN USD>
<PortfolioValue <DU167349>Pos:   51.00 ; Price: 44.70000075 Value: 2279.7; PNL: 1185.75 unrealized, Contract: <Stock: CSCO USD>
<PortfolioValue <DU167349>Pos: 1264.00 ; Price: 65.09999845 Value: 82286.4; PNL: -23.58 unrealized, Contract: <Stock: D USD>
<PortfolioValue <DU167349>Pos:  273.00 ; Price: 18.9685993 Value: 5178.43; PNL: -1115.59 unrealized, Contract: <Stock: DBA USD>
<PortfolioValue <DU167349>Pos: -240.00 ; Price: 14.3800001 Value: -3451.2; PNL: 2556.29 unrealized, Contract: <Stock: GE USD>
<PortfolioValue <DU167349>Pos: 5146.00 ; Price: 24.2900009 Value: 124996.34; PNL: 45842.47 unrealized, Contract: <Stock: LHA EUR>
<PortfolioValue <DU167349>Pos:  223.00 ; Price: 46.64170075 Value: 10401.1; PNL: 1121.1 unrealized, Contract: <Stock: NTR USD>
<PortfolioValue <DU167349>Pos: -100.00 ; Price: 33.27000045 Value: -3327.0; PNL: 87.79 unrealized, Contract: <Stock: T USD>


```
