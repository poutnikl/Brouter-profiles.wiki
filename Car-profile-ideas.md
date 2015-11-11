* Brouter uses parameter Costfactor(CF) >=1.0, calculated by its script-like profiles,  
to determine considered an effective way length. This allows the road prioritizing.

* A 10 km long road that takes 50% more time than the ideal road can be penalized with CF 1.5,  
so it is taken as if its length was 15 km. 
* Similarly a 10 km long road that is estimated to consume 20% more fuel than ideal road  
can be penalized with CF 1.2, so it is taken as if its length was 12 km. 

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