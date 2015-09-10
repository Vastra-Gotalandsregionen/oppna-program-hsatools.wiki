



# S?kkomponenten HsaTools-Search-composite-svc 

Den komponent som anv?nds f?r att st?lla fr?gor/h?mta data fr?n datak?llan huserar i ett eget projekt, HsaTools-Search-composite-svc. I och med att datak?llan ?r en LDAPv3-katalog finns st?d f?r detta protokoll.

I ovan n?mnda projekt beskrivs de krav som st?lls p? s?k-komponenten (via interfacet SearchService) samt tv? implementationer, en f?r LDAPv3 (SearchServiceLdapImpl) och en mock-implementation (SearchServiceMockImpl) f?r testning utan anslutning till en "riktig" datak?lla.

# Att skapa en ny s?kkomponentimplementation 

F?r att skapa en ny s?kkomponentimplementation, till exempel f?r att ansluta till en datak?lla som inte kan kommunicera via LDAPv3 eller p? n?got s?tt v?sentligen skiljer sig fr?n den befintliga, beh?ver f?ljande g?ras:

 1.  Skapa paketet: se.vgregion.kivtools.search.svc.impl.nykomponent
 1.  Skapa en implementation av interfacet se.vgregion.kivtools.search.svc.SearchService i paketet du skapade. 
 1.  Konfigurera s? att den nya s?kkomponenten anv?nds genom att ?ndra i Spring-konfigurationen s? att den nya s?kkomponenten injectas ?verallt d?r s?kkompontenten anv?nds. Konfigurationsfilen ?r /HsaTools-Search-composite-svc/src/main/resources/services-config.xml och s?kkomponenten har id:t "Search.SearchService". Om den nya s?kkomponenten avn?nder LDAP ?r det l?mpligt att ?ven uppdatera b?nan propertyPlaceholder s? att denna anv?nder en properties-fil med korrekta anslutningsuppgifter.
 1.  Skapa property-filer f?r den nya implementationen. Property-filerna skall ligga i samma paket som implementationen men under /HsaTools-Search-composite-svc/src/main/resources/ till skillnad fr?n javakoden som ligger under /HsaTools-Search-composite-svc/src/main/java/. De property-filer som skall skapas ?r:
  * search-composite-svc-healthcare-type-conditions.properties: Inneh?ller alla verksamhetskoder och namn f?r den aktuella katalogen. Det g?r att ange flera villkor f?r varje v?rdtyp, exempel:
  hsatools.search.svc.impl.condition.name_5-1=hsaBusinessClassificationCode<br>
  hsatools.search.svc.impl.condition.value_5-1=1000,1100,1600<br>
  hsatools.search.svc.impl.condition.name_5-2=vgrCareType<br>
  hsatools.search.svc.impl.condition.value_5-2=01<br>
  hsatools.search.svc.impl.condition.filtered_5=true<p>
  Ovanst?ende betyder att hsaBusinessClassificationCode ska vara antingen "1000", "1100" eller "1600" och vgrCareType ska vara "01". En enhet som uppfyller b?da dessa villkor antas tillh?ra den femte v?rdtypen som ben?mns enligt hsatools.search.svc.impl.condition.displayname.5 som konfigureras i samma fil.
<p>  Att "filtered" ?r satt till true betyder att denna v?rdtyp ska begr?nsas av inst?llningen "hsatools.hriv.webcomp.showUnitsWithTheseHsaBussinessClassificationCodes" som anger att enbart mottagningar med vissa v?rden f?r "hsaBussinessClassificationCode" ska vara synliga i HRIV. Om en v?rdtyp definieras som inneh?ller mottagningar som inte har "korrekta" v?rden p? "hsaBussinessClassificationCode", exempelvis en v?rdtyp s?som "Sjukhus" som skulle kunna vara lite speciell, ?r det l?mpligt att s?tta "filtered" till false.<p>
  Observera att det inte ?r m?jligt att anv?nda samma f?lt tv? g?nger i samma villkor, dvs b?de 5-1 och 5-2 kan ej ha villkor p? exempelvis hsaBusinessClassificationCode.
  * search-composite-svc-connection.properties: Inneh?ller inloggningsuppgifter f?r den aktuella katalogen.
  * search-composite-svc-municipalities.properties: Inneh?ller alla s?kbara kommuner f?r den aktuella katalogen. De existerande exempelfilerna b?r vara sj?lvf?rklarande.
 1.  Om man skall skapa en implementation som l?ser fr?n en LDAPv3-katalog ?r det l?mpligt att utg? fr?n implementationen se.vgregion.kivtools.search.svc.impl.hak.ldap d? denna b?st f?ljer HSA-standarden. D?refter b?r mappningen mellan HSA-attribut och java-attributen i klassen se.vgregion.kivtools.search.svc.domain.Unit ?ndras. Mappningen sker i den implementationsspecifika klassen UnitFactory. I tabellen nedan listas samtliga hsa-attribut som mappas mot java-attrbut f?r HRIV.
 1.  Det finns ett antal inst?llningar som p?verkar utseendet i HRIV. Dessa inst?llningar ?r till sin natur starkt f?rknippade med den implementation och katalog som anv?nds varf?r varje implementation har sin egen upps?ttning: /HsaTools-HRIV-composite-webcomp/src/main/resources/se/vgregion/kivtools/hriv/presentation/ [ hak ]  ( hak ) (eller)(kiv)(exempelvis)(implementationsnamn,)/ hriv-composite-webcomp.properties.<br>
Dessa inst?llningar finns i ovan n?mnda properties-fil:

|| *Inst?llningens namn* || *M?jliga v?rden* || *F?rklaring* || 
|| hsatools.hriv.webcomp.testingMode || true/false || I testl?ge visas varningar n?r information saknas etc. || 
|| hsatools.hriv.webcomp.useAccessibilityDatabaseIntegration || true/false || Anger om tillg?nglighetsdatabasintegration ska vara aktiverad. || 
|| hsatools.hriv.webcomp.accessibilityDatabaseIntegrationGetIdUrl || Str?ng (http...) || S?kv?g till webservice som levererar tillg?nglighetsdatabasid utifr?n ett hsaid. || 
|| hsatools.hriv.webcomp.accessibilityDatabaseIntegrationGetInfoUrl || Str?ng (http...) || S?kv?g till webservice som levererar tillg?nglighetsdata utifr?n ett tillg?nglighetsdatabasid. || 
|| hsatools.hriv.webcomp.fallbackOnAddressForMap || true/false || Anger om adress ska anv?ndas f?r kartuppslagningar ifall koordinater saknas f?r enheten. || 
|| hsatools.hriv.webcomp.googleMapsKey || Str?ng || Google Maps-nyckeln som ?r giltig f?r den webbplats d?r HRIV k?rs. || 
|| hsatools.hriv.webcomp.metersToCloseUnits || Heltal || Antal meter fr?n angiven adress som mottagningen ska anses vara "n?rbel?gen". || 
|| hsatools.hriv.webcomp.showUnitsWithTheseHsaBussinessClassificationCodes || Kommaseparerad lista med giltiga v?rden f?r HsaBussinessClassificationCodes. || Enbart mottagningar som har en av de angivna v?rdena som HsaBussinessClassificationCode visas. Om denna inst?llning l?mnas tom g?rs ingen filtrering. || 
|| hsatools.hriv.webcomp.findRouteLinks || url1::l?nknamn1::tillParameterNamn;url2::l?nknamn2::tillParameterNamn || Lista med resel?nkar som ska visas upp p? detaljvyn under "Hitta resv?g". Respektive url f?r f?ljande till?gg s? att mottagningens gatuadress skickas med som en get-parameter: ?tillParameterNamn=#{fn:trim(unit.hsaStreetAddress.street)} Om tillParameterNamn utel?mnas kommmer denna ?ven att utel?mnas i de l?nkar som genereras. || 
|| hsatools.hriv.webcomp.styles || Import-satser f?r stilmallar. Exempel: @import 'resources/styles/grids-min.css'; @import 'resources/styles/main.css' || De stilmallsimporter som ska ske. || 
|| hsatools.hriv.webcomp.scripts || S?kv?gar till script-filer || Kommaseparerad lista med s?kv?gar till script-filer som anv?nds f?rutom standard-filerna (script.js, widget.js etc). ?r t?nkt att g?ras om s? att en fil pekas ut som hanterar scriptl?nkningen. || 
|| hsatools.hriv.webcomp.header || S?kv?g till sidhuvud som inkluderas. || Pekar ut en fil som inkluderas som sidhuvud. || 
|| hsatools.hriv.webcomp.footer || S?kv?g till sidfot som inkluderas. || Pekar ut en fil som inkluderas som sidfot. || 
|| hsatools.hriv.webcomp.informationArea || S?kv?g till sidinneh?ll som inkluderas. || Pekar ut en fil som inkluderas i informationsrutan i v?nsterkolumnen. || 
|| hsatools.hriv.webcomp.startPage || S?kv?g till sidinneh?ll som inkluderas. || Pekar ut en fil som inkluderas p? startsidan. || 
|| hsatools.hriv.webcomp.careTypePage || S?kv?g till sidinneh?ll som inkluderas. || Pekar ut en fil som inkluderas p? v?rdtypssidan. || 
|| hsatools.hriv.webcomp.useShowUnitCode || true/false || Anger om kodrutan som visar enhetsdetaljerwidgeten ska anv?ndas. || 
|| hsatools.hriv.webcomp.showUnitCodeOnServer || Serverns adress d?r kodrutan ska visas. || G?r det m?jligt att enbart visa kodrutan p? en specifik server. Kodrutan kommer inte att visas om HRIV k?rs p? en annan server. || 
|| hsatools.hriv.webcomp.showUnitCode1 || HTML-kod som utg?r f?rsta delen av kodrutan. || Koden f?r kodrutan har delats i tv? block f?r att kunna inkludera dynamisk information (mottagningens hsaId). || 
|| hsatools.hriv.webcomp.showUnitCode2 || HTML-kod som utg?r andra delen av kodrutan. || Andra delen av kodrutans kod som forts?tter direkt efter att mottagningens hsaid. || 
|| hsatools.hriv.webcomp.useTrackingCode || true/false || Anger om nedanst?ende "sp?rningskod" ska anv?ndas. || 
|| hsatools.hriv.webcomp.trackingCodeOnServer || Serverns adress d?r kodrutan ska visas. || G?r det m?jligt att enbart inkludera "sp?rningskoden" p? en specifik server. Exempelvis troligt att sp?rningskoden inte ska k?ras p? en testserver. || 
|| hsatools.hriv.webcomp.trackingCode || HTML-kod som utg?r sp?rningskoden. || Exempelvis ett anrop till Google Analytics. || 
|| hsatools.hriv.webcomp.useListenLink || true/false || Anger om lyssningsl?nk f?r uppl?sning av sidan ska presenteras. || 
|| hsatools.hriv.webcomp.listenLinkCode1 || HTML-kod som utg?r f?rsta delen av lyssningskoden. || Koden f?r lyssningskoden har delats i tv? block f?r att kunna inkludera dynamisk information. || 
|| hsatools.hriv.webcomp.listenLinkCode2 || HTML-kod som utg?r andra delen av lyssningskoden. || Andra delen av kodrutans kod som forts?tter direkt efter att mottagningens hsaid. || 
|| hsatools.hriv.webcomp.usePrinting || true/false || Anger om utskriftskod ska presenteras. || 
|| hsatools.hriv.webcomp.useMvk || true/false || Aktiverar/inaktiverar integration med Mina V?rdkontakter. || 
|| hsatools.hriv.webcomp.mvkGuid || Str?ng || Identifieringskod som tillhandah?lls av Mina V?rdkontakter. || 
|| hsatools.hriv.webcomp.mvkUrlBeforeHsaidAndGuidParams || Str?ng/s?kv?g: http... || S?kv?gen till den webbtj?nst p? MVK som returnerar de tj?nster som finns tillg?ngliga f?r aktuell mottagning. GET-parametrar (&hsaid#...&guid...) f?r guid och HSA-id l?ggs p?. || 
|| hsatools.hriv.webcomp.mvkLoginUrl || Str?ng/s?kv?g: http... || S?kv?gen till den mvk-sida som det l?nkas till ifall enheten har tj?nster som erbjuds via MVK. || 
|| hsatools.hriv.webcomp.metaAuthor || Str?ng || Utgivare/f?rfattare som anges i meta-informationen. || 
|| hsatools.hriv.webcomp.metaCopyright || Str?ng || Copyrighttext som anges i meta-informationen, exempelvis "Copyright (c) V?stra G?talandsregionen". || 
|| hsatools.hriv.webcomp.startpage.title || Str?ng || Titeln p? startsidan. || 
|| hsatools.hriv.webcomp.searchresult.title || Str?ng || Titeln p? tr?ffresultatsidan. || 
|| hsatools.hriv.webcomp.mainTop || Str?ng || Str?ng som visas ?verst i "huvudinneh?llet" (div-id: yui-main) p? alla sidor. || 
|| hsatools.hriv.webcomp.showLinkToIM || true/false || Om l?nk f?r editering i IM ska visas. || 
|| hsatools.hriv.webcomp.linkToIMOnServer || Str?ng || G?r det m?jligt att enbart visa l?nken till IM p? en specifik server. Kodrutan kommer inte att visas om HRIV k?rs p? en annan server. || 
|| hsatools.hriv.webcomp.linkToIMBase || Str?ng || Login-sidan till IM som vi l?nkar till och skickar med s?kv?gen till mottagningen Base64-kodad. Exempelvis: https://kivweb.vgregion.se/nordicedge/vgr/login.jsp?loginDN= || 
|| hsatools.hriv.webcomp.verifyV1 || Str?ng || Inneh?ll till meta-taggen "verify-v1" som anv?nds av Google Web Toolkit (GWT) f?r att verifiera att man "?ger" en viss webbplats. || 
|| hsatools.hriv.webcomp.geoRegion || Str?ng/kod || Region-kod som anv?nds f?r geometadatataggen "geo.region". Se http://en.wikipedia.org/wiki/ISO_3166-2:SE || 
|| hsatools.hriv.webcomp.mobileUrl || Str?ng || Hela servernamnet inkl dom?nadressen, exempelvis m.hittavard.vgregion.se, som anv?nds d? gr?nssnittet anpassats f?r mobila enheter (handheld-CSS). || 
|| hsatools.hriv.webcomp.externalApplicationURL || Str?ng/s?kv?g: http... || Applikationens externa URL. ||