* Brouter uses parameter Costfactor(CF) >=1.0, calculated by its script-like profiles,  
to determine considered an effective way length. A 10 km long road penalized with CF 1.5  
is taken as if its length was 15 km. This allows the road prioritizing.

* [**Fast**](https://raw.githubusercontent.com/poutnikl/Car-Profile/master/Car-test-Fast.brf) profile takes CF=1.0 for the fastest motorways with maxspeed=130 km/h.  For slower roads is CF derived either from explicit maxspeed parameter, either from supposed implicit speed for given road class.  
[**Fast no toll**](https://raw.githubusercontent.com/poutnikl/Car-Profile/master/Car-test-Fast-notoll.brf) profile is the variant of the above, but avoiding paid motorways and toll points.  
[**Eco**](https://raw.githubusercontent.com/poutnikl/Car-Profile/master/Car-test-Eco.brf) profile is based on the least estimated fuel consumption.   
[**EcoFast**](https://raw.githubusercontent.com/poutnikl/Car-Profile/master/Car-test-EcoFast.brf) profile (recommended) is a weighted average of Fast and Eco ones, giving 60% weight to Eco evaluation.

[[Mode ideas here|Car-profile-ideas]]