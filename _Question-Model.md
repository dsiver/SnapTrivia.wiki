# Summary  

## Available Constants  
- Results of answers:  
    - CORRECT: should be used to indicate when a question has been answered correctly  
    - INCORRECT: should be used to indicate when a question has been answered incorrectly  
- For Question related power ups  
    - EXTRA_TIME: use when requesting extra time to answer the question  
    - REMOVE_WRONG_ANSWERS: use when requesting to remove two wrong answers  
    - SKIP_QUESTION: use when requesting to skip a particular question  
- For difficulty  
    - DIFFICULTY_LOW  
    - DIFFICULTY_MEDIUM  
    - DIFFICULTY_HIGH  

## Creation  

## Class Methods  

### questions_by_difficulty(level, subject)  
- params:  
    - level = DIFFICULTY constants in Question model  
https://github.com/dsiver/SnapTrivia/wiki/Question-Model  
    - subject = Constants in Subject Model  
https://github.com/dsiver/SnapTrivia/wiki/Subject-Model

- returns:  
All questions based upon that difficulty level and subject  

### questions_by_user_experience(experience_level, subject)  
- params:  
    - constants in User model  
https://github.com/dsiver/SnapTrivia/wiki/User-Model  
- returns:
    - questions by experience level of user
    - BEGINNER 3/4 chance DIFFICULTY_LOW, 1/4 chance DIFFICULTY_MEDIUM  
    - INTERMEDIATE 3/4 chance DIFFICULTY_MEDIUM, 1/4 chance DIFFICULTY_LOW  
    - ADVANCED 3/4 chance DIFFICULTY_MEDIUM, 1/4 chance DIFFICULTY_HIGH  
    - EXPERT 3/4 chance DIFFICULTY_HIGH, 1/4 chance DIFFICULTY_MEDIUM  
  
## Instance Methods  

# Tests  

## Class Methods  

### questions_by_subject(subject)  
- checked to ensure no other subject contained in returned collection  
- verified query did not simply find the first question and quit  