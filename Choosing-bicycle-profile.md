First note, not all available bicycle profiles are present in Brouter-profiles collection, to prevent profile flood.
Most of them are stored in Bicycle template repository only.

* I suggest in first step to choose from this main serie of profiles, depending on the ride purpose.

     `FastBike*) - Trekking-Fast - Trekking-Dry or Trekking*)  - Trekking-MTB-Medium - MTB-light**) - MTB**) `

      \*) - standard BRouter profiles  
       **) - MTB profiles from MTBikers (Zossebart) are probably better

* If you feel there is [[too wet around|Iswet_flag]], deserving a second thought about road priorities,  
choose the profile with affix `-wet` , that shifts preferences toward more pleasant surfaces.

* If you are (not) interested in marked cycleroutes, there is a serie  
`Trekking-ICR*)-Dry Trekking-Dry Trekking-FCR**)`

     \*)  `ICR `= Ignore CycleRoutes, analogy to   `ignore_cycleroutes` flag of Trekking profile  
     **) `FCR `= Follow CycleRoutes, analogy to `stick_to_cycleroutes` flag of Trekking profile

* The marked cycle routes in context of OpenStreetMaps (OSM) are categorized to 4 classes.   
Local routes(LCR) / Regional routes(RCR) / National route (NCR) and international router ( ICR). By default, 
LCR+RCR have lower priorities then long distance cycleroutes(NCR+ICR). If you want to set for all marked routes the full priority of long distance routes, choose the profile with `-CRSame`.

* If you want to put extra preference for small paved roads e.g. for a group bike travelling, 
you may want to try `Trekking-SmallRoads`

* If you are not satisfied with available set of profiles, review this GitHub wiki and inside profile comments,
as various flags can be set manually in the profile, similarly as various numeric parameters.
See especially the pages about [[MTB and smallpaved factors|MTB_factor-and-smallpaved_factor]]
