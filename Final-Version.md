# Final Version  
### Missing Features  

### Known Bugs  
#### Game Play  
- When seeding the database, hyper-threading can affect randomly generated player statistical data. This is due to a game's players being modified concurrently, despite locks placed on objects during processes in the `seed.rb` file. At times, a player's `answers_correct` attribute can be greater than their `total_correct` attribute. This can throw off spoofed statistical data. **This does NOT occur during normal game play while the application is running.**  
- Refreshing page after starting a new game creates duplicates in the database. This is related to Rails 4 and Turbolinks.  
- Back button and page caching allows players to go back and answer a question.  

### Testing 
#### Method Used  
When a particular class method was created, unit tests were created to ensure it functions appropriately.
Testing was performed using existing test infrastructure in Ruby on Rails. These tests utilize ActiveSupport::TestCase and are located in the folder `test/models/`. The name of the test corresponds with the model with the following convention: `model-name_test.rb`.  
- For example: a test of a `Challenge` model would be: `challenge_test.rb`.  

#### Running Tests  
To prepare the test database, type `rake db:test:prepare`  

All model tests can be run from the console by typing: `rake test:models` in the application's root folder.  
Individual tests can be run with: `rake test TEST='path to test'`  
- For example: `rake test TEST=test/models/challenge_test.rb`  