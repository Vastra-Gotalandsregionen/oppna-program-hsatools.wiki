



#Ytterligare anpassningar av HRIV

F?rutom de [inst?llningar](https://github.com/Vastra-Gotalandsregionen/oppna-program/wiki/Sokkomponenten_HsaTools_Search_composite_svc ) som kan g?ras i konfigurationsfiler g?r det att skicka med n?gra GET-parametrar som p?verkar utseendet av HRIV.

F?r att d?lja det sidhuvud som visas i normala fall kan parametern noHeader anv?ndas. Om denna s?tts till "1", det vill s?ga att noHeader#1 l?ggs p? URL:en (exempelvis: http://hittavard.vgregion.se/?noHeader1), visas inte sidhuvudet.

N?r widgeten som anv?nds f?r att s?ka i HRIV anv?nds kan det vara smidigt att enbart returnera listan med s?ktr?ffar, d? anv?nds med f?rdel parametern resultOnly satt till "1", det vill s?ga resultOnly#1 l?ggs p? urlen. Exempel: http://hittavard.vgregion.se/hriv/displayUnitSearchResult.jsf?healthcareType1&_flowId#HRIV.Search.searchunit-flow&resultOnly1&googleMapsKey=XXXXX