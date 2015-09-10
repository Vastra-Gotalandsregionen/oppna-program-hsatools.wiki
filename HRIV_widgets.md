



# Widgets i HRIV 

[Widgets](http://sv.wikipedia.org/wiki/Widgets ) skulle i detta sammanhang lite slarvigt kunna beskrivas som ?teranv?ndningsbara grafiska komponenter. Det har tagits fram tv? stycken widgets: en f?r att placera ett s?kformul?r p? en extern webbplats samt en annan f?r att visa upp information om en enhet p? en extern webbplats.

Dessa widgets infogas p? en extern webbplats via n?gra rader JavaScript som h?mtar s?kformul?r respektive enhetsinformation fr?n HRIV via AJAX (Prototype bist?r med metoden [Ajax.Request](http://www.prototypejs.org/api/ajax/request )), friserar HTML-koden en aning och visar upp den.

Det finns tv? demosidor som visar hur de tv? widgeterna anv?nds: [unit_details_widget_page.html](http://hittavard.vgregion.se/hriv/unit_details_widget_page.html ) och [search_widget_page.html](http://hittavard.vgregion.se/hriv/search_widget_page.html ).

## Behovet av en s? kallad AJAX-proxy 

N?r en XmlHttpRequest g?rs fr?n en dom?n till en annan finns det vissa s?kerhetsmekanismer att ta h?nsyn till eftersom webbl?sartillverkarna inte vill att anv?ndaren ska r?ka ut f?r "skadlig kod".

Detta kan l?sas genom att man k?r en proxy (exvis en servlet eller ett PHP-skript eller motsvarande) p? den dom?n som widgeten ska publiceras p? denna i sin tur g?r uppslaget mot HRIV. 

Mer om problemet och l?sningen: http://developer.yahoo.com/javascript/howto-proxy.html och http://ajaxpatterns.org/Cross-Domain_Proxy

I en av de ovan n?mnda l?nkarna l?nkas ?ven till hur proxyn skulle kunna se ut i PHP: http://developer.yahoo.com/javascript/samples/proxy/php_proxy_simple.txt

I HRIV anv?nds motsvarande [proxy som en Java-servlet](https://github.com/Vastra-Gotalandsregionen/oppna-program/raw/gh-pages/HsaTools/trunk/HRIV/modules/web/src/main/java/se/vgregion/kivtools/servlets/Proxy.java ) som kan anv?ndas enligt: http://hittavard.vgregion.se/hriv/proxy?url=http://dn.se

L?sning f?r .net: http://www.codeproject.com/KB/ajax/ajaxproxy.aspx