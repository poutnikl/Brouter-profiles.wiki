* Marked routes ( hiking or cycle routes ) are publicly suggested routes, marked so in maps and in terrain by various signs. Do not confuse it with cycleway, what is a physical structure. the routes are not.

* The standard Trekking profile evaluates cycleroutes as always having [[costfactor|glossary]] CF = 1. Additionally, it sets [[turncost|glossary]] penalty to zero. Not marked [[ways|glossary]] have an additional CF penalty. This approach has 2 drawbacks:
   * Even a marked route on a very bad way is always considered better than any not marked but otherwise a perfect way.
   * All marked routes are considered equally good, regardless of conditions.

* My bicycle profiles manage that differently, as they do not use CF=0 nor turncost = 0 approach.
    * There are 2 related numerical parameters:    
`assign   cycleroutes_pref       0.2 # costfactor penalty for not being cycleroute`  
`assign   routelevel             2   # default =2, 1-icn only, 2 +ncn, 3 +rcn, 4 all`

    * Additionally, there are 2 internal computed parameters  
`assign    network_coef           add 1.0 ( multiply -1.0 cycleroutes_pref )  # 1 - cycleroutes_pref`  
`assign    no_network_coef        add 1.0 cycleroutes_pref                    # 1 + cycleroutes_pref`

[![Cycleroute_pref.png](https://s20.postimg.org/4z8onghbh/Cycleroute_pref.png)](https://postimg.org/image/qlnp4hfvt/)


( to be continued ... )


