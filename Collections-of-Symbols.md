The GUI-Version of the TWS organizes symbols in different pages. 

`__IB-Ruby__` uses the same concept to organize and optimize the operational issues and to support complex trading efforts, as rolling of option and future contrats, organize the cycle 

  * sell naked Option until assigned,
  * sell covered Calls until assigned

and so on.

## Symbol Collections
Everything is kept elementary simple: Collections are stored in the file system. The format is YAML. 

The CRUD Cycle
```
> IB::Symbols.allocate_collection :Demo
 => IB::Symbols::Demo               # file /symbols/Demo is created and Modul is established
> IB::Symbols::Demo.add_contract :uso , IB::Stock.new( symbol: 'USO' )
 => 235                             # returns the count of written bytes to the file 
> IB::Symbols::Demo.uso             # returns the stored contract
 => #<IB::Stock:0x0000000002c814f8 @attributes={:symbol=>"USO", :created_at=>2018-04-29 18:47:01 +0000, :con_id=>0, :right=>"", :exchange=>"SMART", :include_expired=>false, :sec_type=>"STK", :currency=>"USD"}> 
> IB::Symbols::Demo.add_contract :ford , IB::Stock.new( symbol: 'F' )
 => 465 
> IB::Symbols::Demo.all
 => [:ford, :uso]                    # lists all stored contracts
> IB::Symbols::Demo.remove_contract :uso
> IB::Symbols::Demo.all
 => [:ford] 
> IB::Symbols::Demo.purge_collection  # deletes the file and erases the contracts kept in mermory
 => nil 
head :012 > IB::Symbols::Demo.all
 => [] 
```

