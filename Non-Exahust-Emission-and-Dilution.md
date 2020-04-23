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
* [E<sub>Tyre</sub>: PM emission from tyre wear](https://github.com/mrsensible/SeoultrafficABM/wiki/Non-Exahust-Emission-and-Dilution#tyre-wear)
* [E<sub>Brake</sub>: PM emission from brake wear](https://github.com/mrsensible/SeoultrafficABM/wiki/Non-Exahust-Emission-and-Dilution#tyre-wear)
* [E<sub>Road</sub>: PM emission due to road abtrasion](https://github.com/mrsensible/SeoultrafficABM/wiki/Non-Exahust-Emission-and-Dilution#surface-wear-ie-road-abrasion)
* E<sub>Resus</sub>: Corresponds to resuspension emissions


#### Tyre Wear [Top](https://github.com/mrsensible/SeoultrafficABM/wiki/Non-Exahust-Emission-and-Dilution#1-a-simplified-algorithm-to-measure-non-exhaust-emission)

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

In terms of vehicle speed, EEA sets the parameter *V* by 1.39 below 40km/h, and declining effect of (-0.00974 * V + 1.78) between 40-90km/h. This slope speculates that speed associates with traffic mass.

**Table** *TSP emission factors for source category road vehicle tyre wear* ([European Environment Agency, 2019](https://bit.ly/3cDrJjC))

| Vehicle class (j)   | TSP emission factor (g/km) | Uncertainty range |
|---------------------|----------------------------|-------------------|
| Two-wheel vehicles  | 0.0046                     | .0042 - .0053     |
| Passenger cars  | 0.0107                | .0067 - .0162  |
| Light-duty trucks   | 0.0169                     | .0088 - .0217     |
| Heavy-duty vehicles | Separate Equation          | .0227 - .0898     |

<br>

**Table** *Size distribution of tyre wear particles*
| Particle size class (i) | Mass Fraction of TSP |
|-------------------------|------------------------|
| TSP                     | 1                      |
| PM<sub>10</sub>         | 0.6                    |
| PM<sub>2.5</sub>        | 0.42                   |
| PM<sub>1</sub>          | 0.06                   |
| PM<sub>0.1</sub>        | 0.048                  |


<br>

**Equation** *Speed Correction*

| Velocity (km/h) | Factors (V)         |
|-----------------|---------------------|
| *V* < 40        | 1.39                |
| 40≤ *V* ≤90     | -0.00974 $\times$ *V* + 1.78 |
| *V* >90         | 0.902               |

![](https://i.imgur.com/CLrUsx6.png)


#### Brake wear [Top](https://github.com/mrsensible/SeoultrafficABM/wiki/Non-Exahust-Emission-and-Dilution#1-a-simplified-algorithm-to-measure-non-exhaust-emission)
The equation for brake wear is exactly the same as tyre wear, which only has a few differences in parameters.

![](https://latex.codecogs.com/gif.latex?E_%7BBrake%7D%20%3D%20%5Csum_%7Bi%3D1%7DN_j%20%5Ctimes%20M_j%20%5Ctimes%20EF_%7BBr%2Cj%7D%20%5Ctimes%20S%28V%29)

* *E<sub>Tyre<>/sub*: Total emission for the defined time period and spatial boundary (g/km)
* *N<sub>j</sub>*: Number of vehicles in category *j* within the defined spatial boundary
* *M<sub>j</sub>*: mileage (km) driven by each vehicle in category *j* during the defined time period
* *EF<sub>Br,j</sub>* = TSP mass emission factor from road wear for vehicles in category *j* (g/km)
* *F<sub>s,i</sub>* = mass fraction of TSP that can be attributed to particle size class *i*
* *S(V)*: Correction factor for a mean vehicle travelling speed V


As mentioned in the Tyre wear section, emission factors for passenger cars have to fit to a unit set in the virtual environment. Thus the EF value .0075(g/km) converts to 21.5(µg/patch). The size distribution of PM<sub>10</sub> is 0.98. The brake wear, particularly from the linings, are worn out quickly when the driver accelerates and decelerates frequently, and this tends to happen when the traffic volume is high.

<br>

**Table** *TSP emission factors for source category road vehicle brake wear*

| Vehicle class (j)   | TSP emission factor (g/km) | Uncertainty range |
|---------------------|----------------------------|-------------------|
| Two-wheel vehicles  | 0.0037                     | .0022 - .0050     |
| Passenger cars      | 0.0075                     | .0044 - .0010     |
| Light-duty trucks   | 0.0117                     | .0088 - .0145     |
| Heavy-duty vehicles | Separate Equation          | .0235 - .0420     |

<br>

**Table** *Size distribution of brake wear particles*

| Particle size class (i) | Mass Fraction of TSP |
|-------------------------|------------------------|
| TSP                     | 1                      |
| PM<sub>10</sub>         | 0.98                   |
| PM<sub>2.5</sub>        | 0.39                   |
| PM<sub>1</sub>          | 0.10                   |
| PM<sub>0.1</sub>        | 0.08                   |


<br>

**Equation** *Speed Correction*

| Velocity (km/h) | Factors (V)         |
|-----------------|---------------------|
| *V* < 40        | 1.67                |
| 40≤ *V* ≤95     | -0.0270 * *V* + 2.75 |
| *V* >95         | 0.185               |


![](https://i.imgur.com/0h8XARo.png)

<br>


#### Surface wear (i.e. Road Abrasion) [Top](https://github.com/mrsensible/SeoultrafficABM/wiki/Non-Exahust-Emission-and-Dilution#1-a-simplified-algorithm-to-measure-non-exhaust-emission)
Road surface wear is caused by the appearance of wheel marks when the vehicle passes or destroyed by heavy vehicles. The formula is as follows.

![](https://latex.codecogs.com/gif.latex?E_%7BRoad%7D%20%3D%20%5Csum_%7Bi%3D1%7DN_j%20%5Ctimes%20M_j%20%5Ctimes%20EF_%7BSW%2Cj%7D)

* E<sub>Road</sub>: Total emission for the defined time period and spatial boundary (g)
* N<sub>j</sub>: Number of vehicles in category j within the defined spatial boundary
* M<sub>j</sub>: mileage (km) driven by each vehicle in category j during the defined time period
* EF<sub>SW,j</sub> = TSP mass emission factor from surface wear for vehicles in category j (g/km)
* F<sub>s,i</sub> = mass fraction of TSP that can be attributed to particle size class I


0.0150 -> 45µg/m<sup>3</sup> in NetLogo.


**Table** *TSP emission factors from road surface wear*

| Vehicle class (*j*)   | TSP emission factor (g/km) |
|---------------------|----------------------------|
| Two-wheel vehicles  | 0.0060                     |
| Passenger cars      | 0.0150                     |
| Light-duty trucks   | 0.0150                     |
| Heavy-duty vehicles | 0.0760                     |


<br>

**Table** *Size distribution of raod surface wear particles*
| Particle size class (*i*) | Mass fraction (*f<sub>R,I</sub>*) of TSP |
|-------------------------|-----------------------------|
| TSP                     | 1                           |
| PM<sub>10</sub>         | 0.5                         |
| PM<sub>2.5</sub>        | 0.27                        |


### 2. Dispersion and Dilution [Top](https://github.com/mrsensible/SeoultrafficABM/wiki/Non-Exahust-Emission-and-Dilution#1-a-simplified-algorithm-to-measure-non-exhaust-emission)
대기오염물질의 확산모형은 많이 있으나, 이는 대부분 exhaust emission기반이라서 이 연구에 적합하지 않다.
따라서 미세먼지의 확산모형보다는 재비산하는 과정은 NetLogo에 있는 기본 `in-cone`을 이용하여 모의하였다.

희석되는 과정은 [Dillution paper](http://aaqr.org/files/article/592/13_AAQR-13-06-OA-0221_145-155.pdf)에 적힌대로 110초의 근사치인 ticks정도만에 사라지도록 설계하였다.


### 3. Application in NetLogo
이를 넷로고에 실제로 적용하면 다음과 같다.

* One passenger car
    * Tyre Wear:
    * Brake Wear
    * Surface Wear: 
    * Resuspension:
    * Dilution: 
    * PM<sub>10</sub> concentration: T + B + S + R - D


* Speed Transformation
    * 60km/h: 3
    * 40km/h: 2
    * 20km/h: 1
    * 10km/h: .5
    *  5km/h: .25
