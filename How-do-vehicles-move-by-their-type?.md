There are two sets of agentset where one has no destinations (moving randomly) and the other has destinations (moving between home and work). 


### No Destinations

```
to move [dist] ;;

  set current one-of nodes-here
  let dxnode distance to-node
  ifelse dxnode > dist [forward dist] [
    let nextlinks [my-links] of to-node

    ifelse count nextlinks = 1
    [ set-next-car-link current-link to-node ]
    [ set-next-car-link  one-of nextlinks with [self != [current-link] of myself] to-node]
    move dist - dxnode
   ]
end


to set-next-car-link [way n]
  set current-link way
  move-to n
  ifelse n = [end1] of way [set to-node [end2] of way] [set to-node [end1] of way]
  face to-node

end
```
## With Destinations

```
to travel [dist]
  set current one-of nodes-here    ;; if "current" isn't assigned, then the vehicles will fly everywhere..
  let dxnode distance to-node

  ifelse dxnode > dist
    [forward dist]
    [
    move-to to-node
    ifelse (direction = 1  and to-node != goal) or (direction = -1  and to-node != origin)
     [
       set link-counter link-counter + direction
       set current-link item link-counter myroad
       ifelse  ([end1] of current-link = to-node)   [set to-node [end2] of current-link]
                                                    [set to-node [end1] of current-link]
       face to-node
       travel dist - dxnode
     ]
     [ set speed 0
       park
     ]
    ]
end


to park
  let hours item 1 table:get no2-back (ticks + 1)
  let minutes item 4 table:get no2-back (ticks + 1)

  set parked true
  ifelse to-node = goal or current = goal
    [
      set time-at-work time-at-work - 1
      if (time-at-work <= 0) [to-home-setup ]
    ]
    [
      if (hours >= 6 and hours <= 7 and minutes = random 20)
         [to-work-setup set time-at-work 480 + random 61]  ;; cars will go to work after 7am
    ]
end
```

### Things in common

```
to speed-up
  let max-speed .5 + random-float 1
  let min-speed .1
  ask cars [
    set speed min-speed + random-float (max-speed - min-speed)
    let car-ahead one-of (cars-on patch-ahead 1) with [heading = [heading] of myself]
    ifelse car-ahead != nobody and not [parked] of car-ahead
      [ slow-down car-ahead] [set speed speed]
  ]
end


to slow-down [car-ahead ]
  ;; slow down so you are driving more slowly than the car ahead of you
  let deceleration 0 + random-float .7
  set speed [ speed ] of car-ahead - deceleration

end
```