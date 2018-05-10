In the [Console](Console)  every response from the TWS is stored in `C.received`. After sending 
```ruby
> C.send_message :RequestFA, fa_data_type: 3
```
an `IB::Message::Incoming::ReceiveFA` message-object is present, which lists the managed accounts and their alias-names  (see [example/fa_accounts](https://github.com/ib-ruby/ib-ruby/blob/master/example/fa_accounts)).
```ruby
> zz = C.received[:ReceiveFA].first
> zz.to_human
 => "<ReceiveFA: type 3, xml {:ListOfAccountAliases=>{:AccountAlias=>[{:account=>\"DF167347\", :alias=>\"DF167347\"}, {:account=>\"DU167348\", :alias=>\"DU167348\"}, {:account=>\"DU167349\", :alias=>\"DU167349\"}]}} >" 
```
Upon receiving the message, `IB::Account`-Objects are initialized
```ruby
> zz.accounts.map &:class
 => [IB::Account, IB::Account, IB::Account]
```

Its easy to extract informations 
```ruby
> zz.accounts.print_type
 => ["demo_advisor", "demo_user", "demo_user"]
> zz.accounts.alias
 => ["DF167347", "DU167348", "DU167349"] 
```
Unless Aliases are set, the account number is returned.