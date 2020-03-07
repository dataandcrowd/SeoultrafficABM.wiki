
```
to pollute
;Small Vehicles
  ask cars [
    let polluting one-of [link-neighbors] of to-node
    ;ask [link-with polluting] of to-node [set thickness 0.3]
    if class <= 2 [ask patches in-cone 1 60 [set pcolor 9]]
    if class = 3 and class = 4 [ask patches in-cone 1 60 [set pcolor 8]]
    if class = 5 [ask patches in-cone 1 90 [set pcolor 7 ]]
  ]
end


to calc-poll
;; NO2 Road
  ask patches with [road_buffer = true][
    set no2 (item 2 table:get no2-road (ticks + 1)) + random-float (item 3 table:get no2-road (ticks + 1))
    if pcolor = 9 [set no2 no2 * 1.1]
    if pcolor = 8 [set no2 no2 * 1.3]
    if pcolor = 7 [set no2 no2 * 1.7]
  ]

;; NO2 Back
  ask patches with [road_buffer = false][
    set no2 (item 2 table:get no2-back (ticks + 1)) + random-float (item 3 table:get no2-back (ticks + 1))
  ]


;; PM2.5 Road
  ask patches with [road_buffer = true][
    set pm2.5 (item 2 table:get pm2.5-road (ticks + 1)) + random-float (item 3 table:get pm2.5-road (ticks + 1))
    if any? cars-here with [speed >= .6] [set pm2.5 pm2.5 * 1.3]
    if any? cars-here with [speed  < .6] [set pm2.5 pm2.5 * 1.05]
  ]

;; PM2.5 Back
  ask patches with [road_buffer = false][
    set pm2.5 (item 2 table:get pm2.5-back (ticks + 1)) + random-float (item 3 table:get pm2.5-back (ticks + 1))
  ]
end



to fadeout
  ask patches with [pcolor = 9 or pcolor = 8 or pcolor = 7][
    ifelse countdown <= 0
      [ set pcolor white
        set countdown dilute ]
      [ set countdown countdown - 1 ]
  ]
end
```