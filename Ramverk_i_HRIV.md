



# Ramverk i HRIV 

F?rutom den ramverkskod som f?ljer med referensarkitekturen anv?nds n?gra andra Java- och webbtekniksrelaterade ramverk. Nedan f?ljer en kortfattad genomg?ng av n?gra av de viktigaste ramverken.

## Dependency Injection - Spring Core 
Spring Core fr?n [Spring Framework](http://www.springsource.org/about ) anv?nds f?r [dependency injection](http://en.wikipedia.org/wiki/Dependency_injection ) och konfigureras i [/HsaTools-HRIV-composite-webcomp/src/main/resources/services-config.xml](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/HsaTools/trunk/HRIV/composites/webcomp/src/main/resources/services-config.xml ).

## Navigation - Spring WebFlow 
F?r att hantera fl?den och navigation anv?nds [Spring WebFlow](http://www.springsource.org/webflow ). Detta ?r i enlighet med referensarkitekturen och konfigureras i [/HsaTools-HRIV-module-web/src/main/webapp/WEB-INF/webflow-config.xml](https://github.com/Vastra-Gotalandsregionen/oppna-program-hsatools/raw/gh-pages/HsaTools/trunk/HRIV/modules/web/src/main/webapp/WEB-INF/webflow-config.xml ). Det fl?de som anv?nds i HRIV finns i [/HsaTools-HRIV-composite-webcomp/src/main/resources/flows/HRIV.Search.searchunit-flow.xml](https://github.com/Vastra-Gotalandsregionen/oppna-program-hsatools/raw/gh-pages/HsaTools/trunk/HRIV/composites/webcomp/src/main/resources/flows/HRIV.Search.searchunit-flow.xml ).

Anv?ndandet av Spring WebFlow g?r att navigeringsregler inte hanteras via JavaServer Faces vilket annars ?r vanligt d? JavaServer Faces anv?nds.

## Anv?ndargr?nssnitt - JavaServer Faces och JavaServer Facelets 
HRIV anv?nder de tv? webbapplikationsramverken [JavaServer Faces](http://java.sun.com/javaee/javaserverfaces/ ) och [://facelets.dev.java.net JavaServer Facelets](https) f?r att f?renkla utvecklingen av anv?ndargr?nssnitt. De rekommenderas av referensarkitekturen och passar bra tillsammans.

Konfigurationsfilen f?r JavaServer Faces finns i [/HsaTools-HRIV-module-web/src/main/webapp/WEB-INF/faces-config.xml](https://github.com/Vastra-Gotalandsregionen/oppna-program-hsatools/raw/gh-pages/HsaTools/trunk/HRIV/modules/web/src/main/webapp/WEB-INF/faces-config.xml ). B?de JavaServer Faces och JavaServer Facelets konfigureras ?ven till viss del via "context-parametrar" i [/HsaTools-HRIV-module-web/src/main/webapp/WEB-INF/web.xml](https://github.com/Vastra-Gotalandsregionen/oppna-program-hsatools/raw/gh-pages/HsaTools/trunk/HRIV/modules/web/src/main/webapp/WEB-INF/web.xml ). I web.xml konfigureras ?ven lyssnare, "servlet-mappningar" med mera f?r JavaServer Faces och JavaServer Facelets.

Det finns en mall, [/HsaTools-HRIV-module-web/src/main/resources/template.xhtml](https://github.com/Vastra-Gotalandsregionen/oppna-program-hsatools/raw/gh-pages/HsaTools/trunk/HRIV/modules/web/src/main/resources/template.xhtml ), som beskriver det som ?r gemensamt f?r alla vyer. Vissa delar av vyn, som ?r olika f?r olika vyer, utg?rs av utbytbara fragment. Exempelvis finns f?ljande rad i ovan n?mnda template.xhtml:<br>
`<ui:insert name="MainContainer">``</ui:insert>`

Respektive vy som visar upp n?got slags "huvudinneh?ll" definierar denna MainContainer enligt f?ljande:

`<ui:define name="MainContainer">`
	`<div id="search-result-caption">` ...
		`<h:outputText ...`
`</ui:define>`

Som synes i ovanst?ende kodblock g?r det bra att blanda vanlig HTML och JSP-komponenter i Facelets.

## JavaScript och layout ? YUI 
[[http://developer.yahoo.com/yui/ The Yahoo! User Interface Library] (YUI) anv?nds f?r layout och ?ven f?r "type-ahead"-f?ltet d?r [Autocomplete-komponenten](http://developer.yahoo.com/yui/autocomplete/ ) anv?nds.

## Kartor ? Google Maps 
F?r att visa upp kartor och v?gbeskrivningar anv?nds Google Maps. Detta ?r en t?mligen l?ttanv?nd tj?nst och i HRIV fungerar det ungef?r s? h?r:

 1.  Importera en extern JavaScript-fil fr?n Google och skicka med den Google Maps-nyckel (?r en [inst?llning](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Sokkomponenten_HsaTools_Search_composite_svc ): kivtools.hriv.webcomp.googleMapsKey) som ska anv?ndas: <br>`<script type#"text/javascript" src"http://maps.google.com/maps?file#api&amp;v2&amp;key=XXXXXX" />`
 1.  Tala om f?r Google Maps vilken div som ska anv?ndas f?r att visa upp kartan: var map = new GMap2(document.getElementById("map"));
 1.  K?r en JavaScript-funktion som anv?nder de koordinater som finns knutna till mottagningen som ska visas upp. Om koordinaterna saknas kan adressen [geokodas](http://en.wikipedia.org/wiki/Geocoding ) (?r en [inst?llning](https://github.com/Vastra-Gotalandsregionen/oppna-program-hsatools/wiki/Sokkomponenten_HsaTools_Search_composite_svc ): kivtools.hriv.webcomp.fallbackOnAddressForMap). Se JavaScript-funktionen showAddress() i [widget.js](https://github.com/Vastra-Gotalandsregionen/oppna-program-hsatools/raw/gh-pages/HsaTools/trunk/HRIV/composites/webcomp/src/main/resources/resources/scripts/widget.js ).