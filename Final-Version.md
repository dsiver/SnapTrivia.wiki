# Final Version  
## Missing Features  
There are no known missing features at this time.

## Known Bugs  
### Initial Data Generation  
When seeding the database, hyper-threading can affect randomly generated player statistical data. This is due to a game's players being modified concurrently, despite locks placed on objects during processes in the `seed.rb` file. At times, a player's `answers_correct` attribute can be greater than their `total_correct` attribute. This can throw off spoofed statistical data. **This does NOT occur during normal game play while the application is running.**  

### Admin/Reviewer Dashboard  
- Deleting a Question:  
  - **Fixed.** See [commit](https://github.com/dsiver/SnapTrivia/commit/4d378901e082c1e6b3ac6253353c6d786fe847d6).  


### Game Play  
- Refreshing page after starting a new game creates duplicates in the database.  
  - **This has been fixed.** See [commit](https://github.com/dsiver/SnapTrivia/commit/4a1124f4f861962e141842bbc84aa3e203e1176e).  
- Back button and page caching allows players to go back and answer a question.  
  - **This has been fixed.** See Lines [150 - 152](https://github.com/dsiver/SnapTrivia/commit/0afe0ccaf0b7c9e3bd642fa2212e8ca5f42f584e)  

## Testing 
### Method Used  
When a particular class method was created, unit tests were created to ensure it functions appropriately.
Testing was performed using existing test infrastructure in Ruby on Rails. These tests utilize ActiveSupport::TestCase and are located in the folder `test/models/`. The name of the test corresponds with the model with the following convention: `model-name_test.rb`.  
- For example: a test of a `Challenge` model would be: `challenge_test.rb`.  

### Running Tests  
To prepare the test database, type `rake db:test:prepare`  

All model tests can be run from the console by typing: `rake test:models` in the application's root folder.  
Individual tests can be run with: `rake test TEST='path to test'`  
- For example: `rake test TEST=test/models/challenge_test.rb`  

## Notes  
### Site Style  
There are existing issues with CSS, site style, and page display. These issues merely affect the overall look of the site and presentation of pages.  
### Implementation  
The application uses *Traditional* dynos on Heroku consisting of **one** web dyno to keep development costs low. The dyno will sleep after a period of inactivity and is **required to sleep a minimum of 6 hours per day**. If navigating to the site during sleep time, you may experience an abnormal load time as the dyno warms up. It is possible for the dyno to fail during this process and will need to be manually started from the online Heroku Dashboard.  

The database consists of a *non-production-tier* or *hobby-tier* or *Hobby Dev* Postgres database to keep costs to a minimum. Use of another tier would require additional costs.  