# Football match simulation in Clojure

# Documentation for used functions
## I Helper functions
Functions in this namespace are used to do other, important but common things. 

### 1. make-player

Creates a player map with detailed football attributes and initialized match statistics.```

### Parameters
```markdown
 Name            Type    Description                        

 id              int     Unique player ID                   
 name            string  Player name                        
 skill           int     Overall skill rating               
 goal-keeping    int     Goalkeeping ability                
 defense         int     Defensive skill                    
 passing         int     Passing skill                      
 attack          int     Offensive skill                    
 handling        int     Goalkeeping handling               
 reflexes        int     Goalkeeper reflexes                
 positioning     int     Player positioning                 
 technique       int     Technical ability                  
 shot-power      int     Power of shots                     
 finishing       int     Finishing skill                    
 strength        int     Physical strength                  
 speed           int     Running speed                      
```
### Function call

```clojure
(make-player 13 "Dani Alves" 85 10 80 82 75 10 10 78 84 72 70 88 72)
```
### Returns
A map with the following structure is returned. Please notice that map contains key-value pairs that will be used later, for calculating player stats:
```markdown
{:id 13 :name "Dani Alves" :skill 85 :goal-keeping 10 :defense 75 :passing 80 :attack 82
:handling 10 :reflexes 12 :positioning 78 :technique 84 :shot-power 72 :finishing 70 :strength 88
:speed 90 :saves 0 :passes 0 :good-passes 0 :shots 0 :shots-on-goal 0 :goals 0
:duels 0 :duels-won 0 :crosses 0 :offsides 0 :fouls 0 :yellow-cards 0 :red-card 0}
```