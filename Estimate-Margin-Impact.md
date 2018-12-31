In the GUI-Version, the margin-impact of an order is displayed via »Order -> Preview«.

__`ÌB-Ruby-Gateway`__ keeps this methology.

```ruby
 Account.preview order: {IB::Order} , contract: {IB::Contract}
 ==> Hash: { :init_margin , :maint_margin, :equity_with_loan, :commission, :commission_currency, :warning }
```
Behind the scene, the `what_if`-Flag on the `Limit.order` is set. Then the order is placed the usual way.
The response from the TWS is recognized through the `OpenOrder`-Message. Part of the Order-State-Model is returned.

### Use the TWS to validate and inspect Complex Orders
A neat feature of the GUI-TWS-Platform is the appearance of `whatIf`-Order-Requests in the `API`-Section of the Trading-Desk. After firing a `Account.preview(order,contract)`-Request, one can comfortably Inspect any part with TWS-Tools.  

### Margin Impact
Lets estimate the margin-impact of a limit-order for a S&P 500 Mini-Future

_( bin/gateway.rb )_
```ruby
> the_order =  Limit.order action: :buy, size: 2,  price: 2650
> the_user = G.active_accounts.first
> os = the_user.preview order: the_order, contract: Symbols::Futures.es
18:51:18 Got message 10 (IB::Messages::Incoming::ContractData)
18:51:18 Got message 52 (IB::Messages::Incoming::ContractDataEnd)
local_id 37
18:51:18 Got message 5 (IB::Messages::Incoming::OpenOrder)
 => {:init_margin=>0.5427889e5, :maint_margin=>0.475841e5, 
     :equity_with_loan=>0.91701458e6, 
     :commission=>0.41e1, :commission_currency=>"USD", :warning=>""} 
```


To estimate the impact of the order, just add the margin-requirements to the `AccountValue`-item

(Account-Value-Objects have a `key`, a `value` and a `currency` attribute)

```ruby
# (lists available keys containing "margin")
> the_user.account_values.simple_account_data_scan( 'Margin').key
 => [:NLVAndMarginInReview, :FullInitMarginReq, :"FullInitMarginReq-C", :"FullInitMarginReq-S", :FullMaintMarginReq, :"FullMaintMarginReq-C", :"FullMaintMarginReq-S", :InitMarginReq, :"InitMarginReq-C", :"InitMarginReq-S", :LookAheadInitMarginReq, :"LookAheadInitMarginReq-C", :"LookAheadInitMarginReq-S", :LookAheadMaintMarginReq, :"LookAheadMaintMarginReq-C", :"LookAheadMaintMarginReq-S", :MaintMarginReq, :"MaintMarginReq-C", :"MaintMarginReq-S", :PostExpirationMargin, :"PostExpirationMargin-C", :"PostExpirationMargin-S", :RegTMargin, :"RegTMargin-S"]
# we are interested in Initial margin requirements
> the_user.simple_account_data_scan( 'InitMargin').key
 => [:FullInitMarginReq, :"FullInitMarginReq-C", :"FullInitMarginReq-S"] 
> margin = the_user.simple_account_data_scan( 'InitMargin').first.value.to_f
 => 36343.95 
```