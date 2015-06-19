* **Trekking-Dry** is my default trekking profile, being identical to default configuration of [Trekking-Poutnik template.](https://raw.githubusercontent.com/poutnikl/Trekking-Poutnik/master/Trekking-Poutnik.brf). It has multiple enhancement, compared to Brouter reference profile Trekking.brf.

* **Trekking Wet** is modification of above , penalizing muddy / slicky surfaces and slightly promoting mainroads.

* **Trekking MTBs** are not really intended to MTB, but rather making trekking routes more MTB-like. They involve _MTB_factor_ parameter, progressively promoting - penalizing from unpaved surfaces to mainroads ( penalties -0.2..0.2 for light, -0.5..0.5 for medium, -1.0..1.0 for Strong. Additionally it partially cancels roughness penalty. 

* **Trekking-Fast** uses negative value of _MTB_factor_ is used, e.g. -0.5, one gets a kind of fast
Trekking profile, promoting paved roads, especially main roads, penalizing unpaved roads. It still remains rather Trekking kid of profile, especially if _MTB_factor_ is well tuned. Fastbike profile is more speed road bikes oriented.

* **Hiking Beta** [Hiking.brf](https://raw.githubusercontent.com/poutnikl/Hiking-Poutnik/master/Hiking.brf) is still under development, involving wet mode and MTB + SAC difficulty scales. I got a feedback it seems quite useable.