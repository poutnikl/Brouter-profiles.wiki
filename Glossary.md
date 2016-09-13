* **BRouter profile** is plain text script-like file, defining how the priority of a particular **way** segment is calculated. 

* **Costfactor(CF)** is proportionality constant for EL = CF . L,
    * where L is the physical length of the way segment.
    * EF is the equivalent length of perfect way the BRouter would take as equally good.

* **InitialCost** is a BRouter profile feature, defining one time cost of a **way** or a **node** in the **equivalent length**. It may serve for real well estimated delays, like for ferries, toll points, traffic lights. Or it may served as estimated penalty for a scenario temporary slow down, like dense network of narrow residential roads. 

* **Main road** is any way marked in OSM as highway=unclassified or better.

* **MTB_factor** is numeric parameter tilting priorities of ways with **main roads ** on one side and unpaved traks/paths on the other side.

* **OSM** = OpenStreetMap

* **smallpaved_factor** is numeric parameter decreasing priorities of ways far from being small paved road.

* **Template** is technically the BRouter profile as well, but is used instead as a base line for the profile generation. It is usually identical to the default profile. Other profiles are created by modifivcations its logical flags or numerical parameters.

* **Turncost** is the Brouter profile feature, addressing slowing down at way curves. Turncost value is the  equivalent length for the penalty for the right angle curve(including junctions/crossroads). the value is typically tens(bike) to hundreds of meters(fast roads). The penalty takes into account the curve angle. It is calculated as Turncost(angle) =Turncost * ( 2- 2*cos(angle)).  
    *Note that Turncost(90) =Turncost is valid only for really rectangular scenario, like rectangular crossroads. Gradually bending curves are usually mapped in **OSM** as a sequence of several broken roads segments. BRouter evaluates such a curve like aserie of several curves.


