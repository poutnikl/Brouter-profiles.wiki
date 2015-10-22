##### Trekking MTB Profiles - legend

 * Trekking MTB profiles are not primarily intended to MTB, but rather to making trekking routes more MTB-like. For serious and true MTB profiles, ask specialists in Brouter dedicated Google group  
<https://groups.google.com/forum/#!forum/osm-android-bikerouting>,  
or if you subscribe to it,  you can use email interface <mailto:osm-android-bikerouting@googlegroups.com>

* The idea behind Trekking MTB profiles is involving **MTB_factor** parameter,  
      * promoting unpaved ways, less so not neither paved/unpaved roads  
      * penalizing mainroads,   less so other paved roads.

* MTB_factor is usually positive, but can be even negative, aiming toward stardard Fastbike profile.

* MTB_factor does not distinguish surfaces aside of mainroad/paved/not unpaved/unpaved.  



* Trekking profiles with negative MTB_factor could be also called **Trekking antiMTB profile**. They are a kind of fast bicycle profiles, promoting paved roads, especially main roads, penalizing other, expecially unpaved roads. They still remains rather Trekking profile. 

* Standard Fastbike profile is more oriented to speed road bikes, being close to dedicated pedelec and velomobile profiles within [Brouter-web profile list]( http://brouter.de/brouter/profiles2/ )

* The costfactor is a multiplier, that is applied to the physical road length to provide effective length. E.g. a 10 km primary road with costfactor 1.8 is taken as if it was 18 km long. 15 km long cycleway with costfactor 1.0 is then take as shorter= preferred to only 10 km primary road.
  E.g. 

  * For tweaking Trekking bikes, I recommend values for MTB_factor from interval -0.5 - +1.0.
  * For simulation of true MTB profiles, you may try to experiment with MTB_factor +1.0 - +2.5.
  * For Fast Trekking profiles, I recommnend to try -0.2 - -1.5.

* As extreme can be used -2.0(very fastbike-like) up to +3.0(MTB hardcore). 
* **Warning** MTB_factor 3.0 takes all MTB scales as equal,  so it can kill you. In contrary to SAC hardlimits of Hiking profiles, MTB scale hard limits are not yet implemented.

* Costfactors are always finally clipped to 1.0 as minimum, as Brouter requires.

* Additionally, MTB_factor progressively cancels eventual Smoothness/MTB-scale penalty, fully at MTB_factor = +3.0
* Additionally, MTB_factor progressively cancels uphill downhill costs and cutoffs

* For illustration, if MTB_factor=0.6, then it adds to the current road costfactor
  * a penalty 0.6 to mainroads ( telling to routing engine 1 km of the road is by 600 m extra longer  )
  * a penalty 0.2 to other paved roads/tracks
  * a promotion 0.2 to roads/tracks/paths that are marked neither paved nor unpaved
  * a promotion 0.6 to roads/tracks/paths that are marked unpaved

* Particular examples for the costfactor shifting
    * Main road                            1.2 -> 1.8 ( by 0.6 )
    * Paved surface                        1.1 -> 1.3 ( by 0.2 )
    * Not unpaved                          1.5 -> 1.3 ( by -0.2 )
    * Unpaved                              2.0 -> 1.4 ( by -0.6 )
    * Unpaved with roughness penalty 1.0:  2.5 -> 1.7 ( by -0.6 + -0.2)

* Note that any of Trekking MTB profile can have its wet variant by setting the global flag iswet=1. Both MTB_factor and iswet flag can be combined.