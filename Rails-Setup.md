Note Rails integration is not working yet, so these notes are for people looking into that.
(I suspect we need to look at something like Enginex and do this as an engine in Rails 3.2 but of course this is very new to everyone.)

jruby is required for this.
So if you are using rvm, do "rvm install jruby" etc and any gemset segmentation you want, then:
get rails;  "gem install rails"

rails new ib-web

cd ib-web

bundle exec rake db:migrate

Add the following line to Gemfile after gem 'sqllite3'
gem 'ib-ruby', '~> 0.7.12'

then do
bundle install
to add ib-ruby to the rails app and them (clunky) copy the migrations from the gem.. in my case
cp /usr/local/rvm/gems/jruby-1.6.5@ib-web/gems/ib-ruby-0.7.12/db/migrate/* .

bundle exec rake db:migrate
to update the sqlite schema.

to check that all worked you can

cd db
sqlite3 development.sqlite3  #this is a command line access to the development db
select * from sqlite_master;
# now (ctrl-d) to exit
cd .. # to you rails root
