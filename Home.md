### Welcome to the [[Poutnik's|Glossary]] Brouter custom profiles wiki

* The profiles are used by [[Brouter|Glossary]] to calculate routes for bicycles, pedestrians and experimentally cars. [[Brouter profiles collection|Brouter profiles collection]] gives few general comments about the profiles.

* The bike profiles are mainly focused on trekking/travelling bikes. See [[Choosing bicycle profile|Choosing-bicycle-profile]]. The foot profiles are focused mainly on hiking / mountain hiking. [[Bicycle-Trekking-profiles|Bicycle-Trekking-profiles]] / [[Hiking-profiles|Hiking-profiles]] / [[Car-profiles|Car-profiles]] wiki pages contain more deeply commented various aspects of profile options and way how to activate them. 

* Here is the [[Guide to get the profiles|Getting-profiles]] of interest.
 
* As there was recently some confusion about used iswet flag, see the [[Iswet flag wiki page|Iswet_flag]].
* An explanation of various terms is listed in [[Glossary|glossary]].
* Some more verbose commentaries for Trekking/Hiking profiles  are on pages [[Trekking MTB Profiles legend|Trekking-MTB-Profiles---legend]] and [[Hiking profiles verbose comments|Hiking-profiles---verbose-comments]].

***

* The routing / or just route generation can be done by one of the 3 ways:
    * By the Android application BRouter itself from [Google Play](https://play.google.com/store/apps/details?id=btools.routingapp&hl=en_GB) ( just route generation )
    * By Android GPS navigation application OSMAnd, Locus and OruxMaps, that call BRouter internally via routing service API.
    * By [BRouter Web Desktop Frontend](http://brouter.de/brouter-web/) - useful for profile testing and route planning
        * Be aware that when testing my profiles as they are, the Brouter web WILL NOT not generate navigation instructions. As the parameter turnInstructionMode = 1 ( auto-choose as default), intended for Android OSMAnd vs Locus detections. To generate navigation instructions for the target application, set turnInstructionMode to 2(locus-style) or 3(osmand-style)

* You can test the profiles online on [Brouter-web frontend](http://brouter.de/brouter-web/) by pasting their text content to bottom left paste field + pressing UPLOAD button. It then appears as Custom profile, aside of predefined ones. Notice the changelog comments at top and bottom of the profile code. You can let the Web to generate GPX file and import it to Phone application to view it on route you along it.

##### Profile development

* For reviewing development of my profile templates,  and/or testing of not yet published versions, or to get all generated profiles
     * see their template repositories [Trekking-Poutnik](https://github.com/poutnikl/Trekking-Poutnik) / [Hiking-Poutnik](https://github.com/poutnikl/Hiking-Poutnik) / [Car-Profile](https://github.com/poutnikl/Car-Profile)
     * and their respective wiki pages [Trekking-Poutnik wiki](https://github.com/poutnikl/Trekking-Poutnik/wiki) / [Hiking-Poutnik wiki](https://github.com/poutnikl/Hiking-Poutnik/wiki) / [Car-Profile wiki](https://github.com/poutnikl/Car-Profile/wiki)




