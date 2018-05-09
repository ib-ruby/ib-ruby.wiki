Assuming, a watchlist `W20` containing 19 single stocks exists.

How to assign effectively market data to each of the contract?
How to extend this to larger collections?

## Creating the [Watchlist](Watchlists)
```ruby
> symbols = %W( ANW  AEB  AED  AEG  AEH AER  HIVE AJRD AET  AMG  AFL  MITT  AGCO  A  AEM  ADC  AL  APD  AYR )
> IB::Symbols.allocate_collection :w20                                     => IB::Symbols::W20 
> symbols.each_with_index{ |s , i| IB::Symbols::W20.add_contract i,  IB::Stock.new( symbol: s ) }
> IB::Symbols::W20.size                                                     => 19
```
As documented in [Request MarketData](Request-Marketdata), its just a matter of sending a `:RequestMarketData`-Message, subsequently receive `:TickData` Messages and connect them to the `IB::Contract`. 

## IB::Contract.market_price
This method does the job:
```ruby
module IB
	class Contract
	def market_price delayed:  true, thread: false

		tws =  Connection.current 		 # get the initialized ib-ruby instance
		the_id =  nil
		finalize = false
		#  switch to delayed data
		tws.send_message :RequestMarketDataType, :market_data_type => :delayed if delayed
		s_id = tws.subscribe(:TickSnapshotEnd) { |msg|	finalize = true	if msg.ticker_id == the_id }
		tickdata = []
		sub_id = tws.subscribe(:TickPrice, :TickSize,  :TickGeneric) do |msg|
				tickdata << msg.the_data if msg.ticker_id == the_id 
		end

		# initialize »the_id« that is used to identify the received tick messages
		# by firing the market data request
		the_id = tws.send_message :RequestMarketData,  contract: self , snapshot: true 

		#keep the method-call running until the request finished
		#and cancel subscriptions to the message handler
		# method returns the (running) thread or waits for completing the request and returns the compiled price-value
		th = Thread.new do
			i = 0
			loop{ i+=1; sleep 0.1; break if finalize || i > 1000  } 
			prices = tickdata.map do | element | 
				element[:price] 	if [:delayed_close, :close_price ,:delayed_last, :last_price].include?( IB::TICK_TYPES[element[:tick_type ]]) # && element[:price] > 0  removed to enable request of prices for bags
			end.compact
			# store result in misc
			self.misc << ( prices.sum / prices.size ) rescue 0
			tws.unsubscribe sub_id  
			tws.unsubscribe s_id 
		end
		if thread
			th		# return thread
		else
			th.join
			misc.last	# return 
		end
	end # def
	end #  class
end  # module
```
The purpose is to get actual market data for several `IB::Contracts`. The method of choice is to request _snapshot_data_ and assign the price component to the `misc`-attribute of the contract. 

Effectively, `IB::Contract.market_price` **adds** the gathered price to the `IB::Contract.misc`, which is an `Array`. 

## Sequential Access to Market Prices
Because `IB::Symbols-Enumerator` yields `IB::Contracts` its just possible to fetch market prices sequentially by traversing though the elements of the Enumerator 

```ruby
> IB::Symbols::W20.each &:market_data
(--- consume a coffee break ---)
> IB::Symbols::W20.map( &:misc )       => [[0.1575e1], [0.12445e2], [0.12995e2], [0.352e1], [0.1289e2], [0.2737e2], [0.2065e1], [0.13705e2], [0.85415e2], [0.8149e2], [0.2241e2], [0.906e1], [0.3151e2], [0.33685e2], [0.2157e2], [0.2513e2], [0.2182e2], [0.81755e2], [0.1079e2]] 
  
```
In an experiment, it took **105 seconds**  to fetch the data for just 19  `IB::Contracts`
## Asynchronous Access 
The alternative approach 

 (if performed in the [interactive shell](Gateway), everything goes into one line)
```ruby
> start = Time.now;
> Symbols::W20.map{|x| x.market_price(thread: true)}.each( &:join);
> puts "eclipsed Time: #{Time.now - start }"         ==> eclipsed Time: 5.206946497
``` 
Definitively an improvement!

## Maximum: 50 Requests per Second
Everything hat its limit. The asynchronous request of market data is limited to 50 requests per second. If more requests are transmitted, the connection is terminated (Error 100). 

To avoid this, bigger trunks of  `IB::Contracts` have to be split.

`IB::Symbols watchlists` are split by `bunch( size, delay ){|x| _perform operation on data piece_} `.

Assuming  `IB::Symbols::W500` holds about 500 `IB::Stocks` then

```ruby
> Symbols::W500.bunch(45,1){|x| puts x.symbol; x.map{|x| x.market_price(thread: true)}}
> sleep 7
> puts Symbols::W500.map{|x| x.misc.last }.join(' . ')
. 100.87 . 9.36 . 44.145 . 10.95 . 2.475 . 3.16 . 5.83 . 23.225 . 19.665 . 11.96 . 29.355 . 49.7 . 12.995 .  .  . 15.21 . 12.025 . 75.97 . 5.95 . 13.23 . 11.9 . 56.39 . 11.675 .  . 9.995 . 9.94 . 28.31 . 4.285 . 23.05 . 58.4 . 11.375 . 12.775 . 17.56 . 1.5 . 7.665 . 2.87 . 4.045 . 17.7 . 1.575 . 12.445 . 12.995 . 3.52 . 12.89 . 27.37 . 2.065 . 13.705 . 85.415 . 81.49 . 22.41 . 9.06 . 31.51 . 33.685 . 21.57 . 25.13 . 21.82 . 81.755 . 10.79 . 2.22 . 47.295 . 2.625 . 30.815 . 30.4 . 50.36 . 26.88 . 11.59 .  . 64.17 . 4.945 . 98.155 . 286.545 . 14.21 . 37.945 . 71.9 . 38.48 . 6.36 . 100.875 . 6.24 . 9.375 . 5.84 . 13.45 . 20.86 . 4.62 . 3.44 . 2.995 . 11.46 . 10.64 . 6.395 . 21.1 . 13.285 .  . 3.2 . 4.53 . 17.14 . 8.215 . 27.635 . 6.95 . 4.785 . 3.13 . 8.4 . 28.455 . 5.8 . 8.59 . 8.68 . 17.475 . 7.5 . 19.92 . 9.94 . 286.545 . 14.635 . 49.87 . 55.425 . 12.8 . 12.69 . 10.29 . 26.54 . 5.1 . 9.005 . 7.74 . 27.21 . 68.505 . 10.8 . 41.505 . 10.57 . 20.63 . 67.155 . 42.345 . 1.6 . 26.05 . 4.8 . 42.87 . 3.62 . 36.725 . 12.03 . 12.4 . 16.02 . 33.52 . 68.775 . 22.65 . 4.405 . 49.12 . 30.225 . 5.1 . 8.68 . 13.37 . 9.265 . 112.05 . 2.38 . 70.455 . 20.06 . 20.495 . 9.06 . 15.365 . 12.605 . 8.38 . 7.895 . 9.185 . 34.3 . 45.88 . 46.82 . 17.315 . 5.75 . 7.02 . 19.625 . 4.705 . 1.115 . 17.3 . 39.615 . 21.975 . 5.375 . 8.9 . 4.05 . 7.93 . 9.295 . 4.275 . 12.735 . 6.68 . 8.235 . 10.95 . 19.45 . 129.645 . 5.545 . 11.94 . 11.935 . 6.99 . 11.4 . 6.425 . 29.125 . 37.54 . 34.355 . 16.475 . 5.32 . 34.825 . 2.555 . 41.53 . 3.52 . 36.64 . 7.1 . 2.355 . 21.6 . 13.375 . 18.9 . 43.255 . 50.385 . 17.5 . 17.83 . 18.22 . 15.85 . 12.375 . 3.575 . 23.16 . 9.325 . 1.1 . 43.875 . 2.155 . 49.37 . 17.36 . 23.74 . 327.585 . 82.235 . 26.31 . 11.695 . 52.75 . 4.785 . 25.98 . 20.03 . 1.03 . 7.855 . 15.835 . 28.89 . 13.77 . 7.625 . 23.2 . 13.0 . 1.3 . 9.37 . 21.425 . 18.015 . 10.905 . 19.035 . 9.35 . 3.985 . 4.53 . 4.255 . 47.075 . 14.095 . 3.49 . 4.97 . 16.07 . 3.185 . 23.97 . 16.9 . 14.965 . 24.425 . 28.04 . 30.73 . 20.31 . 5.69 . 7.575 . 7.26 . 3.26 . 2.575 . 28.655 . 6.64 . 7.1 . 34.725 . 2.26 . 27.11 . 8.49 . 4.64 . 20.68 . 7.935 . 110.675 . 28.85 . 29.465 . 0.69 . 5.475 . 21.19 . 13.5 . 19.165 . 24.295 . 37.815 . 6.35 . 12.93 . 23.795 . 21.55 . 20.125 . 102.815 . 13.585 . 126.845 . 10.655 . 29.155 . 31.375 . 25.225 . 9.025 . 5.56 . 4.635 . 7.405 . 6.485 . 8.0 .  . 5.3 . 6.255 . 21.14 . 7.38 . 4.49 . 6.48 . 7.22 . 7.125 . 6.845 . 5.595 .  . 6.905 . 2.865 . 2.98 . 6.86 . 5.63 . 8.49 . 6.56 . 6.35 . 6.615 . 7.49 . 7.595 . 7.13 . 6.5 . 6.57 . 6.405 . 10.655 . 5.27 . 6.59 . 6.875 . 7.1 . 6.39 . 6.63 . 6.22 . 6.08 . 6.2 . 7.025 . 6.645 . 6.665 . 6.56 . 6.9 . 6.515 . 6.55 . 6.945 . 5.95 . 6.855 .  . 6.245 . 6.92 . 6.89 . 6.43 . 7.4 . 6.585 . 6.19 . 4.815 . 16.34 . 6.295 . 9.915 . 259.965 . 7.94 . 8.28 . 9.065 . 1.42 . 5.4 . 10.01 . 19.51 . 4.58 . 169.185 . 21.5 . 15.8 . 10.12 . 20.21 . 24.815 . 115.575 . 61.385 . 14.915 . 13.235 . 16.98 . 10.035 . 22.665 . 12.175 . 18.75 . 5.35 . 8.23 . 6.1 . 1.875 . 12.2 . 3.365 . 2.945 . 9.29 . 49.405 . 7.495 . 11.325 . 7.685 . 23.23 . 37.475 . 25.265 . 8.755 . 25.7 . 7.29 . 56.1 . 3.84 . 19.815 . 18.115 . 6.205 . 19.45 . 11.23 . 15.245 . 13.7 . 6.11 . 30.0 . 8.08 . 19.9 . 11.525 . 7.555 . 4.475 . 34.76 . 68.885 . 33.295 . 10.65 . 15.32 . 11.475 . 6.71 . 309.5 . 30.0 . 11.67 . 80.05 . 14.665 . 14.945 . 9.395 . 12.195 . 16.785 . 16.37 . 19.575 . 3.25 . 8.865 . 7.09 . 24.45 . 43.385 . 5.64 . 20.65 . 11.51 . 18.575 . 43.92 . 39.41 . 17.135 . 91.7 . 10.585 . 17.36 . 59.385 . 45.09 . 5.445 . 15.595 . 4.9 . 4.42

```
requests all symbols in _bunches_ of 45 pieces, waits for 1 second between the asynchronous calls. Everything is performed in background. Some experiments revealed, that a delay of 7 seconds is sufficient to finish all requests. Due to unlisted symbols the output displays some missing data. 

To determine, if all requests are performed, 
* `TickSnapshotEnd'-Messages and `Contact-NOT-Found'-`Alert`-Messages can simply be count and compared to the size of the watchlist.
* controlling features of the lightweight [thread](https://github.com/meh/ruby-thread)-  or the fully featured [concurrent-ruby](https://github.com/ruby-concurrency/concurrent-ruby)-gem can be used.