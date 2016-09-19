* Marked routes ( hiking or cycle routes ) are publicly suggested routes, marked so in maps and in terrain by various signs. Do not confuse it with a cycleway, what is a physical structure, while a route is not.

* The standard Trekking profile evaluates cycleroutes as always having [[costfactor|glossary]] CF = 1. Additionally, it sets [[turncost|glossary]] penalty to zero. Not marked [[ways|glossary]] have an additional CF penalty. This approach has 2 drawbacks:
   * Even a marked route on a very bad way is always considered better than any not marked but otherwise a perfect way.
   * All marked routes are considered equally good, regardless of conditions.

* My bicycle profiles manage that differently, as they do not use CF=1 nor turncost = 0 approach for marked routes.
    * There are 2 related numerical parameters:    
`assign   cycleroutes_pref       0.2 # costfactor penalty for not being cycleroute`  
`assign   routelevel             2   # default =2, 1-icn only, 2 +ncn, 3 +rcn, 4 all`

* Costfactor for non cycleroutes is then calculated as  
` Costfactor * ( 1 + cycleroute_pref ) - cycleroute_pref * ( 1- cycleroute_pref )  `

* Similarly,  Costfactor for long distance cycleroutes is calculated as  
`max(1, Costfactor * ( 1 - cycleroute_pref ) + cycleroute_pref * ( 1- cycleroute_pref )  )`

* Local cycleroutes have costfactor independent on cycleroute_pref parameter.

* There are 3 types of the cycleroutes, regarding cycleroute_pref parameters.   

cycleroute_pref value|Comment
---|---
Cycleroute_pref 0.0|Used for -ICR profiles ( ignore cycleroutes, supposing no cycleroutes exist)
Cycleroute_pref 0.2|Default value for bike profiles, with mild cycleroute preference.
Cycleroute_pref 0.6|Used for -FCR profiles ( follow cycleroutes), trying to stick to cycle routes

* Below is the chart, how depends relative change of the way preference on cycleroute_pref parameter and original costfactor.

[![Cycleroute_pref.png](https://s20.postimg.org/4z8onghbh/Cycleroute_pref.png)](https://postimg.org/image/qlnp4hfvt/)

( to be continued ... )


