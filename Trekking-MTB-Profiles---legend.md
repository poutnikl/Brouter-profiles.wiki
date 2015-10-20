##### Trekking MTB Profiles - legend

* **Trekking MTBs** are not primarily intended to MTB, but rather to making trekking routes more MTB-like. They involve _MTB_factor_ parameter, progressively promoting - penalizing from unpaved surfaces to mainroads.

* MTB_factor can be both positive, looking for more MTB-like tracks, or negatives, looking more for mainroads.

* MTB_factor Penalty/promotion does not distinguish surfaces aside of mainroad/paved/not unpaved/unpaved.  

* if MTB_factor=0.6, 
it gives costfactor penalty 0.6 to mainroads ( telling to routing engine 1 km is by 600 m extra longer  )
it gives costfactor penalty 0.2 to other paved roads/tracks
it gives costfactor promotion 0.2 to paved roads/tracks that are marked neither paved nor unpaved
it gives costfactor promotion 0.6 to paved roads/tracks that are marked neither paved nor unpaved

  * For tweaking Trekking bikes, I recommend values for MTB_factor from interval -0.5 - +1.0.
  * For simulation of true MTB profiles, you may try to experiment with MTB_factor +1.0 - +2.5.
  * For Fast Trekking profiles, I recommnend to try -0.2 - -1.5.

  * As extreme can be used -2.0(very fastbike-like) up to +3.0(MTB hardcore). 
  * **Warning** MTB_factor 3.0 takes all MTB scales as equal,  so it can kill you. In contrary to SAC hardlimits of Hiking profiles, MTB scale hard limits are not yet implemented.

  * Costfactors are always finally clipped to 1.0 as minimum, as Brouter requires.

  * Additionally, MTB_factor progressively cancels eventual Smoothness/MTB-scale penalty, fully at MTB_factor = +3.0
  * Additionally, MTB_factor progressively cancels uphill downhill costs and cutoffs

  * For illustration, If MTB_factor is e.g. 0.6, then costfactors are shifted by this way: 
    * Main road                            1.2 -> 1.8 ( by 0.6 )
    * Paved surface                        1.1 -> 1.3 ( by 0.2 )
    * Not unpaved                          1.5 -> 1.3 ( by -0.2 )
    * Unpaved                              2.0 -> 1.4 ( by -0.6 )
    * Unpaved with roughness penalty 1.0:  2.5 -> 1.7 ( by -0.6 + -0.2)

* Note that any of Trekking MTB profile can have its wet variant by setting the global flag iswet=1. Both MTB_factor and iswet flag can be combined.