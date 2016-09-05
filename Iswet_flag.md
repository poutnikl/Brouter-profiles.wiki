### To avoid or suppress confusion about Iswet flag:

* The wet surface condition of ways may affect their attractiveness for the route planning or on-the-road decisions. Depending on riding purpose, surface type and personal perception sensitivity, there is a point where a biker re-evaluates his/her priorities about choosing alternatives. 
* Iswet addresses temporary wet surface conditions of natural origin. Persistent wet condition is out of iswet scope. There is OSM tagging to address it, like surface=mud, or ford=yes.
* Cobblestone, setts, stones generally and grass can be slippery.  Sand, dust and fine gravel can get adhesive to equipment. Soil and dust can get sticky, muddy, slippery, "splashy" and "pondy".
* Most bikers are familiar with typical scenario _"I usually take this shortcut along the soily but fine track. But  if there is wet outside, I rather take this main road detour."_ What is already or still wet or muddy depends on the biker opinion. ( A commuting office girl on the Brompton folding bike differs to allweather hardcore MTBiker ).


* Iswet flag is intended for such situations, when a biker feels the overall surface wetness in the area crossed his/her "wet decision point".  If a biker never feels such point is ever reached, iswet flag is useless for him/her and he/she may stop reading. Others may find a use for it.

* The main purpose of iswet in bike context is for trekking bikes on mixed surface OSM way network, switching road priorities, if there is "wet enough outside".
* Paved-road-only bikers may find just a limited use for cobblestone/sett road cases. 
* MTB bikers riding soil/grass only trails may find little use for it, except for hiking note below. Some waterproof bikers may not feel affected by weather nor surface wet conditions, so iswet flags is definitely useless for them. 

* Iswet gets some use for urban area walking on mixed surface OSM network. For hiking on mainly grass/soil trail there is very limited use for iswet flag, like slippery grass or dolomite stones being better than muddy slides. 

* Iswet flag attempts to address temporary wet conditions by shifted set of road preferences, compared to dry conditions. Road preferences are in BRouter expressed as equivalent length of the perfect road, with proportionality constant called **costfactor**.  
      E.g. 10 km long low quality/priority way with costfactor 2.0 is taken as 20 km long perfect way with costfactor 1.0

* Iswet decreases preferences ( by various amount ) for such surfaces, that according to OSM tagging can be weather affected. Like those getting slippery ( cobblestones / setts / grass) , muddy ( ground, earth, dust) or unpleasant ( sand, fine gravel ). 

* OTOH, Iswet mildly increases preference of paved ways( but the case for cobblestones/setts ) to stay on the more convenient ( or safer in cobblestone/sett cases ( there is fix in 2.5.3 template version ) ) side. 

***

Loosely related to Iswet flag are [[MTB_factor and smallpaved_factor|MTB_factor-and-smallpaved_factor]], but they serve different purposes. They shift all-purpose behaviour of default trekking profile template. MTB_factor shifts it toward MTB or road-bike profile.  smallpaved_factor puts extra focus to being trekking profile.   Both can be combined.
