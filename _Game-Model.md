# Summary  

## Available Constants  
- `GAME_OVER`:  
game_status attribute after game has ended  
- `ACTIVE`:  
game_status attribute if game is ongoing  
- `BONUS_FALSE`:  
bonus attribute value if normal round  
- `BONUS_TRUE`:  
bonus attribute value if bonus round  
- `WINNER`:  
can be used to signal a winner  
- `LOSER`:  
can be used to signal a winner  

## Creation  
Created via default constructors.  

## Class Methods  
#### `games_by_user(user_id)`

## Instance Methods  

# Tests  

## Instance Methods  

### `active?`  
- `true` if `game_status` is `Game::ACTIVE`    
- `false` if `game_status` is `Game::GAME_OVER`  

### `finished?`  
- `false` if `game_status` is `Game::ACTIVE`    
- `true` if `game_status` is `Game::GAME_OVER`  

### `normal_round?`  
- `true` if 3 correct and no `Challenge`  
- `false` if 3 correct and `Challenge` attribute changed  

### `bonus?`  
- `false` after 1st and 2nd correct in normal round  
- `true` after 3rd correct in normal round  
- `false` after 4th correct `Question` in normal round  

### `player1_trophies`  
- returns as expected according to `Game` attributes  

### `player2_trophies`  
- returns as expected according to `Game` attributes  

### `get_available_trophies(user_id)`  
- returns the trophies the player is missing according to `user_id`  

### `can_challenge?`  
The tests for trophies include:  
- for none
- each has the same
- each has 1, both different
- each has multiple, all same
- each has multiple, all different
- each has multiple, some different
- challenger has nothing to wager
- challenger has nothing to win  

### `set_challenge`  
- returns  
    - `true` if no ongoing `Challenge` exists or existing `Challenges` ended 
    - `false` if an ongoing `Challenge` exists  
- effects on `Game.challenge` attribute  
    - `Challenge::CHALLENGE_YES` when no ongoing `Challenge`  
    - remains same if ongoing `Challenge`  

### `get_wagerable_trophies` & `get_winnable_trophies`  
Tests for trophies include:  
- none in common
- one in common
- some in common
- all in common  

### `end_round(user_id)`  
- ends player's turn according to `user_id`  

### `end_game`  
- sets `game_status` attribute to `Game::GAME_OVER`  

### `give_trophy(subject, user_id)`  
- attribute `answers_correct` resets after method call  
- gives both players the correct trophy    

### `take_trophy(subject, user_id)`  
- takes trophy from appropriate player  

### `apply_to_normal_round(subject, user_id, result)`  
- increments `answers_correct` for 1st three `Questions`, resets to 0 after 4th  
- `bonus` remains `false` from 1 - 2 correct, and changes back after 4th correct  
- ends round after `Question` answered incorrectly for either player  
- gives trophy to appropriate player after 4th `Question` correct  
- ends `Game` when player wins  

### `apply_challenge_results`  
- trophies stay in place if there is a tie  
- awards/removes appropriate player trophies when there is a winner  

### `player_wins?(user_id)`  
- `true` if `user_id` matches player with most trophies  
- `false` if does not match  