### To avoid or suppress confusion about Iswet flag:

* **iswet flag is not about**  
    * BRouter keywords nor features, as it is a user variable in my custom profiles.
    * Addressing persistent wet conditions**. There is OSM tagging for it, like surface=mud, or ford=yes.
    * Relation to any OSM weather specific conditional tagging.
    * Forbidding any road

* **iswet flag is about**  
    * Weather related, temporary surface wet conditions.(+)
    * Applying the different set of priorities for various combinations of OSM ways and surfaces.
    * Shifted decision point for routing algorithm what way from the alternatives to take.
    * Situations, when a biker feels the overall surface wet conditions crossed his/her personal "wet conditions threshold", depending on riding purpose, surface type and personal perception. Most bikers are familiar with typical scenario _"I usually take this shortcut along the soily but fine track. But during wet conditions, I rather take this main road detour."_ 

*  There is several different **effects of the wet conditions**, affecting riding safety, difficulty or just convenience:
    * Slippery of Cobblestone, setts, stones generally and grass
    * Stickiness of sand, dust and fine gravel
    * Soil and dust can get sticky, muddy, slippery, "splashy" and "pondy".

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
