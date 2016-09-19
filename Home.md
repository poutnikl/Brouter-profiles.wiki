### Welcome to the [[Poutnik's|Glossary#p]] Brouter custom profiles wiki

* The profiles are used by [[Brouter|Glossary#b]] to calculate routes for bicycles, pedestrians and experimentally cars. The bike profiles are mainly focused on trekking/travelling bikes. The foot profiles are focused mainly on hiking / mountain hiking. [[Brouter profiles collection]] gives few general comments about the profiles.

* See [[Choosing-bicycle-profile]] ( choosing car or hiking profile is more straight-forward) and the [[Guide to get the profiles|Getting-profiles]] of interest. 

* The pages [[Bicycle-Trekking-profiles]] / [[Hiking-profiles]] / [[Car-profiles]] contain more deeply commented various aspects of profile options and way how to activate them.  Some more verbose commentaries for Trekking/Hiking profiles on [[Trekking MTB Profiles legend|Trekking-MTB-Profiles---legend]] and [[Hiking profiles verbose comments|Hiking-profiles---verbose-comments]].
  
* As there was recently some confusion about used iswet flag, see the [[Iswet flag wiki page|Iswet_flag]].
* An explanation of various terms is listed in [[Glossary|glossary]].

***

* The routing / or just route generation can be done by one of the 3 ways:
    * By the Android application BRouter itself from [Google Play][1] ( just route generation )
    * By Android GPS navigation application OSMAnd, Locus and OruxMaps
        * via routing service API, that call BRouter internally.
        * via navigation along imported BRouter GPX route(track)
    * By [BRouter Web Desktop Frontend](http://brouter.de/brouter-web/) - useful for profile testing and route planning
        * Be aware if you need BRouter web to generate navigation instructions, you have to change [[turnInstructionMode|Glossary#t]].
        * You can test the profiles online on [Brouter-web frontend][2] by pasting the profile text content to bottom left paste field + pressing UPLOAD button. It then appears as Custom profile, aside of predefined ones. Notice the changelog comments at top and bottom of the profile code. 
        * You can let the Web to generate GPX file and import it to Phone application to view it on route you along it.

 
##### Profile development

* For reviewing development of my profile templates,  and/or testing of not yet published versions, or to get all generated profiles
     * see their template repositories [Trekking-Poutnik](https://github.com/poutnikl/Trekking-Poutnik) / [Hiking-Poutnik](https://github.com/poutnikl/Hiking-Poutnik) / [Car-Profile](https://github.com/poutnikl/Car-Profile)
     * and their respective wiki pages [Trekking-Poutnik wiki][3]/ [Hiking-Poutnik wiki][4] / [Car-Profile wiki][5]

[1]: https://play.google.com/store/apps/details?id=btools.routingapp&hl=en_GB
[2]: http://brouter.de/brouter-web/
[3]: https://github.com/poutnikl/Trekking-Poutnik/wiki
[4]: https://github.com/poutnikl/Hiking-Poutnik/wiki
[5]: https://github.com/poutnikl/Car-Profile/wiki
