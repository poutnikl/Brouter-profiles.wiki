##### Trekking profiles
* All of them are based on the single [Trekking-Poutnik template.](https://raw.githubusercontent.com/poutnikl/Trekking-Poutnik/master/Trekking-Poutnik.brf). 

* [**Trekking-Dry**](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Trekking-Dry.brf) is my default trekking profile, being identical to default configuration of the template. It has multiple enhancement, compared to Brouter reference profile Trekking.brf.

* [**Trekking Wet**](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Trekking-wet.brf) is penalizing muddy / slicky surfaces and promoting paved roads and mainroads. Compared to Trekking-Fast profile below, Positive/negative penalties are fixed, not easily tunable, but more distinguished for different surface qualities.

* **Trekking MTBs** are not really intended to MTB, but rather making trekking routes more MTB-like. They involve _MTB_factor_ parameter, progressively promoting - penalizing from unpaved surfaces to mainroads ( penalties -0.2..0.2 for light, -0.5..0.5 for medium, -1.0..1.0 for Strong. Penalty/promotion does not distinguish surfaces aside of mainroad/paved/not unpaved/unpaved.  Additionally it partially cancels roughness penalty. 
  * [Trekking MTB light](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Trekking-MTB-light.brf)
  * [Trekking MTB medium](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Trekking-MTB-medium.brf)
  * [Trekking MTB strong](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Trekking-MTB-strong.brf)

* [**Trekking-Fast**](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Trekking-Fast.brf) uses negative value of _MTB_factor_ -0.5, what leads to a kind of fast
Trekking profile, promoting paved roads, especially main roads, penalizing unpaved roads. It still remains rather Trekking kind of profile. Standard Fastbike profile is more oriented to speed road bikes, beeing close to dedicated pedelec and velomobile profiles within [Brouter-web profile list]( http://brouter.de/brouter/profiles2/ )

##### Hiking profiles
* [**Hiking Beta**](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Hiking-beta.brf) , is first of my Hiking profiles, based on [Hiking profile template](https://raw.githubusercontent.com/poutnikl/Hiking-Poutnik/master/Hiking.brf). 
* It is still under development, involving wet mode and MTB + SAC difficulty scales. I got a feedback it seems quite useable.
* More variants can be easily derived, e.g. different SAC profiling ( alpine hiking dificulty rating )