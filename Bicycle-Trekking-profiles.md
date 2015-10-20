##### Bicycle Trekking profiles
* All of them are based on the single [Trekking-Poutnik template.](https://raw.githubusercontent.com/poutnikl/Trekking-Poutnik/master/Trekking-Poutnik.brf). It implements usage of OSM tags [Smoothness](http://wiki.openstreetmap.org/wiki/Key:smoothness#Values) and  [MTB scale](http://wiki.openstreetmap.org/wiki/Key:mtb:scale#mtb:scale.3D0-6) rating for combined **Roughness** track penalties. It also involves uphill/downhillcostfactors, addressing climbing/down-riding specifics and some other enhancements.

* [**Trekking-Dry**](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Trekking-Dry.brf) is my default trekking profile, being identical to default configuration of the template.

* [**Trekking Wet**](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Trekking-wet.brf) is penalizing muddy / slicky surfaces and promoting paved roads and mainroads. 
In contrary to Trekking-Fast profile below, weather related preference shifts are not (easily) tunable for end users. OTOH, the profile distinguishes weather effect on different surface qualities.

* Note that any of Trekking MTB profile can have its wet variant by setting the global flag iswet=1. Both MTB_factor and iswet flag can be combined.

* **Trekking MTBs** are not primarily intended to MTB, but rather to making trekking routes more MTB-like. They involve _MTB_factor_ parameter, progressively promoting - penalizing from unpaved surfaces to mainroads.

  * [Trekking MTB light](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Trekking-MTB-light.brf) ( MTB_factor 0.2, penalties -0.2..0.2 )
  * [Trekking MTB medium](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Trekking-MTB-medium.brf)( MTB_factor 0.5, penalties -0.5..0.5 ) 
  * [Trekking MTB strong](https://raw.githubusercontent.com/poutnikl/Brouter-profiles/master/Trekking-MTB-strong.brf)( MTB_factor 1.0, penalties -1.0..1.0 ) 
  * As extreme can be used -2.0(very fastbike-like) up to +3.0(MTB hardcore). **Warning** MTB_factor 3.0 takes all MTB scales as equal, so it can kill you.... MTB scale hard limits are not yeat implemented.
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

* [**Trekking-Poutnik profile template development**](https://github.com/poutnikl/Trekking-Poutnik)