# Summary  

## Available Constants  
None

## Creation  

## Instance Methods  

### apply_question_results(subject, result)  
- increments User's correct and total count by 1 for the subject passed as a parameter if result is Question::CORRECT  

### give_power_up(type)  
- gives a particular user 1 power up for the given type  

### take_power_up(type)  
- removes one power up from the user by given type  

### power_ups(type)  
- returns the number of power ups a user has by type  

### user_messages  
- returns a collection of the user's read and unread messages  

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