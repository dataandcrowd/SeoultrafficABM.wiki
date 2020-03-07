
```
to add-cars
  ;set-default-shape cars "car"
  let hours item 1 table:get no2-back (ticks + 1)
  let incoming-vehicles 0

  if hours >= 5 and hours <= 10  [set incoming-vehicles 2]
  if hours >= 11 and hours <= 17 [set incoming-vehicles 1]
  if hours >= 18 and hours <= 20 [set incoming-vehicles 1]
  if hours >= 20 or hours < 5    [set incoming-vehicles 0]

  if (count cars) < car-limit-number and ticks mod 5 = 0 [
  create-cars incoming-vehicles [
    set random-car true
    set parked false
    set size 2
    set speed random-float 2
    set-destination ;; this section is vital

  let temp []
  let input_location (map patch [14 58 131 149 140 102 63 38 18 2] [181 184 164 99 46 17 34 40 86 103])
  foreach input_location [ x ->
    ask x [
      let val [who] of min-n-of 2 nodes [distance myself]
      let val-link link (item 0 val) (item 1 val)
      if val-link != nobody [set temp lput val-link temp]
      ]
  ]

    let r random-float 1
    let l item 0 temp
    if (0.1 <= r and r < 0.2)[set l item 0 temp] ; jahamunro
    if (0.2 <= r and r < 0.3)[set l item 1 temp] ; yulgokro north(near ehwa)
    if (0.3 <= r and r < 0.4)[set l item 2 temp] ; yulgokro east(near ddm)
    if (0.4 <= r and r < 0.5)[set l item 3 temp] ; sowolro
    if (0.5 <= r and r < 0.6)[set l item 4 temp] ; jongno
    if (0.6 <= r and r < 0.7)[set l item 5 temp] ; samildaero
    if (0.7 <= r and r < 0.8)[set l item 6 temp] ; seosomunro
    if (0.8 <= r and r < 0.9)[set l item 7 temp] ; Changgyeonggung-ro
    if (0.9 <= r and r < 1.0)[set l item 8 temp]  ; Jangchungdan-ro
    ifelse l = item 0 temp or l = item 1 temp or l = item 4 temp or l = item 5 temp or l = item 6 temp
      [set-next-car-link l [end2] of l] ;; ask the vehicles to head south
      [set-next-car-link l [end1] of l] ;; ask the vehicles to head north
    ]
  ]
; to verify I typed: ask node 5813 [print min-one-of nodes with [self != myself and not endpoint?][distance myself]]
end


to drive-out-of-cbd
  ask cars [ if any? cars-on nodes-here with [endpoint?][die]]
end


to kill-cars
let night item 1 table:get no2-back (ticks + 1)
    if (night >= 22 and night < 24 or night < 4) [
    ask n-of (int(.01 * count cars with [random-car = true])) cars with [random-car = true] [die]
  ]

end
```