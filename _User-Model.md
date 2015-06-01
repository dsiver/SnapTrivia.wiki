# Summary  

## Available Constants  
- NEW_LEVEL, SAME_LEVEL  
used to denote or check if a user has leveled up  
- BEGINNER, INTERMEDIATE, ADVANCED, EXPERT  
used to denote the user's experience level

## Creation  

## Instance Methods  

### apply_question_results(subject, result)  
- increments User's total count by 1 and correct attribute for the subject passed as a parameter if result is Question::CORRECT  
- levels up the player if the result is Question::CORRECT  
- possibly gives an Achievement based upon their level  

### apply_game_result(game_id)  
- updates user's total_games and total_wins attributes accordingly  
- possibly gives achievement based upon total_wins  

### give_extra_time, give_remove_wrong_answers, give_skip_question  
- gives the user 1 of the related power up  

### use_extra_time, use_remove_wrong_answers, use_skip_question  
- takes 1 of the related power up from user  

### has_extra_time?, has_remove_wrong_answers?, has_skip_question?  
- true/false based upon presence of power up  

### give_power_up(type)  
- params:  
    - constants in Question  
https://github.com/dsiver/SnapTrivia/wiki/Question-Model  
- gives a particular user 1 power up for the given type  

### take_power_up(type)  
- params:  
    - constants in Question  
https://github.com/dsiver/SnapTrivia/wiki/Question-Model  
- removes one power up from the user by given type  

### power_ups(type)  
- params:  
    - constants in Question  
https://github.com/dsiver/SnapTrivia/wiki/Question-Model  
- returns:  
the number of power ups a user has by type  

### give_badge  
- gives possible Achievement based upon level  

### has_badge(badge_id)  
- true/false based upon presence of related badge  

### experience_level  
- returns  
    - User::BEGINNER if level 1 - 10  
    - User::INTERMEDIATE if level 11 - 20  
    - User::ADVANCED if level 21 - 30  
    - User::EXPERT if level 31 and up  

### give_winner_trophy  
- gives an Achievement based upon number of total_wins  

### user_messages  
- returns:  
a collection of the user's read and unread messages  

# Tests  

## Instance Methods  

### add_point_correct_questions  
- increases value by 1  

### power_ups 
- is 0 when a user doesn't have any of a particular power up  

### give_extra_time, give_skip_question, give_remove_wrong_answer  
- is increased by one when called on a User  

### use_extra_time, use_skip_question, use_remove_wrong_answer  
- decreases by by one when called on a User  