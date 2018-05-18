Its a most common request: Display five in-the-money- and five out-of-the-money options and their properties.  

#### Query for a List of available Strikes
The key is to fire a `:RequestOptionChainDefinition` message. Let's work it out in the [console](Console):
``` ruby
> contract= IB::Stock.new symbol: 'GOOG'
> contract.verify!
> C.send_message :RequestOptionChainDefinition, con_id: contract.con_id,
						symbol: contract.symbol,
						sec_type: contract[:sec_type]   # contract.sec_type --> :stock, but we need 'STK'
> C.wait_for :SecurityDefinitionOptionParameterEnd, 10
> C.received[:OptionChainDefinition].last.strikes.to_f
 => [380.0, 390.0, 400.0, 410.0, 420.0, 430.0, 440.0, 450.0, 460.0, 470.0, 480.0, 490.0, 500.0, 510.0, 520.0, 530.0, 540.0, 550.0, 560.0, 570.0, 580.0, 590.0, 600.0, 610.0, 620.0, 630.0, 640.0, 650.0, 660.0, 670.0, 680.0, 685.0, 690.0, 695.0, 700.0, 705.0, 710.0, 715.0, 720.0, 725.0, 730.0, 735.0, 740.0, 745.0, 750.0, 755.0, 760.0, 765.0, 770.0, 775.0, 780.0, 785.0, 790.0, 795.0, 800.0, 805.0, 810.0, 815.0, 820.0, 825.0, 830.0, 835.0, 840.0, 845.0, 850.0, 855.0, 860.0, 865.0, 870.0, 872.5, 875.0, 877.5, 880.0, 882.5, 885.0, 887.5, 890.0, 892.5, 895.0, 897.5, 900.0, 902.5, 905.0, 907.5, 910.0, 912.5, 915.0, 917.5, 920.0, 922.5, 925.0, 927.5, 930.0, 932.5, 935.0, 937.5, 940.0, 942.5, 945.0, 947.5, 950.0, 952.5, 955.0, 957.5, 960.0, 962.5, 965.0, 967.5, 970.0, 972.5, 975.0, 977.5, 980.0, 982.5, 985.0, 987.5, 990.0, 992.5, 995.0, 997.5, 1000.0, 1002.5, 1005.0, 1007.5, 1010.0, 1012.5, 1015.0, 1017.5, 1020.0, 1022.5, 1025.0, 1027.5, 1030.0, 1032.5, 1035.0, 1037.5, 1040.0, 1042.5, 1045.0, 1047.5, 1050.0, 1052.5, 1055.0, 1057.5, 1060.0, 1062.5, 1065.0, 1067.5, 1070.0, 1072.5, 1075.0, 1077.5, 1080.0, 1082.5, 1085.0, 1087.5, 1090.0, 1092.5, 1095.0, 1097.5, 1100.0, 1102.5, 1105.0, 1107.5, 1110.0, 1112.5, 1115.0, 1117.5, 1120.0, 1122.5, 1125.0, 1127.5, 1130.0, 1132.5, 1135.0, 1137.5, 1140.0, 1142.5, 1145.0, 1147.5, 1150.0, 1152.5, 1155.0, 1157.5, 1160.0, 1162.5, 1165.0, 1167.5, 1170.0, 1172.5, 1175.0, 1177.5, 1180.0, 1182.5, 1185.0, 1187.5, 1190.0, 1192.5, 1195.0, 1197.5, 1200.0, 1202.5, 1205.0, 1207.5, 1210.0, 1212.5, 1215.0, 1217.5, 1220.0, 1222.5, 1225.0, 1227.5, 1230.0, 1232.5, 1235.0, 1237.5, 1240.0, 1245.0, 1250.0, 1255.0, 1260.0, 1265.0, 1270.0, 1275.0, 1280.0, 1290.0, 1300.0, 1310.0, 1320.0, 1330.0, 1340.0, 1350.0, 1360.0, 1370.0, 1380.0, 1390.0, 1400.0, 1410.0, 1420.0, 1430.0, 1440.0, 1460.0, 1480.0, 1500.0, 1520.0, 1540.0, 1560.0, 1580.0, 1600.0, 1620.0, 1640.0, 1660.0, 1680.0, 1700.0, 1720.0, 1740.0, 1760.0 ]
```
#### At-The-Money Option
To discover, select the strike next to the market price. Its assumed to be 1043 $.
```ruby
> atm_strike = C.received[:OptionChainDefinition].last.strikes.min_by { |x| (x - 1043).abs }
  => 0.10425e4  #( 1042.5 )  
> atm_option =  IB::Option.new symbol: 'GOOG', strike: atm_strike, expiry: IB::Symbols::Futures.next_expiry 
> atm_option.verify{|x| puts x.to_human }   => <Option: GOOG 20180601 call 1042.5 SMART USD> <Option: GOOG 20180601 put 1042.5 SMART USD> <Option: GOOG 20180608 call 1042.5 SMART USD> <Option: GOOG 20180608 put 1042.5 SMART USD> <Option: GOOG 20180622 call 1042.5 SMART USD> <Option: GOOG 20180622 put 1042.5 SMART USD>

```
#### In-The-Money and Out-of-The-Money Options
By grouping around the atm_strike, _above_market_price_ (amp) and  _below_market_price_ (bmp) are separated: 
```ruby
>  h= C.received[:OptionChainDefinition].last.strikes.to_f.group_by{|e| e <=> atm_strike}
>  bmp = h[-1][-5..-1].reverse
   => [1042.5, 1040.0, 1037.5, 1035.0, 1032.5] 
>  atm = h[0] 
   => [1042.5]
>  amp = h[1][0..4]
   => [1045.0, 1047.5, 1050.0, 1052.5, 1055.0] 
```
#### Monthly Options
The response of `:RequestOptionChainDefinition` contains a collection of `:expirations`. They are provided as  `Date`-Objects. As the third Friday appears in the day-range of 15 to 21 
``` 
> monthly_expirations = C.received[:OptionChainDefinition].last.expirations.find_all{|y| (15..21).include? y.day }
[Fri, 18 May 2018, Fri, 15 Jun 2018, Fri, 20 Jul 2018, Fri, 17 Aug 2018, Fri, 21 Sep 2018, Fri, 21 Dec 2018, Fri, 18 Jan 2019, Fri, 21 Jun 2019, Fri, 17 Jan 2020]
``` 
A proper representation would be
```ruby
> itm = Contract.itm_options( right: :put, sort: :strike) 
                       => {  strike1 => [ list of IB::Options with different expiries ],
                             strike2 => [ list if IB::Option ... ] , .. }
> otm = Contract.otm_options( right: :call, sort: :expiry) 
                       => {  expiry1 => [ list of IB::Options with different strikes ], 
                             expiry2 => [list of IB::Options ... ] ... } 
```

Its easily build using a small lambda-helper
```ruby
> option_chain = -> ( schema ) do
	Hash[ schema.map do | strike, right |
		[  strike ,   monthly_expirations.map do | l_t_d |
		IB::Option.new( symbol: 'GOOG', last_trading_day: l_t_d, strike: strike, right: right )
	end.flatten.compact ] # remove all invalid options (verify! returns nil if contract is not found)
		              # Array: [strike -> Option] prepares for the correct conversion to a Hash
	end  ]                # by Hash[ ]
  end
```
A similar one is needed to sort by expiry.
## atm -, otm- and itm_options in Practice   
Anything is tied together in `Contract.option_chain` (part of the gateway-extension --> model/gw/contract.rb). Its queried  through `Contract.atm_options( right: {:put | :call} , ref_price: {some price}`, `Contract.itm_options( count: n, right: {:put|:call}, ref_price: {n | :request}, sort: { :strike | :expiry}` 
and `Contract.otm_options (same parameters)`
```ruby 
 > goog =  IB::Stock.new symbol: 'GOOG'
 > itm =  goog.itm_options      # default: Query for Market-price, use 5 Values, Put-Options, sort by strike
 > itm.keys.to_f
 => [1097.5, 1100.0, 1102.5, 1105.0, 1107.5, 1110.0, 1112.5] # these are the itm strikes
 > itm[1100.to_d].last_trading_day  
 => ["2018-05-18", "2018-06-15", "2018-07-20", "2018-08-17", "2018-09-21", "2018-12-21", "2019-01-18", "2019-06-21",
 # get market price for each GOOG[1100]-Put-Option, fetch asynchronous, finally display the stored values
 > itm[1100.to_d].map{|c| c.market_price(thread: true)}.each( &:join) 
 > itm[1100.to_d].map{ |c| c.misc.last.to_f}
 => [6.875, 13.2, 18.75, 24.725, 27.85, 35.85, 37.275, 48.25, 58.1] 

```

To investigate further, take a look at the [volatility-research example](https://github.com/ib-ruby/ib-ruby/blob/master/example/volatility_research).

