



# Inledning 

HRIV kan anpassas s? att den kan anslutas till olika datak?llor genom att  [ implementera ]  ( implementera ) (Sokkomponenten_HsaTools_Search_composite_svc) ett [interface](https://github.com/Vastra-Gotalandsregionen//oppna-program-hsatools/source/browse/HsaTools/trunk/Search/composites/svc/src/main/java/se/vgregion/kivtools/search/svc/SearchService.java ). De tv? befintliga implementationerna ansluter till LDAP-kataloger. Den ena, som ansluter till Hallandskatalogen (HAK), f?ljer HSA-standarden v?l. Det ?r l?mpligt att utg? ifr?n [denna implementation](https://github.com/Vastra-Gotalandsregionen//oppna-program-hsatools/source/browse/#svn/HsaTools/trunk/Search/composites/svc/src/main/java/se/vgregion/kivtools/search/svc/impl/hak ) f?r att anpassa HRIV till andra LDAP-kataloger som bygger p? HSA-standarden.

# Arkitekturen i HRIV 

Ambitionen under utveckling av HRIV har varit att f?lja [referensarkitekturen](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Introduktion_till_RA ). HRIV tillh?r samma system som S?k i Katalog (SIK), HsaTools, men ?r en egen [verksamhetskomponent](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Anvisningar_Beroenden_Mellan_Komponenter ).

HRIV presenterar data fr?n HSA-katalogen annorlunda ?n SIK men f?ds p? data p? samma s?tt varf?r HsaTools-Search-composite-svc kan ?teranv?ndas.

I praktiken utg?rs HRIV av tre enheter som kan utg?ra tre projekt i utvecklingsmilj?n [Eclipse](http://www.eclipse.org/home/categories/index.php?category=enterprise ): HsaTools-HRIV-app, HsaTools-HRIV-composite-webcomp och HsaTools-HRIV-module-web.

Det mesta arbetet sker i HsaTools-HRIV-composite-webcomp, som inneh?ller det som ska vara gemensamt f?r alla moduler, samt i modulen HsaTools-HRIV-module-web, den hittills enda modulen, som beskriver webbgr?nssnittet.

HsaTools-HRIV-app anv?nds f?r att skapa en EAR-fil.

?versiktsbild med exempel fr?n V?stra G?taland:<br>
![](https://github.com/Vastra-Gotalandsregionen/oppna-program-hsatools/wiki/bilder/HsaTools/HRIV/hriv_high_level_graph.png)
<br> 
?versiktsbild f?r tj?nster som anv?ndas i HRIV:<br>
![](https://github.com/Vastra-Gotalandsregionen/oppna-program-hsatools/wiki/bilder/HsaTools/HRIV/HRIV_services.png)

Beskrivning av de olika tj?nsterna:<br>

<b>1.</b>
Tillg?nglighetsdatabasen ?r en extern tj?nst som en v?rdenhet kan vara kopplad till. Tj?nsten visar tillg?nglighetsinformation f?r den valda v?rdenheten. Tj?nsten ?r av typen REST service och best?r av tv? anrop. 
F?r att h?mta v?rdenehetens unika id i tillg?nglighetsdatabasen anv?nds anropet
http://tdb.episerverhotell.net/webservices/tdbdataservice.asmx/GetTDBId tillsammans med parametern HSAId inneh?llande v?rdenhetens "hsa identity".

F?r att h?mta tillg?nglighetsinformation f?r v?rdenheten anv?nds anropet
http://tdb.episerverhotell.net/webservices/tdbdataservice.asmx/GetFacility tillsammans med parametern langId som ?r siffra f?r vilket spr?k informationen skall visas f?r. Och parametern facilityId som ?r v?rdenhetens unika id i tillg?nglighetsdatabasen. 

<b>2.</b>
Mina v?rdkontakter ?r en extern e-tj?nst f?r att kommunicera med vald v?rdenhet. 
Med e-tj?nsten Mina v?rdkontakter (www.minavardkontakter.se) kan du till exempel best?lla tid, av- och omboka tid, f?rnya recept eller be mottagningen kontakta dig. Varje mottagning best?mmer vilka ?renden man kan utf?ra hos dem. 

<b>3.</b>
V?rdval ?r en tj?nst som tillhandah?lls av VGR och m?jligg?r f?r medborgare i V?stra G?taland att lista sig p? en vald v?rdcentral. Tj?nsten kr?ver att anv?ndaren har e-legitimation f?r att kunna anv?nda sig av tj?nsten. Tj?nsten v?rdval best?r av en SOAP webservice mot VGR som registrerar anv?ndarens v?rdval. V?rdaval tj?nsten anv?nder ?ven sig av en autentiserings service som tillhandah?ls av Signicat (http://www.signicat.com). 


L?s om [s?kkomponentanpassningar](https://github.com/Vastra-Gotalandsregionen/oppna-program-hsatools/wiki/Sokkomponenten_HsaTools_Search_composite_svc ) f?r en introduktion av de anpassningar som kan g?ras i HRIV.