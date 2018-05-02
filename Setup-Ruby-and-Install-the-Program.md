The Ruby language is not a _Mainstream-Computer-Language_.  It may be installed on your system, but is then most probably present in a not suitable version. Refer to  the [official documentation](https://www.ruby-lang.org/en/documentation/installation/).

We recommend to use [rvm](https://rvm.io) to install ruby in user-space. Please follow the [install notes](https://rvm.io/rvm/install) and install ruby-version 2.5.
```
 $ \curl -sSL https://get.rvm.io | bash -s stable 
 $ rvm install 2.5.1
```
Next [Bundle](http://bundler.io/) has to be installed. Its a gem, which is available through
```
 $ gem install bundler
```
Its time to clone `**IB-Ruby**` and to install it.
```
 $ mkdir ~/workspace && cd ~/workspace
 $ git clone https://github.com/ib-ruby/ib-ruby.git
 $ cd ib-ruby
 $ bundle install
 $ bundle update
```
Assuming a running TWS or Gateway, everything is in place to discover all features in the [console](Console)
 
