## Methodology: Non-exhaust Emission and Dilution
non-exhaust emissions depend on the weight of the vehicle, how congested the traffic is, and speed. It would be likely that air quality can be worse during rush hours when all types of vehicles idling in huge traffic congestion.


Recently, the [Air Quality Experts (2019)](https://uk-air.defra.gov.uk/assets/documents/reports/cat09/1907101151_20190709_Non_Exhaust_Emissions_typeset_Final.pdf) argued that non-exhaust emissions are equally exacerbating human health but there is less regulation compared to that of exhaust emission. This report and the publication from the [EEA (2019)](https://www.eea.europa.eu/publications/emep-eea-guidebook-2019/part-b-sectoral-guidance-chapters/1-energy/1-a-combustion/1-a-3-b-vi/view) both agreed that non-exhaust emission is equally important as exhaust emission and that there are three main sources that contribute to air pollution, namely tyre wear, brake wear, and road surface wear.

<!--배기가스의 규제로 인한 차량의 배기가스 배출보다는 운전자의 성향에 따른 미세먼지 배출이 훨씬 더 중요해졌다고--> 

As such, this study grouped emission sources into three categories: tyre wear, brake wear, and road surface wear ([Air Quality Experts, 2019](https://uk-air.defra.gov.uk/assets/documents/reports/cat09/1907101151_20190709_Non_Exhaust_Emissions_typeset_Final.pdf)). Some publications include resuspension as a fourth contributor from the emission side, but for this study, resuspension part will be articulated in the dispersion section. In the following sections, we will look closer to the algorithms by each vehicle components.

![algorithm](https://i.imgur.com/50iCqKN.jpg)


### 1. A Simplified Algorithm to Measure Non-exhaust Emission
The total emission attributed to non-exhausted sources can be articulated with the following equation.

![](https://latex.codecogs.com/gif.latex?E_%7Btotal%7D%20%3D%20E_%7BTyre%7D%20&plus;%20E_%7BBrake%7D%20&plus;%20E_%7BRoad%7D%20&plus;%20E_%7BResus%7D)

* E<sub>Total</sub>: the total non-exhuast PM emission
* E<sub>Tyre</sub>: PM emission from tyre wear
* E<sub>Brake</sub>: PM emission from brake wear
* E<sub>Road</sub>: PM emission due to road abtrasion
* E<sub>Resus</sub>: Corresponds to resuspension emissions


#### 1) Tyre Wear

![](https://latex.codecogs.com/gif.latex?E_%7BTyre%7D%20%3D%20%5Csum_%7Bi%3D1%7DN_j%20%5Ctimes%20M_j%20%5Ctimes%20EF_%7BTyre%2Cj%7D%20%5Ctimes%20F_%7Bs%2Ci%7D%20%5Ctimes%20S%28V%29)

* E<sub>Tyre</sub>: Total emission for the defined time period and spatial boundary (g)
* N<sub>j</sub>: Number of vehicles in category j within the defined spatial boundary
* M<sub>j</sub>: mileage (km) driven by each vehicle in category *j* during the defined time period
* EF<sub>Tyre,j</sub> = TSP mass emission factor for vehicles in category *j* (g/km)
* F<sub>s,i</sub> = mass fraction of Particles that can be attributed to particle size class *i*
* S(*V*): Correction factor for a mean vehicle travelling speed *V*

<br>

From the model settings section<!-- Cite the section-->, we know that a vehicle represents 10 vehicles in reality, and each patch (or grid cell) represents 30m resolution. Since there is a discrepancy on the units between the scientific reports (g) and the monitoring stations (µg), it is also worthwhile to align the units. Here we convert km to 30m, grams to micrograms, and always multiply 10 to give accurate results.

According to the table below, one passenger car (j) has an emission factor of .0107 (.0067-.0162) (g/km). In NetLogo, this can be converted to 32.1 per patch with an uncertainty range of 20.1 - 48.6. The size distribution F<sub>s,i</sub> can be converted by a fraction of 6 for PM<sub>10</sub>. 

In terms of vehicle speed, EEA sets the parameter *V* by 1.39 below 40km/h, and declining effect of (-0.00974 $\times$ V + 1.78) between 40-90km/h. This slope speculates that speed associates with traffic mass.

