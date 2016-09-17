 * Trekking MTB profiles are rather making trekking routes more MTB-like, than being MTB profiles. 

* For serious and true MTB profiles
      * search for or ask MTB specialists in [Brouter support Google group](https://groups.google.com/forum/#!forum/osm-android-bikerouting),  
      * or subscribe to the group and post there by [sending email](mailto:osm-android-bikerouting@googlegroups.com)

* The idea behind Trekking MTB profiles is involving **MTB_factor** parameter, that causes...
      * progressive promotion of "bad" ways worse than small paved ways
      * progressive penalization of main roads
      * progressive cancelling eventual Smoothness/MTB-scale penalty and up/downhill costs,  
        full cancelling at MTB_factor = +3.0

* The rate of promotion/penalization is given by [[way coefficient|MTB_factor-and-smallpaved_factor]] and MTB_factor.

* MTB_factor be negative, reversing the effect, making Fast Trekking profiles.

* MTB_factor can be combined with iswet flag and smallpaved_factor.

* MTB_factor can be used for profile trimming to balance personal preferences toward main roads and MTB trails.

* **Recommendations for custom MTB_factors**

    * Trekking profiles    -0.5 - +1.0.
    * MTBlike profiles     +1.0 - +2.5.
    * Fast profiles        -0.2 - -1.5

* As extreme can be used -2.0(fastbike-like) up to +3.0(MTB hardcore). 

* **Warning** MTB_factor 3.0 takes all MTB scales as equal,  so it can kill you. In contrary to [SAC](https://wiki.openstreetmap.org/wiki/Key:sac_scale#Values) hard limits of [Hiking profiles](https://github.com/poutnikl/Hiking-Poutnik/blob/master/README.md),  [MTB scale](https://wiki.openstreetmap.org/wiki/Key:mtb:scale#mtb:scale.3D0-6) hard limits are not yet implemented.

* Trekking profiles with negative MTB_factor could be also called **Trekking antiMTB profile**. They are a kind of fast trekking profiles, the most promoting main roads, the most penalizing unpaved roads. They still remains rather Trekking profile. The standard [Fastbike](http://brouter.de/brouter/profiles2/fastbike.brf), resp. [fastbike-lowtraffic](http://brouter.de/brouter/profiles2/fastbike-lowtraffic.brf) profile are more oriented to speed road bikes, being close to dedicated pedelec and velomobile profiles within [Brouter-web profile list]( http://brouter.de/brouter/profiles2/ )

