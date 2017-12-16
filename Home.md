# The Oaster Card Problem
## Installation and Project Setup Guide
* Open your terminal
* Clone Project run: `git clone git@github.com:srladuani/oaster_card.git`
* Change directory to project directory run: `cd oaster_card`
* [Install Ruby version 2.3.1 with RVM and Postgres for Database](https://gorails.com/setup/ubuntu/16.04)
* `gem install bundler`
* `bundle install`
* Copy database file run `cp config/database.yml.sample config/database.yml`
* put your username/password credentials of postgres in config/database.yml
* Setup your database run: `rake db:setup`
* Execute unit tests run: `rspec `
* Run server: `rails server`
* visit on your browser at URL: [http://localhost:3000](http://localhost:3000)

## User Flow
### Dashboard
    Default home page, basic info of application
### User Section
 * Sign Up Page: Create a User
 * Sign In Page: Login user
### Card Section
  * Add a card for balance
###  Journey Section
  #### Start New Journey
     * Select Origin from list of stops
     * Select type of transport (tube or bus)
     * Click on Start Journey Button
  #### List Journeys
      * History of user's journeys 
  #### Complete Journey
      * Click on Complete Journey
      * Choose your destination from list of stops
      * Here your journey will be marked as complete, and your final fare will be deducted and extra paid amount will be refunded to your card added. 
      