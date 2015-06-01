# Summary  

## Available Constants  

### USER_ACTION  

#### New user registration  
    NEW_USER  
    NEW_USER_ICON  

#### GAME_PLAY related  
    Wins first game  
    FIRST_WIN  
    FIRST_WIN_ICON  

#### Player levels up  
    BEGINNER  
    BEGINNER_ICON  

    INTERMEDIATE  
    INTERMEDIATE_ICON  

    ADVANCED  
    ADVANCED_ICON  

    EXPERT  
    EXPERT_ICON  

#### IDS  
    NEW_USER_ID  
    BEGINNER_ID  
    INTERMEDIATE_ID  
    ADVANCED_ID  
    EXPERT_ID  
    FIRST_WIN_ID  

### Accessing  
To access these constants, prefix the name with Merit::BadgeRules.  

For example: If you want to display the trophy icon for the particular Achievement on a page, type Merit::BadgeRules::EXPERT_ICON.  

To display a user's achievements, iterate through their 'badges' via method call on the user instance. The call returns an array. For example: `current_user.badges.each do |badge| badge.custom_fields[:icon] badge.description end`