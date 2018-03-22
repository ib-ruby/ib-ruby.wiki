The arguments required by outgoing messages mostly resemble the official api-documentation (https://interactivebrokers.github.io/tws-api/index.html#gsc.tab=0). However, apart from using underscored (snake-case) properties names, sometimes slightly differ from those specified by ib. 
The properties are referenced in the source-code (lib/ib/messages/outgoing.rb, lib/ib/messages/outgoing/*rb). 
If just a clarification how to write properties is needed 

```
IB::Messages::Outgoing::{message-class}.properties?
```
is available

## Example
First, use the tab-completion to reveal the proper method-name
```
> Messages::Outgoing::Req [tab]
Messages::Outgoing::ReqSecDefOptParams
Messages::Outgoing::RequestAccountData
Messages::Outgoing::RequestAccountSummary
Messages::Outgoing::RequestAccountUpdates
Messages::Outgoing::RequestAccountUpdatesMulti
Messages::Outgoing::RequestAllOpenOrders
Messages::Outgoing::RequestAutoOpenOrders
Messages::Outgoing::RequestCalculateImpliedVolatility
Messages::Outgoing::RequestCalculateOptionPrice
Messages::Outgoing::RequestContractData
Messages::Outgoing::RequestContractDetails
Messages::Outgoing::RequestCurrentTime
Messages::Outgoing::RequestExecutions
Messages::Outgoing::RequestFA
Messages::Outgoing::RequestFundamentalData
Messages::Outgoing::RequestGlobalCancel
Messages::Outgoing::RequestHeadTimeStamp
Messages::Outgoing::RequestHistogramData
Messages::Outgoing::RequestHistoricalData
Messages::Outgoing::RequestIds
Messages::Outgoing::RequestImpliedVolatility
Messages::Outgoing::RequestManagedAccounts
Messages::Outgoing::RequestMarketData
Messages::Outgoing::RequestMarketDataType
Messages::Outgoing::RequestMarketDepth
Messages::Outgoing::RequestNewsBulletins
Messages::Outgoing::RequestOpenOrders
Messages::Outgoing::RequestOptionChainDefinition
Messages::Outgoing::RequestOptionPrice
Messages::Outgoing::RequestPositions
Messages::Outgoing::RequestPositionsMulti
Messages::Outgoing::RequestRealTimeBars
Messages::Outgoing::RequestScannerParameters
Messages::Outgoing::RequestScannerSubscription
Messages::Outgoing::RequestSecurityDefinitionOptionParameters
Messages::Outgoing::RequstMarketDepthExchanges

> Messages::Outgoing::RequestFA.properties?
 => [:fa_data_type] 

C.send_message :RequestFA, fa_data_type: 3 # Account-Aliases
```
```

