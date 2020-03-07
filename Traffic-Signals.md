## Traffic Signals: Setup
I put the traffic signal to stop the cars at a junction, which usually happens in the real world.
I gave a `random` 11 to each traffic signal to give up to 5 minutes of stopping time and the other 5 minutes of flowing time. 
`auto?` will drop by 1 unit per tick, and if `auto?` is equal and greater than 5, the traffic colour will turn to green and *vice versa* if `auto?` is less than 5.

```
to set-signals
; Set Signals on junctions
  ask nodes [
    ifelse count my-links > 2
      [set size 3
       set intersection? true
       set auto? random 11
    ]
      [  color grey ]
  ]

  ask nodes with [intersection? = true][
    if auto? >= 5 [set color green set green-light? true]
    if auto? <  5 [set color red set green-light? false]
    set pcolor black + 5
    ask neighbors [set pcolor black + 5]
    ask patches with [pcolor = black + 5] [set intersection true]
  ]
end
```



## Traffic Signals: Activating
The model asks the signals to free all the traffic flow between 2am and 6am, and start controlling them on the other hours.


```
to set-signal-colours
  let hours item 1 table:get no2-back (ticks + 1)

  ask nodes with [intersection? = true] [
   ifelse hours >= 2 and hours < 6
    [ set auto? 10 set color green set green-light? true
    ]
    [
    set auto? auto? - 1
    if auto? >= 5 [set color green set green-light? true]
    if auto? <  5 [set color red set green-light? false]
    if auto? <= 0 [set auto? 30 + random 30]
    ]
  ]
end
```

If any cars encounter a red light, then the model asks the vehicles who meet the criteria to reduce the speed to zero (i.e. full stop). Once the red light changes to green, each vehicle will proceed their journey with some speed variation.

```
to meet-traffic-lights
  ask cars [
  if any? nodes in-radius 2 with [green-light? = false][ set speed 0 ]
  if any? other nodes in-radius 1 with [green-light? = true]
    [set speed (speed + (speed-variation + random-float 1)) ]
  ]
end
```

