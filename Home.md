# Football match simulation in Clojure

# Documentation for used functions
## 1. Helper functions
Functions in this namespace are used to do other, important but common things. 
```markdown
## make-player

Creates a player map with all relevant football attributes.

### Parameters

 Name         Type    Description                 

 id          int     Unique player ID             
 name        string  Player name                  
 pace        int     Speed attribute              
 shooting    int     Shooting ability             
 passing     int     Passing ability              
 dribbling   int     Dribbling skill              
 defending   int     Defensive ability            
 goalkeeping int     Goalkeeping skill            
 physical    int     Physical strength            
 vision      int     Playmaking vision            
 stamina     int     Endurance                    
 composure   int     Calmness under pressure      
 crossing    int     Crossing ability             
 tackling    int     Tackling skill               

# # # Returns

```clojure
{:id 13
 :name "Dani Alves"
 :pace 85
 :shooting 10
 :passing 80
 :dribbling 82
 :defending 75
 :goalkeeping 10
 :physical 10
 :vision 78
 :stamina 84
 :composure 72
 :crossing 70
 :tackling 88
 :something 72}
