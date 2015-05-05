# Tests  

### apply_question_results  

#### challenger_correct  
* 1 after 1st question correct  
* 0 after 1st question incorrect  

#### opponent_correct  
* 0 after challenger turn  
* 1 after 1st question correct  
* 7 after 6 correct in a row followed by bonus question  

#### return value  
* Challenge::RESULT_OPPONENT_TURN  
    * not returned after bonus question correct  
    * returned after challenger's 6th question  
* Challenge::RESULT_TIE  
    * not returned after opponent gets bonus question correct  
    * not returned after opponent answers 6th question incorrectly  
    * returned if tie  
* Challenge::RESULT_WINNER  
    * returned after opponent gets bonus question correct  
    * returned after opponent gets 6th question incorrect  

#### raises error when  
* question number does not match counter  
* challenger gets question number > 6 while bonus is false  
* challenger gets a question while bonus is true  
* opponent gets question number > 6 while bonus is false  
* opponent gets question number != 7 while bonus is true  

#### nothing is raised when  
* opponent gets 7th question while bonus is true  

#### winner_id  
* == opponent_id  
    * after opponent answers bonus question correctly  
    * 0v1, 5v6  
* == challenger_id  
    * after opponent answers bonus question incorrectly  
    * 1v0, 6v5  

#### get_total_correct  
* using challenger_id  
    * checked against actual score  
    * not opponent's  
* using opponent_id  
    * actual score  
    * not challenger's  

#### counter  
* == 0 after initialization
* using apply_question_results  
    * incremented by 1 from 1 - 6 times with either Question::CORRECT or Question::INCORRECT for challenger and opponent with Game::BONUS_FALSE  
    * == 7 after opponent gets 6 questions followed by Game::BONUS_TRUE  