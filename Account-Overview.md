The current status of the Account is available through (in the [Console](Console))
```ruby
head :001 > ags = %w( NetLiquidation InitMarginReq DayTradesRemaining )       => ["NetLiquidation", "InitMarginReq", "DayTradesRemaining"] 
head :002 > C.subscribe(:Alert, :AccountSummary){ |msg| puts msg.to_human }   => 135899964 
head :003 > request_id = C.send_message :RequestAccountSummary, tags: ags.join(',')  => 5775 
<AccountValue: DF167347, <InitMarginReq=0.00 EUR>
<AccountValue: DF167347, <NetLiquidation=0.00 EUR>
<AccountValue: DU167348, <DayTradesRemaining=-1 USD>
<AccountValue: DU167348, <InitMarginReq=49838.14 EUR>
<AccountValue: DU167348, <NetLiquidation=926441.24 EUR>
<AccountValue: DU167349, <DayTradesRemaining=-1 USD>
<AccountValue: DU167349, <InitMarginReq=90168.53 EUR>
<AccountValue: DU167349, <NetLiquidation=958049.83 EUR>
No subscribers for message IB::Messages::Incoming::AccountSummaryEnd!
head :004 > C.send_message :CancelAccountSummary, id: request_id               => true 
```
If the [Gateway Application](Gateway) is used, `Account-Values` are assigned to each Account.

In the Gateway-Console (bin/gateway.rb)
```ruby
> u= G.active_accounts.first
> G.get_account_data u
11:13:52 DU167348 => Count of AccountValues: 243   <--- Logger output
> u.account_values.size         => 234
> u.account_values.key
 => [:AccountType, :AccountCode, :AccountReady, :Cushion, :DayTradesRemaining, :"DayTradesRemainingT+1", :"DayTradesRemainingT+2", :"DayTradesRemainingT+3", :"DayTradesRemainingT+4", :"Leverage-S", :LookAheadNextChange, :NLVAndMarginInReview, :"SegmentTitle-C", :"SegmentTitle-S", :"TradingType-S", :WhatIfPMEnabled, :AccruedCash, :"AccruedCash-C", :"AccruedCash-S", :AccruedDividend, :"AccruedDividend-C", :"AccruedDividend-S", :AvailableFunds, :"AvailableFunds-C", :"AvailableFunds-S", :Billable, :"Billable-C", :"Billable-S", :BuyingPower, :EquityWithLoanValue, :"EquityWithLoanValue-C", :"EquityWithLoanValue-S", :ExcessLiquidity, :"ExcessLiquidity-C", :"ExcessLiquidity-S", :FullAvailableFunds, :"FullAvailableFunds-C", :"FullAvailableFunds-S", :FullExcessLiquidity, :"FullExcessLiquidity-C", :"FullExcessLiquidity-S", :FullInitMarginReq, :"FullInitMarginReq-C", :"FullInitMarginReq-S", :FullMaintMarginReq, :"FullMaintMarginReq-C", :"FullMaintMarginReq-S", :GrossPositionValue, :"GrossPositionValue-S", :Guarantee, :"Guarantee-C", :"Guarantee-S", :IndianStockHaircut, :"IndianStockHaircut-C", :"IndianStockHaircut-S", :InitMarginReq, :"InitMarginReq-C", :"InitMarginReq-S", :LookAheadAvailableFunds, :"LookAheadAvailableFunds-C", :"LookAheadAvailableFunds-S", :LookAheadExcessLiquidity, :"LookAheadExcessLiquidity-C", :"LookAheadExcessLiquidity-S", :LookAheadInitMarginReq, :"LookAheadInitMarginReq-C", :"LookAheadInitMarginReq-S", :LookAheadMaintMarginReq, :"LookAheadMaintMarginReq-C", :"LookAheadMaintMarginReq-S", :MaintMarginReq, :"MaintMarginReq-C", :"MaintMarginReq-S", :NetLiquidation, :"NetLiquidation-C", :"NetLiquidation-S", :NetLiquidationUncertainty, :PASharesValue, :"PASharesValue-C", :"PASharesValue-S", :PostExpirationExcess, :"PostExpirationExcess-C", :"PostExpirationExcess-S", :PostExpirationMargin, :"PostExpirationMargin-C", :"PostExpirationMargin-S", :PreviousDayEquityWithLoanValue, :"PreviousDayEquityWithLoanValue-S", :RegTEquity, :"RegTEquity-S", :RegTMargin, :"RegTMargin-S", :SMA, :"SMA-S", :TotalCashValue, :"TotalCashValue-C", :"TotalCashValue-S", :TotalDebitCardPendingCharges, :"TotalDebitCardPendingCharges-C", :"TotalDebitCardPendingCharges-S", :Currency, :CashBalance, :TotalCashBalance, :AccruedCash, :StockMarketValue, :OptionMarketValue, :FutureOptionValue, :FuturesPNL, :NetLiquidationByCurrency, :UnrealizedPnL, :RealizedPnL, :ExchangeRate, :FundValue, :NetDividend, :MutualFundValue, :MoneyMarketFundValue, :CorporateBondValue, :TBondValue, :TBillValue, :WarrantValue, :FxCashBalance, :AccountOrGroup, :RealCurrency, :IssuerOptionValue, :Currency, :CashBalance, :TotalCashBalance, :AccruedCash, :StockMarketValue, :OptionMarketValue, :FutureOptionValue, :FuturesPNL, :NetLiquidationByCurrency, :UnrealizedPnL, :RealizedPnL, :ExchangeRate, :FundValue, :NetDividend, :MutualFundValue, :MoneyMarketFundValue, :CorporateBondValue, :TBondValue, :TBillValue, :WarrantValue, :FxCashBalance, :AccountOrGroup, :RealCurrency, :IssuerOptionValue, :Currency, :CashBalance, :TotalCashBalance, :StockMarketValue, :OptionMarketValue, :FutureOptionValue, :FuturesPNL, :NetLiquidationByCurrency, :UnrealizedPnL, :RealizedPnL, :ExchangeRate, :FundValue, :NetDividend, :MutualFundValue, :MoneyMarketFundValue, :CorporateBondValue, :TBondValue, :TBillValue, :WarrantValue, :FxCashBalance, :AccountOrGroup, :RealCurrency, :IssuerOptionValue, :Currency, :CashBalance, :TotalCashBalance, :AccruedCash, :StockMarketValue, :OptionMarketValue, :FutureOptionValue, :FuturesPNL, :NetLiquidationByCurrency, :UnrealizedPnL, :RealizedPnL, :ExchangeRate, :FundValue, :NetDividend, :MutualFundValue, :MoneyMarketFundValue, :CorporateBondValue, :TBondValue, :TBillValue, :WarrantValue, :FxCashBalance, :AccountOrGroup, :RealCurrency, :IssuerOptionValue, :Currency, :CashBalance, :TotalCashBalance, :AccruedCash, :StockMarketValue, :OptionMarketValue, :FutureOptionValue, :FuturesPNL, :NetLiquidationByCurrency, :UnrealizedPnL, :RealizedPnL, :ExchangeRate, :FundValue, :NetDividend, :MutualFundValue, :MoneyMarketFundValue, :CorporateBondValue, :TBondValue, :TBillValue, :WarrantValue, :FxCashBalance, :AccountOrGroup, :RealCurrency, :IssuerOptionValue, :Currency, :CashBalance, :TotalCashBalance, :AccruedCash, :StockMarketValue, :OptionMarketValue, :FutureOptionValue, :FuturesPNL, :NetLiquidationByCurrency, :UnrealizedPnL, :RealizedPnL, :ExchangeRate, :FundValue, :NetDividend, :MutualFundValue, :MoneyMarketFundValue, :CorporateBondValue, :TBondValue, :TBillValue, :WarrantValue, :FxCashBalance, :AccountOrGroup, :RealCurrency, :IssuerOptionValue] 
```
To access specific entries, `Account.simple_account_data_scan` is available. It takes a regular expression as argument:
```ruby
> u.simple_account_data_scan( /MaintMarginReq$/ ).to_human
 => ["<FullMaintMarginReq=44052.56 EUR>", "<LookAheadMaintMarginReq=44052.56 EUR>", "<MaintMarginReq=44052.56 EUR>"] 
```

