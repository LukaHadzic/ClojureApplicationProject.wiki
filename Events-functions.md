## II Event functions
Functions in this namespace represent events that can happend during match simulation like pass, shot and so on. In this namespace there are also some functions that are used just to update state informations in order match map to be consistent. 

### 1. update-shot

If it's decided that shot is not saved, this function is called. It updates statistic attributes of ball holder who took the shot, but only in [:possession :team :players :zone], not in :ball-holder. If goal occured, it increments :shots, :shots-on-goal and :goals attributes, and if goal didn't occur, only :shots is incremented.

### Parameters
```markdown
 Name        Type        Description                        

 state       map         Match map that contains all data of current match state.    
 is-goal     int         Integer number, 1 if goal occurred or 0 if didn't.
```
#### State map structure
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :shots 0 :shots-on-goal 0 :goals 0 ...}]} :goals 0}
 :away {:team away-team :goals 0}
 :minute 0
 :time 0
 :possession :home
 :zone :attack
 :phase :resume
 :ball-holder {:id 11 :name "Gareth Bale" :shots 0 :shots-on-goal 0 :goals 0 ...}
 :log {:home [] :away []}}
```

### Function call

```clojure
(update-shot el-classico 1)
```

### Return value
Match map that contains updated data of player's attributes. Note that :ball-holder map isn't updated - those statistic attributes are not relevant and also not needed.
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :shots 1 :shots-on-goal 1 :goals 1 ...}]} :goals 0}
 :away {:team away-team :goals 0}
 :minute 0
 :time 0
 :possession :home
 :zone :attack
 :phase :resume
 :ball-holder {:id 11 :name "Gareth Bale" :shots 0 :shots-on-goal 0 :goals 0 ...}
 :log {:home [] :away []}}
```

### 2. finish-shot

This function is called after it's decided that shot isn't saved, to update state information. If goal occurred - :possession is set to opposite team from team in possession, :zone to :attack, :phase to :resume, new ball holder is picked from :attack zone of opposite team, relevant shooter's statistic attributes are updated, also :goals attribute of scoring team and relevant logs are written. If goal didn't occur, that means that shooter missed and ball ended outside the pitch - :possession is set to opposite team from team in possession, :zone to :goalkeeper, :phase to :goal-out, new ball holder is goalkeeper of opposite team, relevant shooter's statistic attributes are updated and relevant logs are written. 

### Parameters
```markdown
 Name      Type        Description                        

 state     map         Match map that contains all data of current match state.     
 event     keyword     Keyword that represents how shot ended, from set {:goal :miss}.
```
#### State map structure
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :shots 0 :shots-on-goal 0 :goals 0 ...}]} :goals 0}
 :away {:team away-team :goals 0}
 :minute x
 :time y
 :possession :home
 :zone :attack
 :phase :attack
 :ball-holder {:id 11 :name "Gareth Bale" :shots 0 :shots-on-goal 0 :goals 0 ...}
 :log {:home [...] :away [...]}}
```

### Function call

```clojure
(finish-shot el-classico goal)
```

### Return value
Match map that contains all updated data of match state after event and of player's attributes. Note that :ball-holder map isn't updated - those statistic attributes are not relevant and also not needed.
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :shots 1 :shots-on-goal 1 :goals 1 ...}]} :goals 1}
 :away {:team away-team :goals 0}
 :minute xx
 :time yy
 :possession :away
 :zone :attack
 :phase :resume
 :ball-holder {:id 22 :name "Neymar" ...}
 :log {:home [... :goal] :away [... :conceded-goal]}}
```

### 3. goal

If it's decided that goal occurred, this function is called. It only calls event-function 2. finish-shot in order to update relevant information about match state after event, providing :goal as event.

### Parameters
```markdown
 Name        Type        Description                        

 state       map         Match map that contains all data of current match state.  
```
#### State map structure
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :shots 0 :shots-on-goal 0 :goals 0 ...}]} :goals 0}
 :away {:team away-team :goals 0}
 :minute x
 :time y
 :possession :home
 :zone :attack
 :phase :attack
 :ball-holder {:id 11 :name "Gareth Bale" :shots 0 :shots-on-goal 0 :goals 0 ...}
 :log {:home [...] :away [...]}}
```

### Function call

```clojure
(miss el-classico)
```

### Return value
Match map that contains all updated data of match state after event and of player's attributes. Note that :ball-holder map isn't updated - those statistic attributes are not relevant and also not needed.
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :shots 1 :shots-on-goal 1 :goals 1 ...}]} :goals 1}
 :away {:team away-team :goals 0}
 :minute xx
 :time yy
 :possession :away 
 :zone :attack
 :phase :resume
 :ball-holder {:id 22 :name "Neymar" ...}
 :log {:home [... :goal] :away [... :conceded-goal]}}
```

### 4. miss

If it's decided that goal didn't occur, this function is called. It only calls event-function 2. finish-shot in order to update relevant information about match state after event, providing :miss as event.

### Parameters
```markdown
 Name        Type        Description                        

 state       map         Match map that contains all data of current match state.  
```
#### State map structure
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :shots 0 :shots-on-goal 0 :goals 0 ...}]} :goals 0}
 :away {:team away-team :goals 0}
 :minute x
 :time y
 :possession :home
 :zone :attack
 :phase :attack
 :ball-holder {:id 11 :name "Gareth Bale" :shots 0 :shots-on-goal 0 :goals 0 ...}
 :log {:home [...] :away [...]}}
```

### Function call

```clojure
(miss el-classico)
```

### Return value
Match map that contains all updated data of match state after event and of player's attributes. Note that :ball-holder map isn't updated - those statistic attributes are not relevant and also not needed.
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :shots 1 :shots-on-goal 0 :goals 0 ...}]} :goals 0}
 :away {:team away-team :goals 0}
 :minute xx
 :time yy
 :possession :away
 :zone :goalkeeper
 :phase :goal-out
 :ball-holder {:id 12 :name "Victor Valdes" ...}
 :log {:home [... :miss] :away [... :ball-won]}}
```

### 5. shot-saved

This function is called when it's decided that shot is saved by the goalkeeper. It checks if ball gone out of the pitch after save (next will be corner event), if goalkeeper caught the ball, or ball just bounced to some other player. Function updates all relevant match state data to ensure that there will be no not valid or outdated informations.

### Parameters
```markdown
 Name       Type        Description                        

 state      map          Match map that contains all data of current match state
```

#### State map structure
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :shots 0 :shots-on-goal 0 :goals 0 ...}]} :goals 0}
 :away {:team ... :players {... :goalkeeper [{:id 12 :name "Victor Valdes" :saves 0 ...}]} :goals 0}
 :minute x
 :time y
 :possession :home
 :zone :attack
 :phase :attack
 :ball-holder {:id 11 :name "Gareth Bale" :shots 0 :shots-on-goal 0 :goals 0 ...}
 :log {:home [...] :away [...]}}
```

### Function call

```clojure
(shot-saved el-classico)
```

### Return value
Match map that contains all updated data of match state and player's attributes after event. Note that :ball-holder map isn't updated - those statistic attributes are not relevant and also not needed.
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :shots 1 :shots-on-goal 1 :goals 0 ...}]} :goals 0}
 :away {:team away-team :goals 0}
 :minute xx
 :time yy
 :possession :away
 :zone :goalkeeper
 :phase :goalkeeper
 :ball-holder {:id 12 :name "Victor Valdes" saves 1 ...}
 :log {:home [... :miss] :away [... :shot-saved]}}
``` 

### 6. shot

This function is called when player takes a shot. It just have to navigate match map to corresponding function, based on results of helper functions responsible for game logic. If it's decided that shot is saved this function calls event's function 4. shot-saved, if it's decided that goal happened, it calls event's function 5. goal and so on. At the end, it uses helper's function 4. wrap-return, to return time duration of shot, which is gathered using event's function ??? get-shot-duration. 

### Parameters
```markdown
 Name       Type        Description                        

 state      map          Match map that contains all data of current match state
```

#### State map structure
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :shots 0 :shots-on-goal 0 :goals 0 ...}]} :goals 0}
 :away {:team ... :players {... :goalkeeper [{:id 12 :name "Victor Valdes" :saves 0 ...}]} :goals 0}
 :minute x
 :time y
 :possession :home
 :zone :attack
 :phase :attack
 :ball-holder {:id 11 :name "Gareth Bale" :shots 0 :shots-on-goal 0 :goals 0 ...}
 :log {:home [...] :away [...]}}
```

### Function call

```clojure
(shot el-classico)
```

### Return value
Match map that contains all updated data of match state and player's attributes after event, wrapped in bigger map that also have information about duration of happened event - shot. Note that :ball-holder map isn't updated - those statistic attributes are not relevant and also not needed.
```markdown
{:new-state {:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :shots 1 :shots-on-goal 1 :goals 0 ...}]} :goals 0}
 :away {:team away-team :goals 0}
 :minute xx
 :time yy
 :possession :away
 :zone :goalkeeper
 :phase :goalkeeper
 :ball-holder {:id 12 :name "Victor Valdes" saves 1 ...}
 :log {:home [... :miss] :away [... :shot-saved]}}
 :event-duration 1.100417295632937}
``` 

### 7. update-pass

This function updates statistic attributes of ball holder who played the pass, but only in [:possession :team :players :zone], not in :ball-holder. If pass is good, it increments :passes and :good-passes attributes, and if it's bad, only :passes is incremented.

### Parameters
```markdown
 Name            Type         Description                        

 state           map          Match map that contains all data of current match state
 is-pass-good?   bool         True if pass is good and false if it's not
```

#### State map structure
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :passes 0 :good-passes 0 ...}]} :goals 0}
 :away {:team ... :players {... :goalkeeper [{:id 12 :name "Victor Valdes" :saves 0 ...}]} :goals 0}
 :minute x
 :time y
 :possession :home
 :zone :attack
 :phase :attack
 :ball-holder {:id 11 :name "Gareth Bale" :shots 0 :shots-on-goal 0 :goals 0 ...}
 :log {:home [...] :away [...]}}
```

### Function call

```clojure
(update-pass el-classico true)
```

### Return value
Match map that contains updated data of player's attributes. Note that :ball-holder map isn't updated - those statistic attributes are not relevant and also not needed. Also, please note that logs are not written in this function, it only updates player's statistic attributes. 
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :passes 1 :good-passes 1 ...}]} :goals 0}
 :away {:team ... :players {... :goalkeeper [{:id 12 :name "Victor Valdes" :saves 0 ...}]} :goals 0}
 :minute x
 :time y
 :possession :home
 :zone :attack
 :phase :attack
 :ball-holder {:id 11 :name "Gareth Bale" :shots 0 :shots-on-goal 0 :goals 0 ...}
 :log {:home [...] :away [...]}}
``` 

### 8. finish-pass

This function just updates all of match state map attributes, depending if pass was good or not. If pass was good, :possession stays the same, :zone, :phase and :ball-holder are changed with data provided when calling function. In team in possession's log is written :pass. If pass wasn't good, :possession is changed to opposite team, :zone, :phase and :ball-holder are changed with data provided when calling function. In team in possession's log is written :pass-ball-won, and in team who lost the ball log is written :pass-ball-lost. 

### Parameters
```markdown
 Name              Type         Description                        

 state             map          Match map that contains all data of current match state
 pass-end-team     keyword      Keyword from set {:home :away} that represents new team in possession  
 pass-end-zone     keyword      Keyword that represents zone next ball holder is located in
 pass-end-player   map          Map that represents one player, same as return value from helper function 1. make-player
 is-pass-good?     bool         True if pass is good and false if it's not
```

#### State map structure
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :passes 0 :good-passes 0 ...}]} :goals 0}
 :away {:team ... :players {... :goalkeeper [{:id 12 :name "Victor Valdes" :saves 0 ...}]} :goals 0}
 :minute x
 :time y
 :possession :home
 :zone :attack
 :phase :attack
 :ball-holder {:id 11 :name "Gareth Bale" :shots 0 :shots-on-goal 0 :goals 0 ...}
 :log {:home [...] :away [...]}}
```
#### Pass-end-player map structure
```markdown
{:id 10 :name "Karim Benzema" :skill 87 :goal-keeping 10 :defense 45 :passing 78 :attack 88
 :handling 10 :reflexes 10 :positioning 85 :technique 88 :shot-power 90 :finishing 82 :strength 82
 :speed 78 :saves 0 :passes 0 :good-passes 0 :shots 0 :shots-on-goal 0 :goals 0
 :duels 0 :duels-won 0 :crosses 0 :offsides 0 :fouls 0 :yellow-cards 0 :red-card 0}
```

### Function call

```clojure
(finish-pass el-classico :home :attack pass-end-player true)
```

### Return value
Match map that contains updated data of player's attributes. Note that :ball-holder map isn't updated - those statistic attributes are not relevant and also not needed. Also, please note that logs are not written in this function, it only updates player's statistic attributes. 
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :passes 1 :good-passes 1 ...}]} :goals 0}
 :away {:team ... :players {... :goalkeeper [{:id 12 :name "Victor Valdes" :saves 0 ...}]} :goals 0}
 :minute x
 :time y
 :possession :home
 :zone :attack
 :phase :attack
 :ball-holder {:id 10 :name "Karim Benzema" :shots 0 :shots-on-goal 0 :goals 0 ...}
 :log {:home [...] :away [...]}}
``` 

### 9. resume-good-pass

This function forces good pass - it's used to resume game, on kick off. At the end, it uses helper's function 4. wrap-return, to return time duration of pass, which is gathered using event's function ??? get-pass-duration.

### Parameters
```markdown
 Name         Type         Description                        

 state        map          Match map that contains all data of current match state
 zone-end     keyword      Keyword that represents zone where pass will end, and next ball holder is located in
```

#### State map structure
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :passes 0 :good-passes 0 ...}]} :goals 0}
 :away {:team ... :players {... :goalkeeper [{:id 12 :name "Victor Valdes" :saves 0 ...}]} :goals 0}
 :minute x
 :time y
 :possession :home
 :zone :attack
 :phase :attack
 :ball-holder {:id 11 :name "Gareth Bale" :shots 0 :shots-on-goal 0 :goals 0 ...}
 :log {:home [...] :away [...]}}
```

### Function call

```clojure
(resume-good-pass el-classico :attack)
```

### Return value
Match map that contains all updated data of match state and player's attributes after event, wrapped in bigger map that also have information about duration of happened event - pass. Note that :ball-holder map isn't updated - those statistic attributes are not relevant and also not needed. 
```markdown
{:new-state {:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :passes 1 :good-passes 1 ...}]} :goals 0}
 :away {:team ... :players {... :goalkeeper [{:id 12 :name "Victor Valdes" :saves 0 ...}]} :goals 0}
 :minute x
 :time y
 :possession :home
 :zone :attack
 :phase :attack
 :ball-holder {:id 10 :name "Karim Benzema" ...}
 :log {:home [... :pass] :away [...]}}
 :event-duration 0.700415379132937}
``` 
#### Edge case 
```markdown
If provided zone-end attribute is :penalty-box, it's the same as the :attack zone is provided.
```

### 10. handle-good-pass

If it's decided that pass should be good, that is checked again in this function. If player from team in possession is picked for new ball holder it means that pass was good, and this function calls events function 8. finish-pass in combination with helper function 4. wrap-return in order to end pass event and return proper value. 

### Parameters
```markdown
 Name         Type         Description                        

 state        map          Match map that contains all data of current match state
 zone-end     keyword      Keyword that represents zone where pass should end, and next ball holder should be located in
```

#### State map structure
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :passes 0 :good-passes 0 ...}]} :goals 0}
 :away {:team ... :players {... :goalkeeper [{:id 12 :name "Victor Valdes" :saves 0 ...}]} :goals 0}
 :minute x
 :time y
 :possession :home
 :zone :attack
 :phase :attack
 :ball-holder {:id 11 :name "Gareth Bale" :shots 0 :shots-on-goal 0 :goals 0 ...}
 :log {:home [...] :away [...]}}
```

### Function call

```clojure
(handle-good-pass el-classico :attack)
```

### Return value
Match map that contains all updated data of match state and player's attributes after event, wrapped in bigger map that also have information about duration of happened event - pass. Note that :ball-holder map isn't updated - those statistic attributes are not relevant and also not needed. 
```markdown
{:new-state {:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :passes 1 :good-passes 1 ...}]} :goals 0}
 :away {:team ... :players {... :goalkeeper [{:id 12 :name "Victor Valdes" :saves 0 ...}]} :goals 0}
 :minute x
 :time y
 :possession :home
 :zone :attack
 :phase :attack
 :ball-holder {:id 10 :name "Karim Benzema" ...}
 :log {:home [... :pass] :away [...]}}
 :event-duration 0.700415379132937}
``` 

### 11. handle-bad-pass

If it's decided that pass should be bad, that is checked again in this function. If player from opposite team from team in possession is picked for new ball holder it means that pass was bad for sure, and this function calls events function 8. finish-pass in combination with helper function 4. wrap-return in order to end pass event and return proper value. If no player from opposite team from team in possession is picked for new ball holder, pass was actually good, and function calls previously mentioned functions.

### Parameters
```markdown
 Name         Type         Description                        

 state        map          Match map that contains all data of current match state
 zone-end     keyword      Keyword that represents zone where pass should end, and next ball holder should be located in
```

#### State map structure
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :passes 0 :good-passes 0 ...}]} :goals 0}
 :away {:team ... :players {... :goalkeeper [{:id 12 :name "Victor Valdes" :saves 0 ...}]} :goals 0}
 :minute x
 :time y
 :possession :home
 :zone :attack
 :phase :attack
 :ball-holder {:id 11 :name "Gareth Bale" :shots 0 :shots-on-goal 0 :goals 0 ...}
 :log {:home [...] :away [...]}}
```

### Function call

```clojure
(handle-bad-pass el-classico :attack)
```

### Return value
Match map that contains all updated data of match state and player's attributes after event, wrapped in bigger map that also have information about duration of happened event - pass. Note that :ball-holder map isn't updated - those statistic attributes are not relevant and also not needed. 
```markdown
{:new-state {:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :passes 1 :good-passes 0 ...}]} :goals 0}
 :away {:team ... :players {... :goalkeeper [{:id 12 :name "Victor Valdes" :saves 0 ...}]} :goals 0}
 :minute x
 :time y
 :possession :away
 :zone :defense
 :phase :defense
 :ball-holder {:id 13 :name "Dani Alves" ...}
 :log {:home [... :pass-ball-lost] :away [... :pass-ball-won]}}
 :event-duration 0.756713529132937}
``` 

### 12. offside

When it's decided that offside occurred, pass was bad and possession is changed to opposite team from team in possession, zone where offside happened is opponent's defense, phase is set to offside, and new ball holder is picked from opposite team's defense. In log of team which lost posession is written :offside. :offsides attribute is updated to player who was in offside.

### Parameters
```markdown
 Name         Type         Description                        

 state        map          Match map that contains all data of current match state
```

#### State map structure
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :passes 0 :good-passes 0 ...} {:id 10 :name "Karim Benzema" :offsides 0 ...}]} :goals 0}
 :away {:team ... :players {... :goalkeeper [{:id 12 :name "Victor Valdes" :saves 0 ...}]} :goals 0}
 :minute x
 :time y
 :possession :home
 :zone :attack
 :phase :attack
 :ball-holder {:id 11 :name "Gareth Bale" :shots 0 :shots-on-goal 0 :goals 0 ...}
 :log {:home [...] :away [...]}}
```

### Function call

```clojure
(offside el-classico)
```

### Return value
Match map that contains all updated data of match state and player's attributes after event. Note that :ball-holder map isn't updated - those statistic attributes are not relevant and also not needed. 
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :passes 1 :good-passes 0 ...} {:id 10 :name "Karim Benzema" :offsides 1 ...}]} :goals 0}
 :away {:team ... :players {... :goalkeeper [{:id 12 :name "Victor Valdes" :saves 0 ...}]} :goals 0}
 :minute x
 :time y
 :possession :away
 :zone :defense
 :phase :offside
 :ball-holder {:id 13 :name "Dani Alves" ...}
 :log {:home [... :offside] :away [...]}}
``` 

### 13. out

When it's decided that out occurred, this function is called. It means that pass was bad and possession is changed to opposite team from team in possession. :zone is set to opposite zone from provided zone-end (zone where out happened, in perspective of team in possession) and :phase is set to :out. New ball holder should be picked from opposite zone, :passess of previous ball holder is updated. :out-ball-lost and :out-ball-won logs are written to corresponding teams.

### Parameters
```markdown
 Name         Type         Description                        

 state        map          Match map that contains all data of current match state
 zone-end     keyword      Keyword that represents zone where out happened, in perspective of team who played pass
```

#### State map structure
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :passes 0 :good-passes 0 ...} {:id 10 :name "Karim Benzema" :offsides 0 ...}]} :goals 0}
 :away {:team ... :players {... :goalkeeper [{:id 12 :name "Victor Valdes" :saves 0 ...}]} :goals 0}
 :minute x
 :time y
 :possession :home
 :zone :attack
 :phase :attack
 :ball-holder {:id 11 :name "Gareth Bale" :shots 0 :shots-on-goal 0 :goals 0 ...}
 :log {:home [...] :away [...]}}
```

### Function call

```clojure
(out el-classico :attack)
```

### Return value
Match map that contains all updated data of match state and player's attributes after event. Note that :ball-holder map isn't updated - those statistic attributes are not relevant and also not needed. 
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :passes 1 :good-passes 0 ...}]} :goals 0}
 :away {:team ... :players {... :goalkeeper [{:id 12 :name "Victor Valdes" :saves 0 ...}]} :goals 0}
 :minute x
 :time y
 :possession :away
 :zone :defense
 :phase :out
 :ball-holder {:id 13 :name "Dani Alves" ...}
 :log {:home [... :out-ball-lost] :away [... :out-ball-won]}}
``` 

### 14. pass

This function manages helper functions to decide if offside or out happened, or should pass be good or not. Based on those results, this function just calls other events functions.

### Parameters
```markdown
 Name         Type         Description                        

 state        map          Match map that contains all data of current match state
```

#### State map structure
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :passes 0 :good-passes 0 ...} {:id 10 :name "Karim Benzema" :offsides 0 ...}]} :goals 0}
 :away {:team ... :players {... :goalkeeper [{:id 12 :name "Victor Valdes" :saves 0 ...}]} :goals 0}
 :minute x
 :time y
 :possession :home
 :zone :attack
 :phase :attack
 :ball-holder {:id 11 :name "Gareth Bale" :shots 0 :shots-on-goal 0 :goals 0 ...}
 :log {:home [...] :away [...]}}
```

### Function call

```clojure
(pass el-classico)
```

### Return value
Match map that contains all updated data of match state and player's attributes after event, wrapped in bigger map that also have information about duration of happened event - pass. Note that :ball-holder map isn't updated - those statistic attributes are not relevant and also not needed. 
```markdown
{:new-state {:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :passes 1 :good-passes 0 ...}]} :goals 0}
 :away {:team ... :players {... :goalkeeper [{:id 12 :name "Victor Valdes" :saves 0 ...}]} :goals 0}
 :minute x
 :time y
 :possession :away
 :zone :defense
 :phase :defense
 :ball-holder {:id 13 :name "Dani Alves" ...}
 :log {:home [... :pass-ball-lost] :away [... :pass-ball-won]}}
 :event-duration 0.832713529132937}
``` 

### 15. pass-no-offside

This function is called when pass can't end as offside - for example after throw-in (resuming out). Like events function 14. pass, it also manages helper functions and based on that calls events functions.

### Parameters
```markdown
 Name         Type         Description                        

 state        map          Match map that contains all data of current match state
```

#### State map structure
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :passes 0 :good-passes 0 ...} {:id 10 :name "Karim Benzema" :offsides 0 ...}]} :goals 0}
 :away {:team ... :players {... :goalkeeper [{:id 12 :name "Victor Valdes" :saves 0 ...}]} :goals 0}
 :minute x
 :time y
 :possession :home
 :zone :attack
 :phase :attack
 :ball-holder {:id 11 :name "Gareth Bale" :shots 0 :shots-on-goal 0 :goals 0 ...}
 :log {:home [...] :away [...]}}
```

### Function call

```clojure
(pass-no-offside el-classico)
```

### Return value
Match map that contains all updated data of match state and player's attributes after event, wrapped in bigger map that also have information about duration of happened event - pass. Note that :ball-holder map isn't updated - those statistic attributes are not relevant and also not needed. 
```markdown
{:new-state {:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :passes 1 :good-passes 0 ...}]} :goals 0}
 :away {:team ... :players {... :goalkeeper [{:id 12 :name "Victor Valdes" :saves 0 ...}]} :goals 0}
 :minute x
 :time y
 :possession :away
 :zone :defense
 :phase :defense
 :ball-holder {:id 13 :name "Dani Alves" ...}
 :log {:home [... :pass-ball-lost] :away [... :pass-ball-won]}}
 :event-duration 0.756713529132937}
``` 

### 16. set-new-goalkeeper

This function is called when goalkeeper is kicked. After helper function chooses player with maximum :goal-keeping attribute, that player is set to be new
       goalkeeper. That player is also removed from it's previous zone. 

### Parameters
```markdown
 Name         Type         Description                        

 state        map          Match map that contains all data of current match state
 team         keyword      Keyword that represents team where new goalkeeper should be set
```

#### State map structure
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :passes 0 :good-passes 0 ...} {:id 10 :name "Karim Benzema" :offsides 0 ...}]} :goals 0}
 :away {:team ... :players {... :goalkeeper [{:id 12 :name "Victor Valdes" :saves 0 ...}]} :goals 0}
 :minute x
 :time y
 :possession :home
 :zone :attack
 :phase :attack
 :ball-holder {:id 11 :name "Gareth Bale" :shots 0 :shots-on-goal 0 :goals 0 ...}
 :log {:home [...] :away [...]}}
```

### Function call

```clojure
(set-new-goalkeeper el-classico :away)
```

### Return value
Match map that contains all updated data of match state and player's attributes after event. Note that :ball-holder map isn't updated - those statistic attributes are not relevant and also not needed. 
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :passes 0 :good-passes 0 ...} {:id 10 :name "Karim Benzema" :offsides 0 ...}]} :goals 0}
 :away {:team ... :players {... :goalkeeper [{:id 13 :name "Dani Alves" :saves 0 ...}]} :goals 0}
 :minute x
 :time y
 :possession :home
 :zone :attack
 :phase :attack
 :ball-holder {:id 11 :name "Gareth Bale" :shots 0 :shots-on-goal 0 :goals 0 ...}
 :log {:home [...] :away [...]}}
``` 

### 17. kick-player 

When it's decided that player got red card and should be kicked, this function is called. It searches provided team for provided player's id and, when finds it, moves it to the [provided-team :team :kicked-players] collection. Also, player is no longer contained in previous zone. If kicked player is goalkeeper, it's automatically called events function 16. set-new-goalkeeper - there must be one goalkeeper per team.

### Parameters
```markdown
 Name         Type         Description                        

 state        map          Match map that contains all data of current match state
 team         keyword      Keyword that represents team kicked player is into
 id           int          Integer number that represents id of player that should be kicked
```

#### State map structure
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :passes 0 :good-passes 0 ...} {:id 10 :name "Karim Benzema" :offsides 0 ...}]} :goals 0}
 :away {:team ... :players {... :goalkeeper [{:id 12 :name "Victor Valdes" :saves 0 ...}]} :goals 0}
 :minute x
 :time y
 :possession :home
 :zone :attack
 :phase :attack
 :ball-holder {:id 11 :name "Gareth Bale" :shots 0 :shots-on-goal 0 :goals 0 ...}
 :log {:home [...] :away [...]}}
```

### Function call

```clojure
(kick-player el-classico :home 10)
```

### Return value
Match map that contains all updated data of match state and player's attributes after event. Note that :ball-holder map isn't updated - those statistic attributes are not relevant and also not needed. 
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :passes 1 :good-passes 0 ...}]} :kicked-players ({:id 10 :name "Karim Benzema" :offsides 0 ...}) :goals 0}
 :away {:team ... :players {... :goalkeeper [{:id 12 :name "Victor Valdes" :saves 0 ...}]} :goals 0}
 :minute x
 :time y
 :possession :away
 :zone :defense
 :phase :out
 :ball-holder {:id 11 :name "Gareth Bale" :shots 0 :shots-on-goal 0 :goals 0 ...}
 :log {:home [...] :away [...]}}
``` 
#### Edge case 
If kicked player is goalkeeper, it's automatically picked player with maximum :goal-keeping attribute to be new goalkeeper.
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :passes 1 :good-passes 0 {:id 10 :name "Karim Benzema" :offsides 0 ...}...}]} :goals 0}
 :away {:team ... :players {... :goalkeeper [{:id 13 :name "Dani Alves" :saves 0 ...}]} :kicked-players ({{:id 12 :name "Victor Valdes" :saves 0 ...}}) :goals 0}
 :minute x
 :time y
 :possession :away
 :zone :defense
 :phase :out
 :ball-holder {:id 11 :name "Gareth Bale" :shots 0 :shots-on-goal 0 :goals 0 ...}
 :log {:home [...] :away [...]}}
``` 

### 18. get-card 

When it's decided that player got card, this function updates player's :red-card or :yellow-cards attributes, and team's logs, based on type of card player got. If player should be kicked, this function calls events function 17. kick-player. If player had one yellow card and got red card, both :yellow-cards and :red-card attributes are incremented.

### Parameters
```markdown
 Name         Type         Description                        

 state        map          Match map that contains all data of current match state
 team         keyword      Keyword that represents team player is into
 player       map          Player map that contains all data of particular player
 card		  keyword      Keyword that represents which card player got, from set {:yellow :red}
```

#### State map structure
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :passes 0 :good-passes 0 ...}]} :goals 0}
 :away {:team ... :players {... :goalkeeper [{:id 12 :name "Victor Valdes" :saves 0 ...}] :attack [... {:id 21 :name "Pedro" :yellow-cards 0 :red-card 0 ...}]} :goals 0}
 :minute x
 :time y
 :possession :home
 :zone :attack
 :phase :attack
 :ball-holder {:id 11 :name "Gareth Bale" :shots 0 :shots-on-goal 0 :goals 0 ...}
 :log {:home [...] :away [...]}}
```
### Player map structure
```markdown
{:id 21 :name "Pedro" :skill 85 :goal-keeping 10 :defense 55 :passing 80 :attack 84
 :handling 10 :reflexes 10 :positioning 82 :technique 86 :shot-power 85 :finishing 70 :strength 88
 :speed 70 :saves 0 :passes 0 :good-passes 0 :shots 0 :shots-on-goal 0 :goals 0
 :duels 0 :duels-won 0 :crosses 0 :offsides 0 :fouls 0 :yellow-cards 0 :red-card 0}
```

### Function call

```clojure
(get-card el-classico :away player-map-expl-pedro :yellow)
```

### Return value
Match map that contains all updated data of match state and player's attributes after event. Note that :ball-holder map isn't updated - those statistic attributes are not relevant and also not needed. 
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :passes 0 :good-passes 0 ...}]} :goals 0}
 :away {:team ... :players {... :goalkeeper [{:id 12 :name "Victor Valdes" :saves 0 ...}] :attack [... {:id 21 :name "Pedro" :yellow-cards 1 :red-card 0 ...}]} :goals 0}
 :minute x
 :time y
 :possession :home
 :zone :attack
 :phase :attack
 :ball-holder {:id 11 :name "Gareth Bale" :shots 0 :shots-on-goal 0 :goals 0 ...}
 :log {:home [...] :away [... :yellow-card]}}
``` 

### 19. update-duel 

This function is used to update player's relevant attributes for duel event. Based on which player from duel event won or lost, their appropriate attributes are updated.

### Parameters
```markdown
 Name            Type         Description                        

 state           map       Match map that contains all data of current match state
 is-duel-won     bool      Bool value that represents if ball-holder won duel
 opp-player      map       Player map that contains all data of particular player
```

#### State map structure
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :duels 0 :duels-won 0 ...}]} :goals 0}
 :away {:team ... :players {... :goalkeeper [{:id 12 :name "Victor Valdes" :saves 0 ...}] :defense [... {:id 13 :name "Dani Alves" :duels 0 :duels-won 0 ...}]} :goals 0}
 :minute x
 :time y
 :possession :home
 :zone :attack
 :phase :attack
 :ball-holder {:id 11 :name "Gareth Bale" :duels 0 :duels-won 0 ...}
 :log {:home [...] :away [...]}}
```
### Player map structure
```markdown
{:id 13 :name "Dani Alves" :skill 85 :goal-keeping 10 :defense 75 :passing 80 :attack 82
:handling 10 :reflexes 12 :positioning 78 :technique 84 :shot-power 72 :finishing 70 :strength 88
:speed 90 :saves 0 :passes 0 :good-passes 0 :shots 0 :shots-on-goal 0 :goals 0
:duels 0 :duels-won 0 :crosses 0 :offsides 0 :fouls 0 :yellow-cards 0 :red-card 0}
```

### Function call

```clojure
(update-duel el-classico true player-map-exmpl-DAlves)
```

### Return value
Match map that contains all updated data of match state and player's attributes after event. Note that :ball-holder map isn't updated - those statistic attributes are not relevant and also not needed. 
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :duels 1 :duels-won 1 ...}]} :goals 0}
 :away {:team ... :players {... :goalkeeper [{:id 12 :name "Victor Valdes" :saves 0 ...}] :defense [... {:id 13 :name "Dani Alves" :duels 1 :duels-won 0 ...}]} :goals 0}
 :minute x
 :time y
 :possession :home
 :zone :attack
 :phase :attack
 :ball-holder {:id 11 :name "Gareth Bale" :duels 0 :duels-won 0 ...}
 :log {:home [...] :away [...]}}
``` 

### 20. finish-duel

This function should update state map's attributes - :zone, :phase, :ball-holder and :log. It also calls event function 19. update-duel to update relevant player's attributes for duel event. 

### Parameters
```markdown
 Name               Type      Description                        

 state              map       Match map that contains all data of current match state
 is-duel-won        bool      Bool value that represents if ball-holder won duel
 opp-player         map       Player map that contains all data of particular player
 cross-next-zone?   bool      Bool value that represents if ball-holder crossed to the next zone in row
```

#### State map structure
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :duels 0 :duels-won 0 ...}]} :goals 0}
 :away {:team ... :players {... :goalkeeper [{:id 12 :name "Victor Valdes" :saves 0 ...}] :defense [... {:id 13 :name "Dani Alves" :duels 0 :duels-won 0 ...}]} :goals 0}
 :minute x
 :time y
 :possession :home
 :zone :attack
 :phase :attack
 :ball-holder {:id 11 :name "Gareth Bale" :shots 0 :shots-on-goal 0 :goals 0 ...}
 :log {:home [...] :away [...]}}
```
### Player map structure
```markdown
{:id 13 :name "Dani Alves" :skill 85 :goal-keeping 10 :defense 75 :passing 80 :attack 82
:handling 10 :reflexes 12 :positioning 78 :technique 84 :shot-power 72 :finishing 70 :strength 88
:speed 90 :saves 0 :passes 0 :good-passes 0 :shots 0 :shots-on-goal 0 :goals 0
:duels 0 :duels-won 0 :crosses 0 :offsides 0 :fouls 0 :yellow-cards 0 :red-card 0}
```

### Function call

```clojure
(finish-duel el-classico true player-map-exmpl-DAlves false)
```

### Return value
Match map that contains all updated data of match state and player's attributes after event. Note that :ball-holder map isn't updated - those statistic attributes are not relevant and also not needed. 
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :duels 1 :duels-won 1 ...}]} :goals 0}
 :away {:team ... :players {... :goalkeeper [{:id 12 :name "Victor Valdes" :saves 0 ...}] :defense [... {:id 13 :name "Dani Alves" :duels 1 :duels-won 0 ...}]} :goals 0}
 :minute x
 :time y
 :possession :home
 :zone :attack
 :phase :attack
 :ball-holder {:id 11 :name "Gareth Bale" :duels 0 :duels-won 0 ...}
 :log {:home [... :duel-won] :away [... :duel-lost]}}
``` 

### 21. duel-won
After it's decided that ball-holder won duel, this fuction is used. It just calls event's function 20. finish-duel with true value provided for is-duel-won attribute. If it's decided that cross happened, true value is provided for cross-next-zone? attribute as well, or false if cross didn't happen.

### Parameters
```markdown
 Name               Type      Description                        

 state              map       Match map that contains all data of current match state
 opp-player         map       Player map that contains all data of particular player
 cross-next-zone?   bool      Bool value that represents if ball-holder crossed to the next zone
```

#### State map structure
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :duels 0 :duels-won 0 ...}]} :goals 0}
 :away {:team ... :players {... :goalkeeper [{:id 12 :name "Victor Valdes" :saves 0 ...}] :defense [... {:id 13 :name "Dani Alves" :duels 0 :duels-won 0 ...}]} :goals 0}
 :minute x
 :time y
 :possession :home
 :zone :attack
 :phase :attack
 :ball-holder {:id 11 :name "Gareth Bale" :shots 0 :shots-on-goal 0 :goals 0 ...}
 :log {:home [...] :away [...]}}
```
### Player map structure
```markdown
{:id 13 :name "Dani Alves" :skill 85 :goal-keeping 10 :defense 75 :passing 80 :attack 82
:handling 10 :reflexes 12 :positioning 78 :technique 84 :shot-power 72 :finishing 70 :strength 88
:speed 90 :saves 0 :passes 0 :good-passes 0 :shots 0 :shots-on-goal 0 :goals 0
:duels 0 :duels-won 0 :crosses 0 :offsides 0 :fouls 0 :yellow-cards 0 :red-card 0}
```

### Function call

```clojure
(duel-won el-classico player-map-exmpl-DAlves false)
```

### Return value
Match map that contains all updated data of match state and player's attributes after event. Note that :ball-holder map isn't updated - those statistic attributes are not relevant and also not needed. 
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :duels 1 :duels-won 1 ...}]} :goals 0}
 :away {:team ... :players {... :goalkeeper [{:id 12 :name "Victor Valdes" :saves 0 ...}] :defense [... {:id 13 :name "Dani Alves" :duels 1 :duels-won 0 ...}]} :goals 0}
 :minute x
 :time y
 :possession :home
 :zone :attack
 :phase :attack
 :ball-holder {:id 11 :name "Gareth Bale" :duels 0 :duels-won 0 ...}
 :log {:home [... :duel-won] :away [... :duel-lost]}}
``` 

### 22. duel-lost
After it's decided that ball-holder lost duel, this fuction is used. It just calls event's function 20. finish-duel with false value provided for is-duel-won attribute. For cross-next-zone? attribute, false value is provided.

### Parameters
```markdown
 Name               Type      Description                        

 state              map       Match map that contains all data of current match state
 opp-player         map       Player map that contains all data of particular player
```

#### State map structure
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :duels 0 :duels-won 0 ...0}]} :goals 0}
 :away {:team ... :players {... :goalkeeper [{:id 12 :name "Victor Valdes" :saves 0 ...}] :defense [... {:id 13 :name "Dani Alves" :duels 0 :duels-won 0 ...}]} :goals 0}
 :minute x
 :time y
 :possession :home
 :zone :attack
 :phase :attack
 :ball-holder {:id 11 :name "Gareth Bale" :shots 0 :shots-on-goal 0 :goals 0 ...}
 :log {:home [...] :away [...]}}
```
### Player map structure
```markdown
{:id 13 :name "Dani Alves" :skill 85 :goal-keeping 10 :defense 75 :passing 80 :attack 82
:handling 10 :reflexes 12 :positioning 78 :technique 84 :shot-power 72 :finishing 70 :strength 88
:speed 90 :saves 0 :passes 0 :good-passes 0 :shots 0 :shots-on-goal 0 :goals 0
:duels 0 :duels-won 0 :crosses 0 :offsides 0 :fouls 0 :yellow-cards 0 :red-card 0}
```

### Function call

```clojure
(duel-lost el-classico player-map-exmpl-DAlves)
```

### Return value
Match map that contains all updated data of match state and player's attributes after event. Note that :ball-holder map isn't updated - those statistic attributes are not relevant and also not needed. 
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :duels 1 :duels-won 0 ...}]} :goals 0}
 :away {:team ... :players {... :goalkeeper [{:id 12 :name "Victor Valdes" :saves 0 ...}] :defense [... {:id 13 :name "Dani Alves" :duels 1 :duels-won 1 ...}]} :goals 0}
 :minute x
 :time y
 :possession :away
 :zone :defense
 :phase :defense
 :ball-holder {:id 13 :name "Dani Alves" :duels 0 :duels-won 0 ...}
 :log {:home [... :duel-won] :away [... :duel-lost]}}
``` 

### 23. resume-penalty
After it's decided that penalty occurred, this function is called to resume game i. e. take a penalty. It uses helper functions to decide which event will happen (shot or pass) and which player will take choosen event. First, this function changes all current state's attributes to be consistent and ready for event to be taken, and then calls that event function for example 6. shot to happen.

### Parameters
```markdown
 Name               Type      Description                        

 state              map       Match map that contains all data of current match state
```

#### State map structure
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :shots 0 :shots-on-goal 0 :goals 0 ...}]} :goals 0}
 :away {:team ... :players {... :goalkeeper [{:id 12 :name "Victor Valdes" :saves 0 ...}] :attack [... {:id 22 :name "Pedro" :duels 0 :duels-won 0 ...}]} :goals 0}
 :minute x
 :time y
 :possession :home
 :zone :penalty-box
 :phase :penalty
 :ball-holder {:id 11 :name "Gareth Bale" :shots 0 :shots-on-goal 0 :goals 0 ...}
 :log {:home [...] :away [...]}}
```

### Function call

```clojure
(resume-penalty el-classico)
```

### Return value
Match map that contains all updated data of match state and player's attributes after event. Note that :ball-holder map isn't updated - those statistic attributes are not relevant and also not needed. 
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :shots 1 :shots-on-goal 1 :goals 1 ...}]} :goals 1}
 :away {:team ... :players {... :goalkeeper [{:id 12 :name "Victor Valdes" :saves 0 ...}] :attack [... {:id 22 :name "Pedro" :duels 0 :duels-won 0 ...}]} :goals 0}
 :minute x
 :time y
 :possession :away
 :zone :midfield
 :phase :midfield
 :ball-holder {:id 22 :name "Pedro" :duels 0 :duels-won 0 ...}
 :log {:home [... :goal] :away [... :conceded-goal]}}
``` 

### 24. resume-corner
After it's decided that corner occurred, this function is called to resume game i. e. take a corner. It uses helper functions to decide which event will happen (shot or pass) and which player will take choosen event. First, this function changes all current state's attributes to be consistent and ready for event to be taken, and then calls that event function for example 14. pass to happen.

### Parameters
```markdown
 Name               Type      Description                        

 state              map       Match map that contains all data of current match state
```

#### State map structure
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :passes 0 :good-passes 0 ...} {:id 10 :name "Karim Benzema" :passes 0 :good-passes 0 :shots 0 ...}]} :goals 0}
 :away {:team ... :players {... :goalkeeper [{:id 12 :name "Victor Valdes" :saves 0 ...}] :attack [... {:id 22 :name "Pedro" :duels 0 :duels-won 0 ...}]} :goals 0}
 :minute x
 :time y
 :possession :home
 :zone :attack
 :phase :corner
 :ball-holder {:id 11 :name "Gareth Bale" :shots 0 :shots-on-goal 0 :goals 0 ...}
 :log {:home [...] :away [...]}}
```

### Function call

```clojure
(resume-corner el-classico)
```

### Return value
Match map that contains all updated data of match state and player's attributes after event. Note that :ball-holder map isn't updated - those statistic attributes are not relevant and also not needed. 
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :passes 1 :good-passes 1 :shots 0 ...} {:id 10 :name "Karim Benzema" :passes 0 :good-passes 0 :shots 0 ...}]} :goals 0}
 :away {:team ... :players {... :goalkeeper [{:id 12 :name "Victor Valdes" :saves 0 ...}] :defense [... {:id 13 :name "Dani Alves" :duels 0 :duels-won 0 ...}]} :goals 0}
 :minute x
 :time y
 :possession :home
 :zone :attack
 :phase :attack
 :ball-holder {:id 10 :name "Karim Benzema" :duels 0 :duels-won 0 ...}
 :log {:home [... :pass] :away [...]}}
``` 

### 25. resume-foul
After it's decided that foul occurred, this function is called to resume game i. e. take a foul. It uses helper functions to decide which event will happen (shot or pass) and which player will take choosen event. First, this function changes all current state's attributes to be consistent and ready for event to be taken, and then calls that event function for example 6. shot to happen.

### Parameters
```markdown
 Name               Type      Description                        

 state              map       Match map that contains all data of current match state
```

#### State map structure
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :shots 0 :shots-on-goal 0 :goals 0 ...}]} :goals 0}
 :away {:team ... :players {... :goalkeeper [{:id 12 :name "Victor Valdes" :saves 0 ...}] :attack [... {:id 22 :name "Pedro" :duels 0 :duels-won 0 ...}]} :goals 0}
 :minute x
 :time y
 :possession :home
 :zone :attack
 :phase :foul
 :ball-holder {:id 11 :name "Gareth Bale" :shots 0 :shots-on-goal 0 :goals 0 ...}
 :log {:home [...] :away [...]}}
```

### Function call

```clojure
(resume-foul el-classico)
```

### Return value
Match map that contains all updated data of match state and player's attributes after event. Note that :ball-holder map isn't updated - those statistic attributes are not relevant and also not needed. 
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :shots 1 :shots-on-goal 1 :goals 1 ...}]} :goals 1}
 :away {:team ... :players {... :goalkeeper [{:id 12 :name "Victor Valdes" :saves 0 ...}] :attack [... {:id 22 :name "Pedro" :duels 0 :duels-won 0 ...}]} :goals 0}
 :minute x
 :time y
 :possession :away
 :zone :midfield
 :phase :midfield
 :ball-holder {:id 22 :name "Pedro" :duels 0 :duels-won 0 ...}
 :log {:home [... :goal] :away [... :conceded-goal]}}
``` 

### 28. resume-game
After it's decided that goal occurred, this function is called to resume game i. e. kick off. It calls events function 9. resume-good-pass to ensure that simulation will be resumed in a proper way.

### Parameters
```markdown
 Name               Type      Description                        

 state              map       Match map that contains all data of current match state
```

#### State map structure
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :shots 1 :shots-on-goal 1 :goals 1 ...}]} :goals 1}
 :away {:team ... :players {... :defense [... {:id 13 :name "Dani Alves" :passes 0 ...}] :attack [... {:id 22 :name "Pedro" :passes 0 :good-passes 0 ...}]} :goals 0}
 :minute x
 :time y
 :possession :away
 :zone :midfield
 :phase :midfield
 :ball-holder {:id 22 :name "Pedro" :shots 0 :shots-on-goal 0 :goals 0 ...}
 :log {:home [... :goal] :away [... :conceded-goal]}}
```

### Function call

```clojure
(resume-game el-classico)
```

### Return value
Match map that contains all updated data of match state and player's attributes after event. Note that :ball-holder map isn't updated - those statistic attributes are not relevant and also not needed. 
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :shots 1 :shots-on-goal 1 :goals 1 ...}]} :goals 1}
 :away {:team ... :players {... :defense [... {:id 13 :name "Dani Alves" :passes 0 ...}] :attack [... {:id 22 :name "Pedro" :passes 1 :good-passes 1 ...}]} :goals 0}
 :minute x
 :time y
 :possession :away
 :zone :defense
 :phase :defense
 :ball-holder {:id 13 :name "Dani Alves" :passes 0 ...}
 :log {:home [... :goal] :away [... :conceded-goal :pass]}}
``` 

### 29. resume-goal-out
After it's decided that shot is missed and goal out occurred, this function is called to resume goal out i. e. goalkeeper to play pass. It calls events function 14. pass to ensure that simulation will be resumed in a proper way.

### Parameters
```markdown
 Name               Type      Description                        

 state              map       Match map that contains all data of current match state
```

#### State map structure
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :shots 1 :shots-on-goal 0 :goals 0 ...}]} :goals 0}
 :away {:team ... :players {... :goalkeeper [{:id 12 :name "Victor Valdes" :saves 0 :passes 0 :good-passes 0 ...}] :attack [... {:id 22 :name "Pedro" :duels 0 :duels-won 0 ...}]} :goals 0}
 :minute x
 :time y
 :possession :away
 :zone :goalkeeper
 :phase :goal-out
 :ball-holder {:id 12 :name "Victor Valdes" :saves 0 :passes 0 :good-passes 0...}
 :log {:home [... :miss] :away [... :shot-ball-won]}}
```

### Function call

```clojure
(resume-goal-out el-classico)
```

### Return value
Match map that contains all updated data of match state and player's attributes after event. Note that :ball-holder map isn't updated - those statistic attributes are not relevant and also not needed. 
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :shots 1 :shots-on-goal 0 :goals 0 ...}]} :goals 0}
 :away {:team ... :players {... :goalkeeper [{:id 12 :name "Victor Valdes" :saves 0 :passes 1 :good-passes 1 ...}] :attack [... {:id 22 :name "Pedro" :duels 0 :duels-won 0 ...}]} :goals 0}
 :minute x
 :time y
 :possession :away
 :zone :attack
 :phase :attack
 :ball-holder {:id 22 :name "Pedro" :duels 0 :duels-won 0 ...}
 :log {:home [... :miss] :away [... :shot-ball-won :pass]}}
``` 

### 30. resume-offside
After it's decided that offside occurred, this function is called to resume offside i. e. some player to play pass from :defense zone. It calls events function 14. pass to ensure that simulation will be resumed in a proper way.

### Parameters
```markdown
 Name               Type      Description                        

 state              map       Match map that contains all data of current match state
```

#### State map structure
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :passes 1 :good-passes 0 ...} {:id 10 :name "Karim Benzema" :offsides 1 ...}]} :goals 0}
 :away {:team ... :players {... :attack [{:id 22 :name "Pedro" :passes 0...}] :defense [... {:id 13 :name "Dani Alves" :passes 0 :good-passes 0 ...}]} :goals 0}
 :minute x
 :time y
 :possession :away
 :zone :defense
 :phase :offside
 :ball-holder {:id 13 :name "Dani Alves" :shots 0 :shots-on-goal 0 :goals 0 ...}
 :log {:home [... :offside] :away [...]}}
```

### Function call

```clojure
(resume-offside el-classico)
```

### Return value
Match map that contains all updated data of match state and player's attributes after event. Note that :ball-holder map isn't updated - those statistic attributes are not relevant and also not needed. 
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :passes 1 :good-passes 0 ...} {:id 10 :name "Karim Benzema" :offsides 1 ...}]} :goals 1}
 :away {:team ... :players {... :attack [{:id 22 :name "Pedro" :passes 0...}] :defense [... {:id 13 :name "Dani Alves" :passes 1 :good-passes 1 ...}]} :goals 0}
 :minute x
 :time y
 :possession :away
 :zone :attack
 :phase :attack
 :ball-holder {:id 22 :name "Pedro" :duels 0 :duels-won 0 ...}
 :log {:home [... :offside] :away [... :pass]}}
``` 

### 31. resume-out
After it's decided that out occurred, this function is called to resume out i. e. some player to throw ball in. It calls events function 15. pass-no-offside to ensure that simulation will be resumed in a proper way.

### Parameters
```markdown
 Name               Type      Description                        

 state              map       Match map that contains all data of current match state
```

#### State map structure
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :passes 1 :good-passes 0 ...}]} :goals 0}
 :away {:team ... :players {... :midfield [{:id 18 :name "Xavi" :passes 0...}] :defense [... {:id 13 :name "Dani Alves" :passes 0 :good-passes 0 ...}]} :goals 0}
 :minute x
 :time y
 :possession :away
 :zone :defense
 :phase :out
 :ball-holder {:id 13 :name "Dani Alves" :shots 0 :shots-on-goal 0 :goals 0 ...}
 :log {:home [... :out-ball-lost] :away [... out-ball-won]}}
```

### Function call

```clojure
(resume-out el-classico)
```

### Return value
Match map that contains all updated data of match state and player's attributes after event. Note that :ball-holder map isn't updated - those statistic attributes are not relevant and also not needed. 
```markdown
{:home {:team ... :players {... :attack [... {:id 11 :name "Gareth Bale" :passes 1 :good-passes 0 ...} {:id 10 :name "Karim Benzema" :offsides 1 ...}]} :goals 1}
 :away {:team ... :players {... :midfield [{:id 18 :name "Xavi" :passes 0...}] :defense [... {:id 13 :name "Dani Alves" :passes 1 :good-passes 1 ...}]} :goals 0}
 :minute x
 :time y
 :possession :away
 :zone :midfield
 :phase :midfield
 :ball-holder {:id 18 :name "Xavi" :passes 0...}
 :log {:home [... :out-ball-lost] :away [... out-ball-won :pass]}}
``` 

### 32. get-duel-duration
This function is used to calulate duration of duel event, based on differences between :speed and :strength attributes of players in duel. Duration is calculated by following function: duration = 3 * 0.96656 ^ ((strenght-1 - strength-2)^2 + (speed-1 - speed-2)^2)^0.5.

### Parameters
```markdown
 Name               Type      Description                        

 ball-holder        map       Map that represents player in ball possession with all attributes
 opp-player         map       Map that represents opponent's player with all attributes
```

#### ball-holder and opp-player map structure
```markdown
{:id 13 :name "Dani Alves" :skill 85 :goal-keeping 10 :defense 75 :passing 80 :attack 82
:handling 10 :reflexes 12 :positioning 78 :technique 84 :shot-power 72 :finishing 70 :strength 88
:speed 90 :saves 0 :passes 0 :good-passes 0 :shots 0 :shots-on-goal 0 :goals 0
:duels 0 :duels-won 0 :crosses 0 :offsides 0 :fouls 0 :yellow-cards 0 :red-card 0}
```

### Function call

```clojure
(get-duel-duration pl-map-exmpl-Bale pl-map-exmpl-DAlves)
```

### Return value
Decimal value representing duration of duel event, in seconds.
```markdown
3.7
``` 

### 33. get-cross-duration
This function is used to calulate duration of player's cross to the next zone, based on player's :speed attribute and random number. Duration is calculated by following function: duration = random-number + (3 * (1.0 - :speed/200))

### Parameters
```markdown
 Name               Type      Description                        

 ball-holder        map       Map that represents player in ball possession with all attributes
```

#### ball-holder and opp-player map structure
```markdown
{:id 11 :name "Gareth Bale" :skill 91 :goal-keeping 10 :defense 60 :passing 82 :attack 90
 :handling 10 :reflexes 10 :positioning 84 :technique 88 :shot-power 90 :finishing 80 :strength 94
 :speed 82 :saves 0 :passes 0 :good-passes 0 :shots 0 :shots-on-goal 0 :goals 0
 :duels 0 :duels-won 0 :crosses 0 :offsides 0 :fouls 0 :yellow-cards 0 :red-card 0}
```

### Function call

```clojure
(get-cross-duration pl-map-exmpl-Bale)
```

### Return value
Decimal value representing duration of cross, in seconds.
```markdown
2.9
``` 

### 34. get-pass-duration
This function is used to gather duration of played pass based on pass start and pass end zone. Duration is gathered from pass-duration-map from same namespace.

### Parameters
```markdown
 Name           Type         Description                        

 zone-begin     keyword      Keyword that represents zone pass is sent from
 zone-end       keyword      Keyword that represents zone pass ended in
```

#### pass-duration-map map structure
```markdown
{:goalkeeper {:defense 1
              :midfield 3.5
              :attack 5
              :penalty-box 5.5
              :goalkeeper 5.7}
 :defense {:goalkeeper 1.5
           :defense 1
           :midfield 1.5
           :attack 3
           :penalty-box 3.5}
 :midfield {:goalkeeper 3.5
            :defense 1.5
            :midfield 1
            :attack 1.5
            :penalty-box 1.5}
 :attack {:goalkeeper 5
          :defense 3
          :midfield 1
          :attack 0.5
          :penalty-box 0.5}
 :penalty-box {:goalkeeper 5.5
               :defense 3.5
               :midfield 1.5
               :attack 0.5
               :penalty-box 0.5}}
```

### Function call

```clojure
(get-pass-duration :attack :midfield)
```

### Return value
Decimal value representing duration of pass, in seconds.
```markdown
1
``` 

### 35. get-shot-duration
This function is used to gather duration of taken shot based on zone shot was taken from. Duration is gathered from shot-duration-map from same namespace.

### Parameters
```markdown
 Name           Type         Description                        

 zone-begin     keyword      Keyword that represents zone shot was taken from
```

#### shot-duration-map map structure
```markdown
{:defense 3
 :midfield 1.8
 :attack 1
 :penalty-box 0.5}
```

### Function call

```clojure
(get-shot-duration :midfield)
```

### Return value
Decimal value representing duration of taken shot, in seconds.
```markdown
1.8
``` 

### 36. exp-rand
This function is used to calulate time next event should happen after, based on Poisson's probability model and lambda parameter for provided zone. Lambda parameter is gathered from zone-lambda-map from same namespace. Time is calculated by following function: duration = (- log(1 - random-number) / lambda).

### Parameters
```markdown
 Name      Type       Description                        

 zone      keyword    Keyword that represents zone last event happened in
```

#### zone-lambda-map map structure
```markdown
{:goalkeeper 0.1
 :defense 0.2
 :midfield 0.25
 :attack 0.35
 :penalty-box 0.5}
```

### Function call

```clojure
(exp-rand :attack)
```

### Return value
Decimal value representing time next event should happen after, in seconds.
```markdown
5.78
``` 

# 37. choose-event
This function is used to randomly decide what event will occur in provided phase, based on probabilities for events to happen in particular phases. Probabilities are gathered from phase-actions-controller from same namespace.

### Parameters
```markdown
 Name      Type       Description                        

 phase     keyword    Keyword that represents phase simulation is currently in
```

#### phase-actions-controller map structure
```markdown
{:goalkeeper {:pass 0.96 :duel 0.04}
 :defense {:pass 0.7 :duel 0.25 :shot 0.05}
 :midfield {:pass 0.4 :duel 0.4 :shot 0.2}
 :attack {:pass 0.35 :duel 0.35 :shot 0.3}
 :penalty-box {:pass 0.1 :duel 0.5 :shot 0.4}
 :offside {:resume-offside 1.0}
 :resume {:resume-game 1.0}
 :goal-out {:resume-goal-out 1.0}
 :out {:resume-out 1.0}
 :foul {:resume-foul 1.0}
 :corner {:resume-corner 1.0}
 :penalty {:resume-penalty 1.0}}
```

### Function call

```clojure
(choose-event :attack)
```

### Return value
Event to be called next.
```markdown
#object [clojure_application_project.events$shot 0x3712bg3
``` 