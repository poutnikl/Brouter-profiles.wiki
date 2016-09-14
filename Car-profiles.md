### Under development
Use [Car-profile template info](https://github.com/poutnikl/Car-Profile)

***
Under construction
* **Fast** profile takes  motorways as the ideal ways, taking their real length. Length of the slower roads is considered effectively longer than the real one, and then there is evaluated shortest = fastest route.  
* **Eco** profile is based on the least estimated fuel consumption.   
* **EcoFast** profile (recommended) is a weighted average of Fast and Eco ones, balancing spent time and fuel cost. It gives 60% weight to Eco router evaluation and 40% to Fast one.
* **Short** profile choosing the shortest possible route. This is not useful for the everyday car routing. It may find a use as a technical emergency, when a car is still operational, reaching the destination at limited speed ASAP.

* There are several flag based modificators of profile behaviour:
    * **avoid_tolls** forbides a passage through paid motorways and toll points.  
    * **avoid_motorways** forbides usage motorways
    * **avoid_unpaved** forbides usage of unpaved [[ways|glossary]].
    * **road_restriction** with values 3-6 defines forbidden road to speed up long distance routing and to lower the resource consumption.

[[More ideas here|Car-profile-ideas]]