##### Hiking profiles

* My Hiking profiles are based on the release version of 
[Hiking profile template](https://raw.githubusercontent.com/poutnikl/Hiking-Poutnik/master/Hiking.brf). 

[[Hiking profiles verbose comments|Hiking profiles verbose comments]]

* If the profiles are used with Locus Map application for direct navigation use, assign them within Brouter to the **foot-fast** navigation mode, as Locus Map GUI does not use foot-short :-( .  A workaround for one-time use of whatever profile you want is to: 
    * define Locus points named **to**, **from**, optionally **viaN**  ( best by quick points)
    * launch Brouter that will ask you for the explicit profile selection
    * import in Locus the route Brouter generated from MAPITEMS
    * set navigation a/o guideance along the route

* The profiles evaluate road/track/path classes, quality of surface and and also [**SAC scale**](http://wiki.openstreetmap.org/wiki/Key:sac_scale#Values) - alpine path difficulty rating.  If SAC scale rating is missing, then - if available - evaluation falls back to evaluation of [MTB scale](http://wiki.openstreetmap.org/wiki/Key:mtb:scale#mtb:scale.3D0-6). There is done MTB2SAC mapping in such a case. 

* See also some OSM related pages like [Hiking](http://wiki.openstreetmap.org/wiki/Hiking) or [Safety measures] (http://wiki.openstreetmap.org/wiki/Safety measures_on_hiking_trails).

* Hiking profiles below differ each other (aside of wet variants) in 2 SAC scale parameters. 
    * The first value is "end of comfort zone", after which the path costfactor progressively grows.
    * The second one as "hard limit of the challenging zone". 
        * IF this hard limit is crossed, the default behavior is the forbidden path will be routed through ONLY if it is the only option left to ever reach the destination. 
        * This behavior can be changed by setting hard limit penalty to 10000 that totally forbids such routing, so the routing will fail. It may happen in the only path case, or if the start, destination or via-points lay on such forbidden path.

* The older version of my Hiking profile [**Hiking-beta**](http://brouter.de/brouter/profiles2/hiking-beta.brf) is included in standard profile set of [**Brouter-web**](http://brouter.de/brouter-web/),
but not in the Brouter application.

* [**Walking.brf**](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Walking.brf) is the profile intended for easy paths, avoiding stoney terrains, as well as for general walks.(max SAC T1)

* [**Hiking.brf**](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Hiking.brf) is intended for easy hiking, with some stones under feet.(SAC opt-max T1-T2)

* [**Walking-wet**](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Walking-wet.brf) and [**Hiking-wet**](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Hiking-wet.brf) variants are intended to be used in rainy or wet weather, avoiding sliding and muddy boots.

* [**Mountain-hiking-easy.brf**](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Mountain-hiking-easy.brf) is intended for easy hiking in mountains, with occasional hand help (SAC opt-max T2-T4).

* [**Mountain-hiking.brf**](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Mountain-hiking.brf) is intended for demanding hiking in mountains, with regular hand work in exposed places.(SAC opt-max T3-T5)

* [**Alpine-hiking.brf**](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Alpine-Hiking.brf) is intended for Alpine hiking including pass challenging places(SAC opt-max T4-T6)

* More end user profiles can be easily derived by tuning tunable parameters of the template, e.g. different [SAC scale](http://wiki.openstreetmap.org/wiki/Key:sac_scale) profiling.

* [**Hiking profile template development versions**](https://github.com/poutnikl/Hiking-Poutnik)

* Some people make consider navigation for the hiking as IT excess, and they may be partially right, for ideal conditions. But unexpected events like getting lost, injuries, bad weather or invisible trails can  turn the trip into a run for the life. Imagine transportation of the friend with a broken leg or appendicitis, in fog or snowing, following the trail you can barely see in icy wind....   You can just select the destination and listen the voice guidance, carrying a body in the need.