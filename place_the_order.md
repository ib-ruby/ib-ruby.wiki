A comprehensive approach to systematically place an order.

Sometimes its necessary to place an order in some relation to the market-price. 

### Plain Vanilla solution
The first solution is based on the exchange of messages only. To execute, start the application with 
an active `received`-hash.

`place_the_order` is a helper-method, that eases the process of requesting the market-data-feed, obtaining some values and canceling the feed accordingly.

```ruby
#
def place_the_order( contract: IB::Symbols::Stocks.wfc)  
            # First, get the current connection
		ib =  IB::Connection.current
		raise 'Unable to place order, no connection' unless ib &.connected?
            # Ask the TWS for the last available price for the asset, 
            # Optional: switch to delayed data, if no market-data subscription is booked;
            # Unsubscribe from the Marketdata-Feed after successfully received the data
 		ib.send_message :RequestMarketDataType, :market_data_type => :delayed
		the_id = ib.send_message :RequestMarketData, contract:  contract
		ib.wait_for :TickPrice
		ib.send_message :CancelMarketData, id: the_id
             # We received High, Low, (perhaps open and close, too), choose the maximum value for reference
             # and clear the received-array for proper bookkeeping
		last_price = ib.received[:TickPrice].price.map(&:to_f).max
		ib.clear_received :TickPrice
	     # let the calling method decide how to use the price 
	     # the calling method should return a valid order
		order =  yield(last_price)
             # to finish, we place the order using the given contract and return the order_id
		the_order_id = ib.place_order order, contract      
		ib.wait_for :OpenOrder, 3
		the_order_id  # return value
end
```

Now its easy to place an order.

For example _place a limit order 5 % below the actual value_:

```ruby
 the_quantity = 223
 the_order_id = place_the_order( contract: IB::Stock.new( symbol: 'TAP') ) do | the_market_price |
	                         the_order_price =  the_market_price - ( the_market_price * 0.05 ) 
                                 # the limit-order is returned to our helper-method
                                 IB::Limit.order size: the_quantity, 
                                                price: the_order_price, 
                                               action: :buy,
                                                  tif: 'GTC',
			                      account: "Uxxxx"
                 end
```

#### Gateway solution

Much of the functionality of `place_the_order` is already implemented in __`IB::Gateway`__.

The same result is obtained by 

``` ruby
> user = G.active_accounts.first
> contract = IB::Stock.new symbol: 'TAP'
> adjusted_price = ->( price ){ price - (price * 0.05 ) }
> order = IB::Limit.order size: 233, price: adjusted_price[ contract.market_price ]
> local_id = user.place order: order, contract: contract
> accepted_order = user.locate_order local_id: local_id
``` 

