




* Starthj?lp f?r HRIV-utvecklare 
 * Spring Web Flow och Spring MVC 
 * Spring LDAP 
 * Spring Web Services 
* Lathund 

# Starthj?lp f?r HRIV-utvecklare 

HRIV ?r uppbyggd efter den referensarkitekturen som ?r framtagen f?r v?stra g?talands regionen, se [Referensarkitekturen](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Anvisningar_Utvecklingsmiljo ) f?r vidare l?sning. HRIV anv?nder sig av Spring framework f?r implementation av olika funktioner i HRIV. 

## Spring Web Flow och Spring MVC 
Eftersom HRIV f?ljer RA s? anv?nds Spring Web Flow tillsammans med facelets. Vid dem fall som vanliga Servlet hantering anv?nds, implementeras dessa med hj?lp av Spring MVC och annotaions.
F?r mera information se [Referensarkitekturen](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Anvisningar_Utvecklingsmiljo ) och [Spring Framework](http://www.springsource.org/documentation )

## Spring LDAP 
F?r integration med LDAP katalogen KIV anv?nds Spring LDAP som ?r ett Java bibliotek som f?renklar LDAP operationer, baserat p? Springs JdbcTemplate. F?r vidare l?sning se [Spring LDAP](http://www.springsource.org/ldap )

## Spring Web Services 
De webbservice implementationer som finns i HRIV ?r implementerade med hj?lp av Spring Web Service ([Spring ws](http://static.springsource.org/spring-ws/sites/1.5/ )) och Spring MVC ([Spring Framework](http://www.springsource.org/about )). F?r SOAP service anv?nds Spring Web Service som f?ljer "contract-first service" implementation. N?r det g?ller REST service implementation anv?nds vanliga Spring MVC annotation implementation. F?r vidare l?sning om hur de olika Spring l?sningarna fungerar kan man l?sa referensdokumentationen [Spring framework](http://www.springsource.org/documentation ) och  [Spring ws](http://static.springsource.org/spring-ws/sites/1.5/reference.html ) 

# Lathund 

[Referensarkitekturen](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Anvisningar_Utvecklingsmiljo ) tillhandah?ller gedigna anvisningar f?r hur utvecklingsmilj?n s?tts upp.

Kortvarianten ?r som f?ljer:

 1.  Skicka e-post till n?gon av projekt?garna om att du beh?ver skrivr?ttigheter. Om dina sk?l ?r legitima ?r chanserna goda att du lyckas med det.
 1.  Du beh?ver lite mjukvara. Se till att du har en [Subversion-klient](http://subversion.tigris.org/links.html#clients ), Java 5 eller senare, [Maven](http://maven.apache.org ) samt en hygglig utvecklingsmilj?, exempelvis [Eclipse](http://www.eclipse.org ). Din utvecklingsmilj? f?r g?rna ha integrerat st?d f?r Subversion men det ?r ?ven k?ckt att komplettera med en frist?ende subversion-klient.
 1.  Checka ut k?llkoden:<br>cd s?kv?g_till_k?llkoden && svn checkout https://oppna-program-hsatools.googlecode.com/svn/ oppna-program-hsatools --username ditt.anv?ndarnamn
 1.  Importera projekten i Eclipse med hj?lp av m2eclipse-pluginet. I Eclipse: File/Import.../Maven projects, V?lj "s?kv?g_till_k?llkoden/oppna-program-hsatools/HsaTools/trunk" och importera alla projekten. Voila. Utveckla, checka in dina ?ndringar och se till att h?lla den h?r wikin uppdaterad. 
 1.  N?r Eclipse fr?gar efter anslutningsuppgifter till subversion ska anv?ndarnamn och l?senord som framg?r via http://code.google.com/hosting/settings anges.
 1.  Importera inst?llningar:
   * Spara ner inst?llningsfilerna fr?n projektet p? Google Code:
     * https://github.com/Vastra-Gotalandsregionen/oppna-program//files/VGR_CodeFormat.xml
     * https://github.com/Vastra-Gotalandsregionen/oppna-program//files/VGR_CodeTemplates.xml
     * https://github.com/Vastra-Gotalandsregionen/oppna-program//files/VGR_CleanUp.xml
   * I Eclipse v?lj Window/Preferences
   * V?lj Java/Code Style/Formatter och tryck p? Import och importera VGR_CodeFormat.xml
   * V?lj Java/Code Style/Code Templates och tryck p? Import och importera VGR_CodeTemplates.xml
   * V?lj Java/Code Style/Clean Up och tryck p? Import och importera VGR_CleanUp.xml
 1.  Om man valt att installera Checkstyle-pluginen i Eclipse (http://eclipse-cs.sf.net/update) s? m?ste man s?tta upp sina projekt s? att de kontrolleras av pluginen.
   * G? in i Properties f?r projektet
   * V?lj Checkstyle
   * G? till fliken Local Check Configurations
   * Klicka p? New, v?lj Project Relative Configuration under Type, skriv local i Name och browse:a fram till src/test/resources/checkstyle/checkstyle.xml f?r det projekt du konfigurerar
   * Tryck Ok och g? tillbaka till Main-fliken och v?lj local i drop-down:en, kryssa i Checkstyle active for this project och tryck Ok.
   * Eclipse kommer nu att vilja bygga om projektet.
   * F?r att se eventuella checkstyle varningar, g? till Window - Show view - Other - Checkstyle - Checkstyle violations
   * V?lj local

Vid incheckningar, skriv l?mpliga incheckningskommentarer och h?nvisa om m?jligt till det ?rende som det g?ller genom att skriva "issue X". P? detta s?tt f?r Google Code en m?jlighet att l?nka ihop en revision av k?llkoden med ett ?rende. Mer info i !GoogleCode-hj?lpen: https://github.com/Vastra-Gotalandsregionen/support/wiki/IssueTracker#Integration_with_version_control