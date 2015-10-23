##### Trekking MTB Profiles - legend

 * Trekking MTB profiles are not primarily intended to MTB, but rather to making trekking routes more MTB-like. 

* For serious and true MTB profiles
      * search for or ask MTB specialists in [Brouter support Google group](https://groups.google.com/forum/#!forum/osm-android-bikerouting),  
      * or subscribe to the group and post there by [sending email](mailto:osm-android-bikerouting@googlegroups.com)

* The idea behind Trekking MTB profiles is involving **MTB_factor** parameter, thatcauses...
      * promoting of unpaved ways - defined by MTB_factor value.
      * light promoting of ways with undefined paved status  
            ( as defined by Brouter profile, not necessarily in physical sense )  
      * light penalizing of other paved roads
      * penalizing of main roads
      * progressive cancelling eventual Smoothness/MTB-scale penalty,  
              full cancelling at MTB_factor = +3.0
      * progressive cancelling uphill downhill costs and cutoffs, caring less about hilly paths.

* MTB_factor distinguishes surface quality only
    * by mainroad/paved/not unpaved/unpaved status
    * by combined smoothness / MTB_scale rating.

* MTB_factor can be combined with iswet=true/false flag,  
creating wet Trekking MTB profile variants (not tested ).

* **Recommendations for custom MTB_factors**

    * Trekking profiles    -0.5 - +1.0.
    * MTBlike profiles     +1.0 - +2.5.
    * Fast profiles        -0.2 - -1.5

* You may use a personal MTB_factor for easy trimming of a profile  
to balance your own trekking preferences toward mainroads and MTB trails.

* As extreme can be used -2.0(very fastbike-like) up to +3.0(MTB hardcore). 
* **Warning** MTB_factor 3.0 takes all MTB scales as equal,  so it can kill you. In contrary to SAC hard limits of Hiking profiles, MTB scale hard limits are not yet implemented.

* Trekking profiles with negative MTB_factor could be also called **Trekking antiMTB profile**. They are a kind of fast bicycle profiles, promoting paved roads, especially main roads, penalizing other, expecially unpaved roads. They still remains rather Trekking profile. Standard Fastbike profile is more oriented to speed road bikes, being close to dedicated pedelec and velomobile profiles within [Brouter-web profile list]( http://brouter.de/brouter/profiles2/ )

* For illustration, if MTB_factor=0.6, then it adds to the current road costfactor*
  * a penalty 0.6 to mainroads ( telling to routing engine 1 km of the road is by 600 m extra longer  )
  * a penalty 0.2 to other paved roads/tracks
  * a promotion 0.2 to roads/tracks/paths that are marked neither paved nor unpaved
  * a promotion 0.6 to roads/tracks/paths that are marked unpaved

* What is paved or unpaved is defined by profile variables ispaved, isunpaved,  
by evaluating OSM tag surface=* .

* Particular examples for the costfactor shifting - values are made up for the example.
    * Main road                            1.2 -> 1.8 ( by 0.6 )
    * Paved surface                        1.1 -> 1.3 ( by 0.2 )
    * Not unpaved                          1.5 -> 1.3 ( by -0.2 )
    * Unpaved                              2.0 -> 1.4 ( by -0.6 )
    * Unpaved with roughness penalty 1.0:  2.5 -> 1.7 ( by -0.6 + -0.2) |   0.2 = 1.0 . 0.6/3.0 

***
* The costfactor is a multiplier, that is applied to the physical road length to provide effective length. E.g. a 10 km primary road with costfactor 1.8 is taken as if it was 18 km long. 15 km long cycleway with costfactor 1.0 is then take as shorter= preferred to only 10 km primary road.

* Costfactors are always finally clipped to 1.0 as minimum, as Brouter requires.

