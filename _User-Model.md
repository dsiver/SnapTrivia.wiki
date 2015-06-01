# Summary  

## Available Constants  
- `NEW_LEVEL`, `SAME_LEVEL`  
used to denote or check if a `User` has leveled up  
- `BEGINNER`, `INTERMEDIATE`, `ADVANCED`, `EXPERT`  
used to denote the `User`'s experience level  
- `COST_EXTRA_TIME`, `COST_REM_WRONG_ANSWERS`, `COST_SKIP_QUESTION`  
used to set price of each power up

## Creation  

## Instance Methods  

### `apply_question_results(subject, result)`  
- increments `User`'s total count by 1 and correct attribute for the `Subject` passed as a parameter if result is `Question::CORRECT`  
- levels up the player if the result is `Question::CORRECT`  
- possibly gives an `Achievement` based upon their level  

### `apply_game_result(game_id)`  
- updates `User`'s `total_games` and `total_wins` attributes accordingly  
- possibly gives `Achievement` based upon `total_wins`  

### `use_extra_time`, `use_remove_wrong_answers`, `use_skip_question`  
- deducts the cost of the related power up from `User` `coins` attribute  

### `has_extra_time?`, `has_remove_wrong_answers?`, `has_skip_question?`  
- `true`/`false` based upon presence of enough coins to use the power up    

### `give_badge`  
- gives possible `Achievement` based upon `level`  

### `has_badge(badge_id)`  
- `true`/`false` based upon presence of related `badge`  

### `experience_level`  
- returns  
    - `User::BEGINNER` if `level` 1 - 10  
    - `User::INTERMEDIATE` if `level` 11 - 20  
    - `User::ADVANCED` if `level` 21 - 30  
    - `User::EXPERT` if `level` 31 and up  

### `give_winner_trophy`  
- gives an `Achievement` based upon number of `total_wins`  

### `user_messages`  
- returns:  
a collection of the `User`'s read and unread `Messages`  

# Tests  

## Instance Methods  

### `add_point_correct_questions`  
- increases value by 1  

### `use_extra_time`, `use_skip_question`, `use_remove_wrong_answer`  
- decreases appropriate cost of power up when called on a `User`  