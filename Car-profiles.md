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
* with cruising speed 90 km/h
* lasting 60 minutes
* consuming 6 L/100 km
* i.e. 6*90/100 = 5.4 L / route

* Route1 is slightly faster, but consumes more fuel, by longer distance and higher specific consumption. 

* Fast mode chooses Route1 as faster. 
* Eco mode chooses Route2 as cheaper. 

* Stopping points has to be evaluated and added to them a distance penalty for Fast profile. 
* They are penalized even more for Eco/EcoFast profiles, as acceleration is fuel hungry. 

* Evaluation of events causing time/fuel consuming car accelerations from available Brouter data is in progress.

* EcoFast mode makes a weighted average of Fast and Eco approach, giving 60% weight to Eco evaluation.

---
As car routes are usually longer than bicycle routes, you may notice time outs in Locus for routes longer than 50-100 km, if navigation is configured to use Brouter. The reason is Brouter is computation intensive and Locus may not be patient enough.

There are 2 solutions>

- Generate GPX file and navigate along it.

- Generate GPX file, but then choose Server mode option, with assigning to Brouter navigation mode (Car fast/short).
It makes Brouter to use just analysed data for the same future destination+profile calculations, So if you use the same destination+profile later in Locus, it will be fast enough to fit the time out limits. It is like a kind of the Brouter training for a particular route.  The data are volatile, so one must not use other Brouter routing in between.