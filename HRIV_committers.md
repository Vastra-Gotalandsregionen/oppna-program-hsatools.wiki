




* Starthjälp för HRIV-utvecklare 
 * Spring Web Flow och Spring MVC 
 * Spring LDAP 
 * Spring Web Services 
* Lathund 

# Starthjälp för HRIV-utvecklare 

HRIV är uppbyggd efter den referensarkitekturen som är framtagen för västra götalands regionen, se [Referensarkitekturen](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Anvisningar_Utvecklingsmiljo ) för vidare läsning. HRIV använder sig av Spring framework för implementation av olika funktioner i HRIV. 

## Spring Web Flow och Spring MVC 
Eftersom HRIV följer RA så används Spring Web Flow tillsammans med facelets. Vid dem fall som vanliga Servlet hantering används, implementeras dessa med hjälp av Spring MVC och annotaions.
För mera information se [Referensarkitekturen](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Anvisningar_Utvecklingsmiljo ) och [Spring Framework](http://www.springsource.org/documentation )

## Spring LDAP 
För integration med LDAP katalogen KIV används Spring LDAP som är ett Java bibliotek som förenklar LDAP operationer, baserat på Springs JdbcTemplate. För vidare läsning se [Spring LDAP](http://www.springsource.org/ldap )

## Spring Web Services 
De webbservice implementationer som finns i HRIV är implementerade med hjälp av Spring Web Service ([Spring ws](http://static.springsource.org/spring-ws/sites/1.5/ )) och Spring MVC ([Spring Framework](http://www.springsource.org/about )). För SOAP service används Spring Web Service som följer "contract-first service" implementation. När det gäller REST service implementation används vanliga Spring MVC annotation implementation. För vidare läsning om hur de olika Spring lösningarna fungerar kan man läsa referensdokumentationen [Spring framework](http://www.springsource.org/documentation ) och  [Spring ws](http://static.springsource.org/spring-ws/sites/1.5/reference.html ) 

# Lathund 

[Referensarkitekturen](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Anvisningar_Utvecklingsmiljo ) tillhandahåller gedigna anvisningar för hur utvecklingsmiljön sätts upp.

Kortvarianten är som följer:

 1.  Skicka e-post till någon av projektägarna om att du behöver skrivrättigheter. Om dina skäl är legitima är chanserna goda att du lyckas med det.
 1.  Du behöver lite mjukvara. Se till att du har en [Subversion-klient](http://subversion.tigris.org/links.html#clients ), Java 5 eller senare, [Maven](http://maven.apache.org ) samt en hygglig utvecklingsmiljö, exempelvis [Eclipse](http://www.eclipse.org ). Din utvecklingsmiljö får gärna ha integrerat stöd för Subversion men det är även käckt att komplettera med en fristående subversion-klient.
 1.  Checka ut källkoden:<br>cd sökväg_till_källkoden && svn checkout https://oppna-program-hsatools.googlecode.com/svn/ oppna-program-hsatools --username ditt.användarnamn
 1.  Importera projekten i Eclipse med hjälp av m2eclipse-pluginet. I Eclipse: File/Import.../Maven projects, Välj "sökväg_till_källkoden/oppna-program-hsatools/HsaTools/trunk" och importera alla projekten. Voila. Utveckla, checka in dina ändringar och se till att hålla den här wikin uppdaterad. 
 1.  När Eclipse frågar efter anslutningsuppgifter till subversion ska användarnamn och lösenord som framgår via http://code.google.com/hosting/settings anges.
 1.  Importera inställningar:
   * Spara ner inställningsfilerna från projektet på Google Code:
     * https://github.com/Vastra-Gotalandsregionen/oppna-program//files/VGR_CodeFormat.xml
     * https://github.com/Vastra-Gotalandsregionen/oppna-program//files/VGR_CodeTemplates.xml
     * https://github.com/Vastra-Gotalandsregionen/oppna-program//files/VGR_CleanUp.xml
   * I Eclipse välj Window/Preferences
   * Välj Java/Code Style/Formatter och tryck på Import och importera VGR_CodeFormat.xml
   * Välj Java/Code Style/Code Templates och tryck på Import och importera VGR_CodeTemplates.xml
   * Välj Java/Code Style/Clean Up och tryck på Import och importera VGR_CleanUp.xml
 1.  Om man valt att installera Checkstyle-pluginen i Eclipse (http://eclipse-cs.sf.net/update) så måste man sätta upp sina projekt så att de kontrolleras av pluginen.
   * Gå in i Properties för projektet
   * Välj Checkstyle
   * Gå till fliken Local Check Configurations
   * Klicka på New, välj Project Relative Configuration under Type, skriv local i Name och browse:a fram till src/test/resources/checkstyle/checkstyle.xml för det projekt du konfigurerar
   * Tryck Ok och gå tillbaka till Main-fliken och välj local i drop-down:en, kryssa i Checkstyle active for this project och tryck Ok.
   * Eclipse kommer nu att vilja bygga om projektet.
   * För att se eventuella checkstyle varningar, gå till Window - Show view - Other - Checkstyle - Checkstyle violations
   * Välj local

Vid incheckningar, skriv lämpliga incheckningskommentarer och hänvisa om möjligt till det ärende som det gäller genom att skriva "issue X". På detta sätt får Google Code en möjlighet att länka ihop en revision av källkoden med ett ärende. Mer info i !GoogleCode-hjälpen: https://github.com/Vastra-Gotalandsregionen/support/wiki/IssueTracker#Integration_with_version_control
