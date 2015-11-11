#### CAR PROFILES

* Brouter uses Parameter Costfactor(CF) >=1.0 to calculate an effective way length. A 10 km long road penalized with CF 1.5 is taken as it was not penalized 15 km long road with CF=1.0. This allows the road prioritizing.

* [**Fast**](https://raw.githubusercontent.com/poutnikl/Car-Profile/master/Car-test-Fast.brf) profile takes CF=1.0 for the fastest motorways with maxspeed=130 km/h.  For slower roads is CF derived either from explicit maxspeed parameter, either from supposed implicit speed for given road class.  
[**Fast no toll**](https://raw.githubusercontent.com/poutnikl/Car-Profile/master/Car-test-Fast-notoll.brf) profile is the variant of the above, but avoiding paid motorways and toll points.  
[**Eco**](https://raw.githubusercontent.com/poutnikl/Car-Profile/master/Car-test-Eco.brf) profile is based on the least estimated fuel consumption.   
[**EcoFast**](https://raw.githubusercontent.com/poutnikl/Car-Profile/master/Car-test-EcoFast.brf) profile (recommended) is a weighted average of Fast and Eco ones, giving 60% weight to Eco evaluation.

* More about the Eco idea is this: 
   * Let us have 2 alternative roads from A to Bllustrative ).

   * Route1 is 110 km long, with cruising speed 120 km/h, lasting 55 minutes, consuming 8 L/100 km, i.e. 7.33 L  
Route2 is 90 km long, with cruising speed 90 km/h, lasting 60 minutes, consuming 6 L/100 km, i.e. 5.4 L  
Route1 is slightly faster, but consumes more fuel, by longer distance and higher specific consumption.  
Fast mode chooses Route1 as faster, Eco mode chooses Route2 as cheaper. 


* Start/Stop points like crossroads and slowing down by curves  
affect travelling time in Fast profile and price in Eco profile.  
They are evaluated withig abilities of Brouter scripts. 




---
As car routes are usually longer than bicycle routes, you may notice time outs in Locus for routes longer than 50-100 km, if navigation is configured to use Brouter. The reason is Brouter is computation intensive and Locus may not be patient enough.

There are 2 solutions>

- Generate GPX file and navigate along it.

- Generate GPX file, but then choose Server mode option, with assigning to Brouter navigation mode (Car fast/short).
It makes Brouter to use just analysed data for the same future destination+profile calculations, So if you use the same destination+profile later in Locus, it will be fast enough to fit the time out limits. It is like a kind of the Brouter training for a particular route.  The data are volatile, so one must not use other Brouter routing in between.