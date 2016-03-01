* Brouter=bicycle router as Android application is primarily intended for bicycles, but its principles can be used for foot routes as well. It is off-line navigation engine and GPX route file generator for routes along [OpenStreetMaps](https://www.openstreetmap.org) ways. The companion [brouter-web](http://brouter.de/brouter-web/) can be used as well for the route planing along OSM ways, and profile testing. 

* Profiles for hiking are the long term experiment, triggered by demand to make automatic SAC_scale restrictions for trip planning/routing. 

* **BE AWARE** that _Brouter application and Brouter web **cannot be used for off-the-way free hiking**_, and the usage in areas with incomplete way mapping is very limited. Brouter is applicable to the OSM mapped ways/paths only.

* The usage of Brouter in mountains areas can be advantage,
it the marked ways are the only legal a/o safe ways to follow ,especially in emergency or bad trail visibility.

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

* Some people make consider navigation for the hiking as IT excess, and they may be partially right, for ideal conditions. But unexpected events like getting lost, injuries, bad weather or invisible trails can  turn the trip into a run for the life. Imagine transportation of the friend with a broken leg or appendicitis, in fog or snowing, following the trail you can barely see in icy wind....   You can just select the destination and listen the voice guidance, carrying a body in the need.
