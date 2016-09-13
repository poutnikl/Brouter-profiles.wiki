### To avoid or suppress confusion about Iswet flag:

* Suggested name of Locus GUI flag is **Wet conditions** 

* **iswet flag is not about**  
    * BRouter keywords nor features, as it is a user variable in my custom profiles.
    * Addressing persistent wet conditions. There is OSM tagging for it, like surface=mud, or ford=yes.
    * Relation to any OSM weather specific conditional tagging.
    * Forbidding any road

* **iswet flag is about**  
    * Weather related, temporary surface wet conditions.
    * Applying the different set of priorities for various combinations of OSM ways and surfaces.
    * Shifted decision point for routing algorithm what way from the alternatives to take.
    * Situations, when a biker feels the overall surface wet conditions crossed his/her personal "wet conditions threshold", depending on riding purpose, surface type and personal perception. 
        * Most bikers are familiar with typical scenario _"I usually take this shortcut along the soily but fine track. But during wet conditions, I rather take this main road detour."_ 

*  There is several different **effects of the wet conditions**, affecting riding safety, difficulty or just convenience:
    * Slippery of Cobblestone, setts, stones generally and grass
    * Stickiness of sand, dust and fine gravel
    * Soil and dust can get sticky, muddy, slippery, "splashy" and "pondy".

* **Iswet applicability**
    * The main purpose of iswet in bike context is for _trekking bikes on mixed surface network_, switching road priorities, if there is "wet enough outside".
    * Paved-road-only bikers may find just a limited use for cobblestone/sett road cases. 
    * MTB bikers riding soil/grass only trails may find little use for it, except for hiking note below, or eventually the fallback option if really very wet or if they are alrady tired. Some waterproof bikers may not feel affected by weather nor surface wet conditions, so iswet flags is definitely useless for them. 
    * Iswet gets some use for urban area walking on mixed surface OSM network. For hiking on mainly grass/soil trail there is very limited use for iswet flag, like slippery grass or dolomite stones being better than muddy slides. 

* **Iswet implementation**
    * Road preferences are in BRouter expressed as the proportionality constant called **costfactor(CF)**. Any way of the length L is taken as if it has an equivalent length(EL) = CF . L.
         * In fact, everything is in BRouter expressed as EL and Brouter always search for the shortest total EL.one. It covers also initial way costs(ferries, switching roads) , turncost(curves) and the elevation changes.  
    * Iswet increases CF ( by various amount ) for the affected ways and mildly decrease CF of paved ways( but the case for cobblestones/setts ).
    
* **Example**

Imagine decision case of 5 km of primary road and alternative unpaved track.(numbers just illustrative )

|Track length[km]|Dry conditions decision |Wet conditions decision|
|    :----:      | :--------------------- | :-------------------- |
|1.0|I prefer tracks to cars|Shortcut is good to take|
|1.5|I prefer tracks to cars|Shortcut is still good to take|
|3.0|I prefer tracks to cars|Hm, I rather take the primary|
|3.0|I prefer tracks to cars|...|
|7.0|I still prefer tracks to cars|...|
|10.0|I still prefer tracks to cars|...|
|15.0|Hmm, I take rather the primary|...|

***

* Loosely related to Iswet flag are [[MTB_factor and smallpaved_factor|MTB_factor-and-smallpaved_factor]], but they serve different purposes.
    * Logical Iswet addresses weather determined preference shifts.
    * Numerical MTB_factor (renamed as Offroad factor for hiking profiles) addresses shifts of the profile behaviour toward MTB or road-bike profile.
    * Numerical smallpaved_factor puts extra focus to being trekking profile,progressively penalizing big roads and unpaved ways.   All can be combined.
