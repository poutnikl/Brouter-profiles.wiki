 * Trekking MTB profiles are rather making trekking routes more MTB-like, than being MTB profiles. For serious and true MTB profiles, search for or ask MTB specialists in [Brouter support Google group](https://groups.google.com/forum/#!forum/osm-android-bikerouting),   or subscribe to the group and post there by [sending email](mailto:osm-android-bikerouting@googlegroups.com)

* The idea behind Trekking MTB profiles is involving **[[MTB_factor|MTB_factor-and-smallpaved_factor]]**, that causes progressive promotion of "bad" ways worse than small paved ways and penalization of mainroads. It also causes progressive cancelling eventual way [roughness](glossary#r) ( combined Smoothness/MTB-scale penalty ) and [Elevationcost](glossary#e), ( fully at MTB_factor = +3.0 ).

* The rate of promotion/penalization is given by the multiple of [[way coefficient|MTB_factor-and-smallpaved_factor]] from interval +1(trunks)..-1(paths) and MTB_factor. E.g. if MTB factor is 2, a track has a factor -0.5, promotion of the tracks +2 time -0.5 = -1.0, so the track gets the costfactor decreased by 1.0.

* MTB_factor be negative, reversing the effect, and can be combined with [[iswet_flag]] and [[smallpaved_factor|MTB_factor-and-smallpaved_factor]]. 

* Custom MTB_factor values can be used for the profile trimming to balance personal preferences toward main roads and MTB trails. Recommendations for custom MTB_factors are 

    * Trekking profiles    -0.5 - +1.0.
    * MTBlike profiles     +1.0 - +2.5.
    * Fast profiles        -0.5 - -1.5
    * As extreme can be used -1.5 - -2.0 as fastbike-like profile, or +2.5 - +3.0(MTB hardcore). 

* **Warning** MTB_factor 3.0 takes all MTB scales as equal,  so it can kill you. In contrary to [SAC](https://wiki.openstreetmap.org/wiki/Key:sac_scale#Values) hard limits of [[Hiking-profiles]],  
[MTB scale](https://wiki.openstreetmap.org/wiki/Key:mtb:scale#mtb:scale.3D0-6) hard limits for bike profiles are not yet implemented.

* Trekking profiles with negative MTB_factor are **fast but still trekking** profiles. They are promoting main roads, penalizing unpaved roads, both gradually according to highway=* and surface related tags. They become comparable to fastbike profile for MTB factor <= -1.5.

* The standard [Fastbike](http://brouter.de/brouter/profiles2/fastbike.brf), resp. [fastbike-lowtraffic](http://brouter.de/brouter/profiles2/fastbike-lowtraffic.brf) profile are more oriented to speed road bikes, being close to dedicated pedelec and velomobile profiles within [Brouter-web profile list]( http://brouter.de/brouter/profiles2/ )
