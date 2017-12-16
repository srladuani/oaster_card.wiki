# The Oaster Card Problem
## Installation Guide
* [Install Ruby version 2.3.1 with RVM and Postgres for Database](https://gorails.com/setup/ubuntu/16.04)
* gem install bundler
* bundle install
* cp config/database.yml.sample to config/database.yml
* put your username/password credentials of postgres in config/database.yml
* Setup your database run: rake db:setup
* Run server: rails server

## User Flow
### Dashboard
    Default home page, basic info of application
### User Section
 * Sign Up Page: Create a User
 * Sign In Page: Login user
### Card Section