# Summary  

## Available Constants  
- `CHALLENGE_YES`:  
can be used as a signal by other models to indicate an ongoing challenge  
- `CHALLENGE_NO`:  
can be used as a signal by other models to indicate no challenge is ongoing  
- `RESULT_OPPONENT_TURN`:  
returned when the challenger's turn is over  
- `RESULT_TIE`:  
returned if both player's scores are the same  
- `RESULT_WINNER`:  
returned if either player wins  
- `MAX_NUM_QUESTIONS_NO_BONUS`:  
the maximum number of questions if no tie breaker  
- `MAX_NUM_QUESTIONS_CHALLENGER`:  
the maximum number of questions a challenger is allowed to answer  
- `MAX_NUM_QUESTIONS_OPPONENT`:  
the maximum number of questions an opponent can answer including tie breaker  
- `DEFAULT_WINNER_ID`:  
value of Challenge's winner_id attribute at creation and if tie  

## Creation  
Utilize the create_challenge instance method  

## Class Methods  

#### `create_challenge(game_id, challenger_id, opponent_id, wager, prize)`  
- `game_id`, `challenger_id`, and `opponent_id` should be integers `> 0`  
- `wager` and `prize` should be 'trophies' awarded to players pertaining to `Question` subjects  
https://github.com/dsiver/SnapTrivia/wiki/Subject-Model

## Instance Methods  

#### `generate_question_ids`  
Gets a random `Question` by each category and sets all of its id attributes accordingly.  

#### `apply_question_result(user_id, result, bonus_flag, question_number)`  
- `params`  
    - `user_id`: the `id` of the `User` answering the `Question`. Typically the `current_user`  
    - `result`: needs to be a constant from the `Question` object. `Question::INCORRECT` or `Question::CORRECT`  
    - `bonus_flag`: needs to be a constant from the `Game` object. `Game::BONUS_TRUE` or `Game::BONUS_FALSE`  
    - `question_number`: should be an `int` value `1 - 7`  
- `return` value  
    - `Challenge::RESULT_OPPONENT_TURN` after the challenger answers the 6th `Question`.
    - `Challenge::RESULT_TIE` if there is a tie after each player gets the first 6 `Questions`  
    - `Challenge::RESULT_WINNER` if there is a winner. This does not return the winner's `id`.

# Tests  

## Class Methods  

### `get_ongoing_challenge(game_id, challenger_id, opponent_id)`  
- returns appropriate `Challenge`  
    - if multiple `Challenges` exist  
    - if a `Game` has multiple `Challenges`  

### `get_ongoing_challenge_by_game(game_id)`  
- returns appropriate `Challenge`  
    - if multiple `Challenges` exist  
    - if a `Game` has multiple `Challenges`  

## Instance Methods  

### `challenger_winner?`  
- `true` if 1v0, 6v1  
- `false` if 0v1, 1v1  

### `opponent_winner?`  
- `true` if 0v1  
- `false` if 1v0  
- `false` if tie  

### `tie?`  
- `true` if 0v0  

### `winner?`  
- `true` if challenger or opponent scores higher  
- `false` if tie  

### `set_winner`  
- `winner_id == challenger_id`  

### `add_correct_answer(user_id)`  
- increments both challenger and opponent scores  

### `apply_challenge_result(user_id, result, bonus_flag, question_number)`  

#### raises error when  
- `Question` number does not match counter  
- challenger gets `Question` number > 6 while `bonus` is `false`  
- challenger gets a `Question` while `bonus` is `true`  
- opponent gets `Question` number > 6 while `bonus` is `false`  
- opponent gets `Question` number != 7 while `bonus` is `true`  

#### nothing is raised when  
- opponent gets 7th `Question` while `bonus` is `true`  

#### `challenger_correct`  
- 1 after 1st `Question` correct  
- 0 after 1st `Question` incorrect  

#### `opponent_correct`  
- 0 after challenger turn  
- 1 after 1st `Question` correct  
- 7 after 6 correct in a row followed by bonus `Question`  

#### `winner_id`  
- `==` `opponent_id`  
    - after opponent answers bonus `Question` correctly  
    - 0v1, 5v6  
- `==` `challenger_id`  
    - after opponent answers bonus `Question` incorrectly  
    - 1v0, 6v5  

#### `counter`  
- `==` `0` after initialization
- using `apply_question_results`  
    - incremented by 1 from 1 - 6 times with either `Question::CORRECT` or `Question::INCORRECT` for challenger and opponent with `Game::BONUS_FALSE`  
    - `==` `7` after opponent gets 6 `Questions` followed by `Game::BONUS_TRUE`  

### `get_total_correct`  
- using `challenger_id`  
    - checked against actual score  
    - not opponent's  
- using `opponent_id`  
    - actual score  
    - not challenger's  

### `get_question_id_by_counter`  
- returns `id`'s of `Questions` by `Subject`, in alphabetical order from 1-6, and a random `Question` at 7  