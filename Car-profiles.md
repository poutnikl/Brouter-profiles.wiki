#### CAR PROFILES

Brouter uses Parameter Costfactor(CF) >=1.0 to calculate an effective way length. A 10 km long road with CF 1.5 is taken as it it was 15 km long. this allows the road prioriting.

* **Fast profile** take CF=1.0 for the fastest motorways with maxspeed=130 km/h. 

* **Eco profile** is based on the idea illustrated by this simplified example:

We have 2 alternative routes from A to B ( numbers are just illustrative ).

* Route1 is 110 km long
* with cruising speed 120 km/h
* lasting 55 minutes
* consuming 8 L/100 km
* i.e. 8*110/120=22/3=7.33 L / route

* Route2 is 90 km long
with cruising speed 90 km/h
lasting 60 minutes
consuming 6 L/100 km
i.e. 6*90/100 = 5.4 L / route

Route1 is slightly faster, but but consumes more fuel, by longer distance and higher specific consumption. Fast mode chooses Route1 as faster. But Eco mode chooses Route2 as cheaper. It still has a drawback with proper evaluation of strt/stop like events.

Stopping points are tried to be catch by the profile code and added to them a distance penalty for Fast profiles. They are penalized even more for Eco profiles, as acceleration is fuel hungry.

EcoFast mode makes a weighted everage, giving 60% weight to Eco evaluation.