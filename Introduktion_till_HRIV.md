




* Introduktion 
* Starthj?lp f?r HRIV-utvecklare 
* Ramverk och Arkitekturbeskrivning 
* Webbservice i HRIV 
* Externa tj?nster och funktioner i HRIV 
 * Katalog i v?st 
 * Mina v?rdkontakter 
 * Tillg?nglighetsdatabasen 
 * Google Maps 

# Introduktion 
Hitta-r?tt-i-v?rden ?r en Java EE-webbapplikation vars syfte ?r att g?ra det m?jligt att presentera v?rdrelaterad information fr?n en [HSA](http://www.carelink.se/tjanster/hsa/ )-kompatibel datak?lla (l?s: LDAPv3-katalog). HRIV delar viss funktionalitet med applikationen S?k-i-Katalog som har samma gr?nssnitt mot datak?llan.

Dokumentationen kring HRIV ?r t?nkt att beskriva dess uppbyggnad och b?r g?ra det enklare att underh?lla och vidareutveckla applikationen.

# Starthj?lp f?r HRIV-utvecklare 
F?r att enklare komma ig?ng med HRIV projektet b?r man l?sa wiki sidan  [ HRIV_committers ]  ( HRIV_committers ) 

# Ramverk och Arkitekturbeskrivning 
F?r att b?ttre f?rst? ramverk och arkitektur som HRIV anv?nder sig av kan man l?sa  [ Ramverk_i_HRIV ]  ( Ramverk_i_HRIV )  och   [ Arkitekturen_i_HRIV ]  ( Arkitekturen_i_HRIV ) 

# Webbservice i HRIV 
I HRIV finns tv? webservice tj?nster som m?jligg?r h?mtning av Personinformation och Enhetsinformation. B?da webbservicarna ligger under paketet HsaTools-HRIV-module-intsvc.
Personinformation webbservicen ?r av typen REST och m?jlig g?r s?kning av personinformation i KIV se  [ PersonalRecordService ]  ( PersonalRecordService )  f?r mer information.

Enhetsinformation webservicen ?r av typen SOAP och m?jligg?r h?mtning av enhetsinformation med hj?lp av hsa identity. se [Unit webservice](https://github.com/Vastra-Gotalandsregionen/oppna-program-hsatools//files/UnitDetails%20webservice.pdf ) f?r mer information.

B?da tj?nsterna ?r implementerade med hj?lp av Spring webservice [Spring ws](http://static.springsource.org/spring-ws/sites/1.5/ )

# Externa tj?nster och funktioner i HRIV 

## Katalog i v?st 
Katalog i v?st, f?rkortad till KIV, ?r en LDAP katalog som inneh?ller bland annat alla v?rdenheter som finns i v?stra g?talands regionen. HRIV anv?nder sig av KIV f?r att h?mta ut information  om en v?rdenhet som presenteras p? sidan.

== V?rdval tj?nsten ===
Med hj?lp av integrationen med externa tj?nsten v?rdval kan medborgare i v?stra g?taland sj?lv lista sig till en vald v?rdcentral p? n?tet. Tj?nsten kan bara anv?ndas om man har e-legitimation, eftersom det kr?vs att man kan logga in p? en s?ker sida med hj?lp av sitt e-legitimation. D?r kan anv?ndaren sedan lista sig till den v?rdcentral som man har s?kt upp p? HRIV sidan. F?r mer information se  [ Arkitekturen_i_HRIV ]  ( Arkitekturen_i_HRIV ) 

## Mina v?rdkontakter 
Med tj?nsten Mina v?rdkontakter har en anv?ndare m?jligheten att p? n?tet att utf?ra vissa tj?nster som till exempel best?lla tid, av- och omboka tid, f?rnya recept eller be mottagningen kontakta dig. ?ven denna tj?nst kr?ver att man har ett e-legitimation. F?r mer information se  [ Arkitekturen_i_HRIV ]  ( Arkitekturen_i_HRIV ) 

## Tillg?nglighetsdatabasen 
Med hj?lp av integration av den externa tj?nsten Tillg?nglighetsdatabasen i HRIV kan funktionshindrade person f? information som kan hj?lpa en vid ett bes?k till vald v?rdcentral. F?r mer information se  [ Arkitekturen_i_HRIV ]  ( Arkitekturen_i_HRIV ) 

## Google Maps 
F?r att kunna visa vald v?rdenhet p? karta f?r anv?ndaren anv?nds integration av tj?nsten Google map. F?r vidare l?sning se [Google Maps](http://code.google.com/intl/sv-SE/apis/maps/index.html )