# Final Version  
### Missing Features  

### Known Bugs  
#### Game Play  
- Refreshing page after starting a new game creates duplicates in the database  
- Back button and page caching allows players to go back and answer a question  

### Testing 
#### Method Used  
Testing was performed using existing test infrastructure in Ruby on Rails. These tests utilize ActiveSupport::TestCase and are located in test/models/. The name of the test corresponds with the name of the model. For example: a test of a Challenge model would be 'challenge_test.rb'.  
- When a particular class method was created, test cases were designed to ensure the method functioned as prescribed.  
- All model tests can be run from the console by typing 'rake test:models'  
- Individual tests can be run by typing rake test TEST='path to test'  
    - For example: 'rake test TEST=test/models/challenge_test.rb'