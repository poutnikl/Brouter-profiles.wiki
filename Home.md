### Welcome to the Poutnik's Brouter custom profiles wiki

* The profiles are used to calculate routes for bicycles, pedestrians and experimentally cars
* The routing is based on a subset of the OpenStreetMap community based vector maps.
* The routing / or just route generation can be done by one of the 3 ways:
    * By the Android application BRouter itself ( just route generation )
    * By Android GPS navigation application OSMAnd, Locus and OruxMaps, that call BRouter internally.
    * By [BRouter Web Desktop Frontend](http://brouter.de/brouter-web/) - useful for profile testing and route planning

* The bike profiles are mainly focused on trekking/travelling bikes. See [[Choosing bicycle profile page|Choosing-bicycle-profile]].
* The foot profiles are focused mainly on hiking / mountain hiking.  

* [[Bicycle-Trekking-profiles|Bicycle-Trekking-profiles]] / [[Hiking-profiles|Hiking-profiles]] / [[Car-profiles|Car-profiles]] wiki pages contain more deeply commented various aspects of profile options and way how to activate them. 

* [[Brouter profiles collection|Brouter profiles collection]] gives general comment about the profiles.(need updates)  

* The **BRouter profiles** repository contains just the selected set of the profiles to avoid the profile flood. All generated profiles are stored in relevant ca/bike/foot template repositories. 

* To get the profile(s), you need
      * download relevant ZIP archive BR-Bike-ProfilesMain /BR-Car-ProfilesMain / BR-Foot-ProfilesMain
      * unpack it
      * review the added legend file and related wiki pages
      * transfer chosen profiles to the Profiles2 subfolder of BRouter application data folder.
 
* You can also test the profiles online on [Brouter-web frontend](http://brouter.de/brouter-web/) by pasting their text content to bottom left paste field + pressing UPLOAD button. It then appears as Custom profile, aside of predefined ones. Notice the changelog comments at top and bottom of the profile code. You can let the Web to generate GPX file and import it to Phone application to view it on route you along it.

* For reviewing development of my profile templates,  and/or testing of not yet published versions, or to get all generated profiles
     * see their template repositories [Trekking-Poutnik](https://github.com/poutnikl/Trekking-Poutnik) / [Hiking-Poutnik](https://github.com/poutnikl/Hiking-Poutnik) / [Car-Profile](https://github.com/poutnikl/Car-Profile)
     * and their respective wiki pages [Trekking-Poutnik wiki](https://github.com/poutnikl/Trekking-Poutnik/wiki) / [Hiking-Poutnik wiki](https://github.com/poutnikl/Hiking-Poutnik/wiki) / [Car-Profile wiki](https://github.com/poutnikl/Car-Profile/wiki)

* As there was recently some confusion about used iswet flag, see the [[Iswet flag wiki page|Iswet_flag]].

* Some more verbose commentaries for Trekking/Hiking profiles  
  are on pages [[Trekking MTB Profiles legend|Trekking-MTB-Profiles---legend]] and [[Hiking profiles verbose comments|Hiking-profiles---verbose-comments]].

##### Profile development

For reviewing development of my profile templates, * and/or testing of not yet published versions,  
 see repositories [Trekking-Poutnik](https://github.com/poutnikl/Trekking-Poutnik)  / [Hiking-Poutnik](https://github.com/poutnikl/Hiking-Poutnik) / [Car-Profile](https://github.com/poutnikl/Car-Profile)

***

* Poutnik is a Czech word for ein Wanderer or a pilgrim/long range (foot) traveller)

* Brouter is a 3rd party standalone Application see on [ Google Play Store](https://play.google.com/store/apps/details?id=btools.routingapp&hl=en_GB)  
[Setting up the Android App](http://brouter.de/brouter/readme.txt)  
[Brouter KitKat survival guide](http://brouter.de/brouter/kitkat_survival_readme.txt)  
[Brouter-web service](http://brouter.de/brouter-web/) is an online brother of Brouter app, useful for
    * Online interactive route planning with viapoints and nogo areas
    * Brouter profile testing
    * GPX track preparation for Locus GPX navigation/guidance
