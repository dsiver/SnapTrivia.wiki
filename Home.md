#Welcome to the SnapTrivia wiki!

SnapTrivia is a Capstone project for CS 4982, University of West Georgia, Fall, 2015.

###Authors:
- Bill Cahill
- Kristi Chastain
- David Siver

####[Project Proposal](https://drive.google.com/a/westga.edu/file/d/0BwEswiTG0m4hNUxDWEM1WXpaVGs/view?usp=sharing)

# Final Submission  
Heroku url: [SnapTrivia](https://snaptrivia.herokuapp.com/)  
###Installation Notes:  
1. Open terminal window and navigate to root folder of application  
2. Run bundle install to install missing gems: bundle install 
3. Set up database:  
    1. Rake db:drop  
    2. Rake db:create  
    3. Rake db:seed   
4. Start rails server: rails s  

### Admin Acct  
admin@admin.com,   12345678  

### Additional User Accts   
* tinkerbell@disney.org, password  
* leonardo@tmnt.org, password  

### Bugs & Missing Features  
#### Game  
* Allow players to submit question implemented, but screen hangs up after submission, so the link has been excluded from access  
* Allow players to rate questions missing  
* Leveling missing  
* Question presented based on user level missing  
* Challenges started, but not completed
* Power-ups missing  
* Sounds missing  

#### Game Management  
* Search for user missing  
* Resign from active game missing  

#### Account Management  
* User location missing  
* Pictures only display for Google+ / Facebook (something to do with Heroku won't allow uploading of pictures to standard user accounts)  

####Statistics  
* Achievements missing  
* Record vs specific opponent started - not completed  
* Weekly & Monthly site statistics missing


### Testing 
#### Method Used  
Testing was performed using existing test infrastructure in Ruby on Rails. These tests utilize ActiveSupport::TestCase and are located in test/models/. The name of the test corresponds with the name of the model. For example: a test of a Challenge model would be 'challenge_test.rb'.  
* When a particular class method was created, test cases were designed to ensure the method functioned as prescribed.  
* These tests can be run from the console by typing 'rake test:models'.  

### Known Bugs  
#### Gameplay  
* Refresh of game page duplicates game in database  

#### Messaging
* Messages flag denoting 'read' or 'unread' does not work 100% of the time.  
  
***
  
#### Milestone 1 - Progress 
User types (Admin, Reviewer, User) - David Siver  
Game Page & Login Page created - David Siver  
Login authentication using [Devise](https://github.com/plataformatec/devise) gem - David Siver  
Controller (javascript) for game wheel - Bill Cahill  
Game wheel added to game page - Bill Cahill  
Created Welcome and Rules pages - Kristi Chastain  
Changed root to Welcome page - Kristi Chastain  


#### Milestone 2 - Progress
Facebook / Google+ login functioning - David Siver  
Email signup / login functioning - David Siver  
Admin / Reviewer pages added - David Siver  
Mobile view partially functioning - Kristi Chastain  
Rules page content added - Kristi Chastain  
Made changes to game wheel - Bill Cahill  
Question / Subject database - Bill Cahill  
Views / controllers for questions created - Bill Cahill  
Passing data from spin wheel to controllers for subject - Bill Cahill  
Account Management - Completed (moved up from Milestone 3) - David Siver  

Items added not from original timeline:  
Codeship / Heroku implemented - Kristi Chastain  
https://snaptrivia.herokuapp.com/  
Transition to Postgresql for Heroku compatibility - Kristi Chastain  


Items still pending - adjustments to timeline  
Achievements - Move to Milestone 4  
Implement leveling criteria - Move to Milestone 4  
Implement power-ups - Move to Milestone 4  
Quit/resign a game - Move to Milestone 3  
Question answer / timer - Move to Milestone 3  

Several milestone 2 items were moved to Milestone 3 or 4 as they are dependent on completion of the basic game functionality which is still in process.  

####Milestone 3 Progress
Modal question page displays - Bill Cahill  
Category spinner chooses correct question based (except bonus) - Bill Cahill  
Question timer - Bill Cahill  
Added 6 questions (1 per category) to Question DB - Kristi Chastain  

Items still pending - adjustments to timeline:  
Player vs Player functionality - Milestone 4  
Bonus category - player piece selection - Milestone 4   
Quit / resign a game - Milestone 4  
Rewards / Challenge system - Milestone 4  
Rankings / stats - Milestone 4  
Question approval - Milestone 4  
Allow player to rate questions - Milestone 4  
Choose opponent - Milestone 4  

####Milestone 4  
Basis for achievements added - 1 achievement in: Kristi  
Placeholder for advertising visible on localhost - not available on production - Kristi  
Changed home page to main game page instead of "welcome" - Kristi  
Modified CSS for game page - Kristi  
Moved navigation links for Rules and Game page - to Main navigation strip at top of page - Kristi  
In-house messaging system created - David
Reviewers notified of newly created Questions that are pending approval - David  
Reviewers taken directly to the Question in the Dashboard from system message - David  
Reviewers do not have to edit Question properties to approve them, simply check to approve - David  
Users can message Admin to request for Reviewer role - David  
Admin can go directly to the User in the Dashboard to approve Reviewer request from message - David  


Items still pending - adjustments to timeline:  
Need to add remaining 4 achievements - need game stats generated to create them  
Need to add powerups  
Player search  
Allow players to rate questions  
Finish player vs player functionality  
Challenges 
Bonus round  
Rankings - Stats  
Quit - resign a game  

#### Resources
Website used with great instructions for making installation of Postgres hassle free:
  https://www.codefellows.org/blog/three-battle-tested-ways-to-install-postgresql

Codeship: https://codeship.com/  
Heroku: http://www.heroku.com/  
Heroku Toolbelt: https://toolbelt.heroku.com/  
Bootstrap snippets: http://bootsnip.com/  