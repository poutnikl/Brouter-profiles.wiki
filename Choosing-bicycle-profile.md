* I suggest in first step to choose from this **main serie of profiles**, depending on the ride purpose.

     `FastBike*) - Trekking-Fast - Trekking-Dry or Trekking*)  - Trekking-MTB-Medium - MTB-light**) - MTB**) `

      \*) - standard BRouter profiles  
       **) - MTB profiles from MTBikers (Zossebart) are probably better

* If you feel there are [[wet conditions around|Iswet_flag]], deserving a second thought about road priorities,  
choose the profile with affix `-wet` , that shifts preferences toward more pleasant surfaces.

* If you are (not) interested in marked cycleroutes, there is a serie  
`Trekking-ICR*)-Dry Trekking-Dry Trekking-FCR**)`

     \*)  `ICR `= Ignore CycleRoutes, analogy to   `ignore_cycleroutes` flag of Trekking profile  
     **) `FCR `= Follow CycleRoutes, analogy to `stick_to_cycleroutes` flag of Trekking profile

* The marked cycle routes in context of OpenStreetMaps (OSM) are categorized to 4 classes.  For the purpose of my profiles, I divide them by default into 
    * Local group(LG)           Local routes(LCR) / Regional routes(RCR)
    * Long distance group(LD)   National route (NCR) / International routes ( ICR). 
    * By default, LG has lower priorities then LD, beingf somewhere between LD and not marked ways.
    * If you want LG to have the same priority as LD, choose profiles with `-CRSame`.

* If you want to put extra preference for small paved roads e.g. for a group bike travelling, 
you may want to try profiles with `-SmallRoads` affix.

* Complete set of generated profiles is stored in [Bicycle template repository](https://github.com/poutnikl/Trekking-Poutnik) only, but beware of eventually being overwhelmed.

* If you are not satisfied with available of profiles, review this GitHub wiki and inside profile comments,
as various flags can be set manually in the profile, similarly as various numeric parameters.
See especially the pages about [[MTB and smallpaved factors|MTB_factor-and-smallpaved_factor]]

* Only the major bicycle profiles variants are present in [Brouter-profiles](https://github.com/poutnikl/Brouter-profiles) repository to prevent profile flood/confusion.   
All profiles are in the [Bicycle trekking template repository](https://github.com/poutnikl/Trekking-Poutnik).

* See [[Getting profiles|Getting-profiles]] Procedure .