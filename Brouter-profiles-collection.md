Note that the below "End user" profiles may be behind development version of the Trekking/Hiking-profile templates.
* **W A R N I N G**  For potentially challenging routes, always make visual consultation with maps and, if possible, with written guides. There is always possibility the automatic routing will not reveal a terrain trap. High MTB/SAC scale grades could be easily _**health/life threating**_.

##### Bicycle Trekking profiles
* All of them are based on the single [Trekking-Poutnik template.](https://raw.githubusercontent.com/poutnikl/Trekking-Poutnik/master/Trekking-Poutnik.brf). It implements usage of OSM tags [Smoothness](http://wiki.openstreetmap.org/wiki/Key:smoothness#Values) and  [MTB scale](http://wiki.openstreetmap.org/wiki/Key:mtb:scale#mtb:scale.3D0-6) rating for combined **Roughness** track penalties. It also involves uphill/downhillcostfactors, addressing climbing/down-riding specifics and some other enhancements.

* [**Trekking-Dry**](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Trekking-Dry.brf) is my default trekking profile, being identical to default configuration of the template.

* [**Trekking Wet**](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Trekking-wet.brf) is penalizing muddy / slicky surfaces and promoting paved roads and mainroads. Compared to Trekking-Fast profile below, Positive/negative penalties are fixed, not easily tunable, but more distinguished for different surface qualities.

* **Trekking MTBs** are not primarily intended to MTB, but rather to making trekking routes more MTB-like. They involve _MTB_factor_ parameter, progressively promoting - penalizing from unpaved surfaces to mainroads.

  * [Trekking MTB light](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Trekking-MTB-light.brf) ( MTB_factor 0.2, penalties -0.2..0.2 )
  * [Trekking MTB medium](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Trekking-MTB-medium.brf)( MTB_factor 0.5, penalties -0.5..0.5 ) 
  * [Trekking MTB strong](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Trekking-MTB-strong.brf)( MTB_factor 1.0, penalties -1.0..1.0 ) 
  * As extreme can be used -2.0(very fastbike-like) up to +3.0(MTB hardcore). 
  * For tweaking for Trekking bikes, I recommend values for MTB_factor from interval -0.5 - +1.0.
  * For Mountain bikes, you may try to experiment with MTB_factor +1.0 - +2.5.
  * For Fast Trekking profiles, I recommnend to try -0.2 - -1.5.
  * Costfactors are always finally clipped to 1.0 as minimum, as Brouter requires.
  * MTB_factor Penalty/promotion does not distinguish surfaces aside of mainroad/paved/not unpaved/unpaved.  
  * Additionally it progressively cancels eventual Smoothness/MTB-scale penalty, fully at MTB_factor = +3.0
  * For illustration, If MTB_factor is e.g. 0.6, then costfactors are shifted by this way: 
    * Main road                            1.2 -> 1.8 ( by 0.6 )
    * Paved surface                        1.1 -> 1.3 ( by 0.2 )
    * Not unpaved                          1.5 -> 1.3 ( by -0.2 )
    * Unpaved                              2.0 -> 1.4 ( by -0.6 )
    * Unpaved with roughness penalty 1.0:  2.5 -> 1.7 ( by -0.6 + -0.2)


* [**Trekking-Fast**](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Trekking-Fast.brf) uses negative value of _MTB_factor_ -0.5, what leads to a kind of fast
Trekking profile, promoting paved roads, especially main roads, penalizing unpaved roads. It still remains rather Trekking kind of profile. Standard Fastbike profile is more oriented to speed road bikes, beeing close to dedicated pedelec and velomobile profiles within [Brouter-web profile list]( http://brouter.de/brouter/profiles2/ )

##### Hiking profiles

* All my Hiking profiles are based on [Hiking profile template](https://raw.githubusercontent.com/poutnikl/Hiking-Poutnik/master/Hiking.brf). More end user profiles can be easily derived, e.g. different SAC profiling.

* The template includes evaluation of [SAC - alpine hiking difficulty rating](http://wiki.openstreetmap.org/wiki/Key:sac_scale#Values) ). It falls back to [MTB scale rating](http://wiki.openstreetmap.org/wiki/Key:mtb:scale#mtb:scale.3D0-6) evaluation, if SAC rating is missing. I got a feedback it seems quite useable. * See also some OSM related pages like [Hiking](http://wiki.openstreetmap.org/wiki/Hiking) or [Safety measures] (http://wiki.openstreetmap.org/wiki/Safety measures_on_hiking_trails).

* [**Walking.brf**](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Walking.brf) is the profile intended for easy paths, avoiding stoney terrains, as well as for general walks.(max T1)

* [**Hiking.brf**](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Hiking.brf) is intended for easy hiking, with some stones under feet.(T1-T2)

* [Walking-wet](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Walking-wet.brf) and [Hiking-wet](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Hiking-wet.brf) variants are intended to be used in rainy or wet weather, avoiding sliding and muddy boots.

* [**Mountain-hiking-easy.brf**](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Mountain-hiking-easy.brf) is intended for easy hiking in mountains, with occasional hand help (T2-T4).

* [**Mountain-hiking.brf**](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Mountain-hiking.brf) is intended for demanding hiking in mountains, with regular hand work in exposed places.(T3-T5)

* [**Alpine-hiking.brf**](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Alpine-Hiking.brf) is intended for Alpine hiking including pass challenging places(T4-T6)

