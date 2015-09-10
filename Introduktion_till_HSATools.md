

#Inneh?ll

*Inneh?ll
*Introduktion
*System?versikt
*S?k i KIV (SIK)
*Hitta r?tt i v?rden (HRIV)
*Integration Service (!IntSvc)
*Integration med andra system
 *V?rdvalstj?nsten
 *Mina v?rdkontakter
 *Tillg?nglighetsdatabasen
 *Eniros karttj?nst
 *Eniros katalogtj?nst
*Konfiguration
 *search-composite-svc-connection.properties
 *sik-composite-webcomp.properties
 *hriv-composite-webcomp.properties
  *Tillg?nglighetsdatabasen
* denna kommer att fyllas p? med det valda spr?ket samt &facilityId
  *Mina v?rdkontakter
*<enhetens hsa identity>&guid
*S?tta upp sin lokala utvecklingsmilj?
*Deployment / Release

#Introduktion
HSATools ?r en familj av applikationer som alla presenterar information fr?n en HSA-datak?lla (se http://www.carelink.se/tjanster/hsa/ f?r information om HSA).

Applikationerna i familjen ?r S?k i KIV (SIK), Hitta r?tt i v?rden (HRIV) och Integration Service (!IntSvc). Se information nedan om vad varje applikation tillhandah?ller f?r funktionalitet.

HSATools ?r implementerat som JavaEE-applikationer och kan k?ras p? allt fr?n Tomcat eller Jetty till IBM !WebSphere.

#System?versikt
![](https://github.com/Vastra-Gotalandsregionen/oppna-program-hsatools/wiki/bilder/HsaTools/Systemoversikt.png)

#S?k i KIV (SIK)
S?k i KIV ?r en intran?t-applikation som g?r det m?jligt att s?ka och presentera information om enheter och personer ifr?n HSA-datak?llan.

Katalog i V?st (KIV) ?r V?stra G?talandsregionens HSA-datak?lla. Det ?r en LDAP-katalog men den har dessutom ett webservice-gr?nssnitt (SOAP).

#Hitta r?tt i v?rden (HRIV)
Hitta r?tt i v?rden ?r en publik webapplikation som ger anv?ndarna m?jlighet att s?ka och presentera information om v?rdenheter inom V?stra G?talandsregionen.

Informationen som presenteras f?r?dlas i vissa fall med information fr?n andra system (se Integration med andra system nedan).

#Integration Service (!IntSvc)
Integration Service tillhandah?ller i dagsl?get:
  * Webservice (SOAP) f?r att h?mta enhetsdetaljer. Anv?nds fr?n EPI-server f?r att f?r?dla information om enheter p? bland annat Sahlgrenska.
  * REST-service f?r att h?mta namn-information f?r ett givet vgrId (anv?ndarnamn inom V?stra G?talandsregionen). Denna anv?nds i dagsl?get av indexeringen till s?kmotorn som anv?nds av V?stra G?talandsregionen.
  * Export-tj?nst f?r kataloginformation till Eniro. Startas med hj?lp av en Quarz-timer en g?ng per dygn.

#Integration med andra system
HSATools integrerar med flera andra system f?r att kunna tillhandah?lla ytterligare tj?nster till anv?ndarna eller skicka information till andra system.

##V?rdvalstj?nsten
Med hj?lp av integrationen med externa tj?nsten v?rdval kan medborgare i V?stra G?talandsregionen sj?lv lista sig till en vald v?rdcentral p? n?tet.

Tj?nsten kan bara anv?ndas om man har e-legitimation, eftersom det kr?vs att man kan logga in p? en s?ker sida med hj?lp av sin e-legitimation. 

D?r kan anv?ndaren sedan lista sig till den v?rdcentral som han/hon har s?kt upp p? HRIV sidan.

Fl?det n?r en anv?ndare vill byta v?rdcentral ser ut s?h?r:
  * Anv?ndaren klickar p? V?lj/byt till denna v?rdcentral p? en enhets kontaktkort
  * Anv?ndaren skickas till en sida som ?r skyddad av WebSEAL som hanterar inloggning via e-legitimation
  * Efter lyckad inloggning h?mtas anv?ndarens namn fr?n en LDAP-katalog med hj?lp av anv?ndarens personnummer
  * Anv?ndarens aktuella v?rdval h?mtas fr?n v?rdvalssystemet med hj?lp av metoden getVardval
  * En sida visas d?r anv?ndarens aktuella v?rdval presenteras och han/hon ombeds konfirmera det ?nskade nya v?rdvalet
  * N?r anv?ndaren konfirmerar sitt val skickas registreringstexten till Signicats signeringstj?nst via metoden registerDocument
  * Anv?ndaren skickas till Signicats signeringssida tillsammans med en targetUrl dit anv?ndaren styrs efter signeringen
  * Efter lyckad signering anropas metoden setVardval i v?rdvalssystemet med den valda enheten samt signeringsresultatet
  * En sida med information om ny aktuell registrering visas

Den drivande java-klassen h?r ?r: https://github.com/Vastra-Gotalandsregionen//oppna-program-hsatools/source/browse/HsaTools/trunk/HRIV/composites/webcomp/src/main/java/se/vgregion/kivtools/hriv/presentation/RegisterOnUnitController.java

##Mina v?rdkontakter
Mina v?rdkontakter ?r en extern e-tj?nst f?r att kommunicera med vald v?rdenhet. Med e-tj?nsten Mina v?rdkontakter (http://www.minavardkontakter.se) kan du till exempel best?lla tid, av- och omboka tid, f?rnya recept eller be mottagningen kontakta dig.

Varje mottagning best?mmer vilka ?renden man kan utf?ra hos dem.

I Hitta r?tt i v?rden visas en l?nk till Mina v?rdkontakter ifall v?rdenheten finns d?r.

I !UnitDetails-webservicen i Integration Service samt i den interna sitemap:en i SIK visas vilka ?rendetyper som ?r aktuella f?r enheten.

##Tillg?nglighetsdatabasen
Tillg?nglighetsdatabasen ?r en extern tj?nst som en v?rdenhet kan vara kopplad till. Tj?nsten visar tillg?nglighetsinformation f?r den valda v?rdenheten. Tj?nsten ?r en REST-tj?nst och best?r av tv? anrop.

F?r att h?mta v?rdenhetens unika id (TDBId) i Tillg?nglighetsdatabasen anv?nds anropet http://tdb.episerverhotell.net/webservices/tdbdataservice.asmx/GetTDBId tillsammans med parametern HSAId inneh?llande v?rdenhetens "hsa identity".

F?r att h?mta tillg?nglighetsinformation f?r v?rdenheten anv?nds anropet http://tdb.episerverhotell.net/webservices/tdbdataservice.asmx/GetFacility tillsammans med parametern langId som ?r siffra f?r vilket spr?k informationen skall visas f?r och parametern facilityId som ?r v?rdenhetens unika id (TDBId) i Tillg?nglighetsdatabasen.

Informationen fr?n det andra anropet presenteras sedan p? Hitta r?tt i v?rden (bilderna p? sidan h?mtas direkt fr?n Tillg?nglighetsdatabasen via vanliga HTTP-anrop).

##Eniros karttj?nst
F?r att kunna visa vald v?rdenhet p? karta f?r anv?ndaren anv?nds Eniros kartfunktion.

##Eniros katalogtj?nst
Integration Service exporterar dagligen information om v?rdenheter till Eniro f?r att p? s? s?tt f?da Eniros Kommun och Landstings-del i katalogerna. Exporten sker i form av en XML-fil som laddas upp p? Eniros FTP-server.

#Konfiguration
Konfigurationen f?r applikationerna finns i n?gra stycken filer.
##search-composite-svc-connection.properties
Detta ?r en generell fill som anv?nds av alla applikationer i familjen. Den hittas i modulen !HsaTools-Search-composite-svc under src/main/resources/se/vgregion/kivtools/search/svc/impl/kiv/ldap och inneh?ller information som beh?vs f?r att koppla upp mot HSA-datak?llen.

Om HSA-datak?llan ?r en LDAP-katalog anv?nds f?ljande:
||hsatools.search.svc.ldap.ldaphost||server:port||
||hsatools.search.svc.ldap.logindn||DN f?r inloggning||
||hsatools.search.svc.ldap.password||l?sen f?r ovanst?ende DN||
||hsatools.search.svc.ldap.maxConn||max antal samtidiga kopplingar till datak?llan||
||hsatools.search.svc.ldap.base||s?k-bas f?r LDAP-katalogen||

Om HSA-datak?llan ?r en KIV-webservice anv?nds f?ljande:
||hsatools.search.svc.kivws.username||anv?ndarnamn||
||hsatools.search.svc.kivws.password||l?sen||

##sik-composite-webcomp.properties
Denna filen anv?nds av S?k i KIV. Den hittas i modulen !HsaTools-Search-composite-webcomp under src/main/resources/resources/settings/vgr och inneh?ller information om tracking-koder f?r ?page-tracking" samt var vissa inkluderade sidor i applikationen hittas.

##hriv-composite-webcomp.properties
Denna filen anv?nds av Hitta r?tt i v?rden. Den hittas i modulen !HsaTools-HRIV-composite-webcomp under src/main/resources/se/vgregion/kivtools/hriv/presentation/kiv och inneh?ller bland annat inst?llningar f?r integrationerna mot Tillg?nglighetsdatabasen och Mina v?rdkontakter, tracking-koder f?r ?page-tracking" samt var vissa inkluderade sidor i applikationen hittas.
###Tillg?nglighetsdatabasen
||hsatools.hriv.webcomp.useAccessibilityDatabaseIntegration||true/false||
||hsatools.hriv.webcomp.accessibilityDatabaseIntegrationGetIdUrl||grund-URL f?r att hitta TDBId f?r en v?rdenhet t.ex. http://tdb.episerverhotell.net/webservices/tdbdataservice.asmx/GetTDBId?HSAId= denna kommer sedan att fyllas p? med den valda v?rdenhetens hsa identity||
||hsatools.hriv.webcomp.accessibilityDatabaseIntegrationGetInfoUrl||grund-URL f?r att h?mta tillg?nglighetsinformation f?r en given enhet och ett givet spr?k t.ex. http://tdb.episerverhotell.net/webservices/tdbdataservice.asmx/GetFacility?langId# denna kommer att fyllas p? med det valda spr?ket samt &facilityId och det tidigare h?mtade TDBId't||

###Mina v?rdkontakter
||hsatools.hriv.webcomp.useMvk||true/false||
||hsatools.hriv.webcomp.mvkGuid||GUID f?r anropande applikation||
||hsatools.hriv.webcomp.mvkUrlBeforeHsaidAndGuidParams||grund-URL f?r att h?mta information om vilka ?rendetyper som ?r tillg?ngliga f?r den valda v?rdenheten https://kontakt.vardguiden.se/vg/veconfig.nsf/dispveInfo?readform denna kommer sedan att fyllas p? med &hsaid#<enhetens hsa identity>&guid<GUID fr?n konfiguration>||
||hsatools.hriv.webcomp.mvkLoginUrl||Adress f?r att logga in mot Mina v?rdkontakter. Detta ?r den adress som l?nkas till fr?n v?rdenhetens kontaktkort. T.ex. https://kontakt.vardguiden.se/vg/ilogin.nsf/?Login||

#S?tta upp sin lokala utvecklingsmilj?
Se https://github.com/Vastra-Gotalandsregionen/oppna-program-hsatools/wiki/HRIV_committers

#Deployment / Release
F?r drifts?ttning, se https://github.com/Vastra-Gotalandsregionen/oppna-program-hsatools/wiki/Driftsattning_HRIV
F?r release, se https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Bygganvisningar_Oppna_Program