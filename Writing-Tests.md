## Writing Tests in Rails

> Testing all worst case possibilities is good before we are staging to Production.

We have used [`rspec-rails`](https://github.com/rspec/rspec-rails), [`factory_bot_rails`](https://github.com/thoughtbot/factory_bot_rails) and [`faker`](https://github.com/faker-ruby/faker) to setup our basic tests.

For running integration tests use these commands:
sudo service postgresql start
rails db:reset RAILS_ENV=test
bundle exec rspec <file path>