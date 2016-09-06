### To avoid or suppress confusion about Iswet flag:

* iswet flag is not part of BRouter keywords nor features, but a user variable in my custom profiles.

* The wet surface condition of ways may affect their attractiveness for the route planning or on-the-road decisions. Depending on riding purpose, surface type and personal perception sensitivity, there is a point where a biker re-evaluates his/her priorities about choosing alternatives. 
* Iswet addresses temporary wet surface conditions of natural origin. Persistent wet condition is out of iswet scope. There is OSM tagging to address it, like surface=mud, or ford=yes.
* Cobblestone, setts, stones generally and grass can be slippery.  Sand, dust and fine gravel can get adhesive to equipment. Soil and dust can get sticky, muddy, slippery, "splashy" and "pondy".
* Most bikers are familiar with typical scenario _"I usually take this shortcut along the soily but fine track. But  if there is wet outside, I rather take this main road detour."_ What is already or still wet or muddy depends on the biker opinion. ( A commuting office girl on the Brompton folding bike differs to allweather hardcore MTBiker ).

* iswet flag has no relation to any OSM weather specific conditional tagging. Neither it forbides any road, in contrary to avoid_motorways or avoid_tolls flags in my car profiles. All the flag does is applying a different set of priorities for various combinations of OSM ways and surfaces. That leads to shifted decision point for routing algorithm what way to take.

* Iswet flag is intended for such situations, when a biker feels the overall surface wetness of OSM ways in the area crossed his/her "is wet decision point".  If a biker never feels such point is ever reached, iswet flag is useless for him/her and he/she may stop reading further. But others may find a use for it.

* The suggestions to name it maybemuddy or PotMud makes less sense on surfaces that do not get muddy when wet. Also not all effects of iswet are related to being muddy. E.g. it penalizes cobblestone or sett roads a lot, especially in downhill, as it is really dangerous surface at higher speed, if wet. Shortly, being wet is more general.     

* The main purpose of iswet in bike context is for trekking bikes on mixed surface OSM way network, switching road priorities, if there is "wet enough outside".
* Paved-road-only bikers may find just a limited use for cobblestone/sett road cases. 
* MTB bikers riding soil/grass only trails may find little use for it, except for hiking note below, or eventually the fallback option if really very wet or if they are alrady tired. Some waterproof bikers may not feel affected by weather nor surface wet conditions, so iswet flags is definitely useless for them. 

* Iswet gets some use for urban area walking on mixed surface OSM network. For hiking on mainly grass/soil trail there is very limited use for iswet flag, like slippery grass or dolomite stones being better than muddy slides. 

* Iswet flag attempts to address temporary wet conditions by shifted set of road preferences, compared to dry conditions. Road preferences are in BRouter expressed as equivalent length of the perfect road, with proportionality constant called **costfactor**.  In fact, everything is in BRouter expressed in final step as an equivalent length and Brouter always search for the shortest one. The "raw way equivalent lenght"  = "way length" * costfactor. Final equivalent length contains also initialcost, turncost and the elevation equivalent length.  

     * Small example ( particular numbers are just illustrative ): Let suppose there is a paved track of length 5 km, with costfactor 1.0 ( the best ) and earth/ground/soil track length 3 km, with costfactor 1.3
     * 5 * 1 > 3 * 1.3  so BRouter takes soil track.
     * with iswet=1, the soil track has the higher costfactor. e.g. 2.5
     * now, 5 * 1 < 3 * 2.5, so BRouter takes paved track.
     * BUT if the soil track was not 3 km long, but just 1.9 km, than 5*1 > 1.9 * 2.5, as 5 > 4.75 and BRouter would still take the soil track.

* Iswet decreases preferences ( by various amount ) for such surfaces, that according to OSM tagging can be weather affected. Like those getting slippery ( cobblestones / setts / grass) , muddy ( ground, earth, dust) or unpleasant ( sand, fine gravel ). OTOH, Iswet mildly increases preference of paved ways( but the case for cobblestones/setts ) to stay on the more convenient ( or safer in cobblestone/sett cases ( there is fix in 2.5.3 template version ) ) side. 


***

Loosely related to Iswet flag are [[MTB_factor and smallpaved_factor|MTB_factor-and-smallpaved_factor]], but they serve different purposes. They shift all-purpose behaviour of default trekking profile template. MTB_factor shifts it toward MTB or road-bike profile.  smallpaved_factor puts extra focus to being trekking profile.   Both can be combined.
