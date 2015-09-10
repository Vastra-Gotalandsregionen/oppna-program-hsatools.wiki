



# Drifts?ttning av HRIV 

Apache Tomcat ?r den rekommenderade applikationsservern och mer specifikt ?r det version 5.5.27 som har anv?nts.

F?r att tolkandet av GET-parametrar ska fungera sm?rtfritt ?r det l?mpligt att anv?nda UTF-8 som teckenkodning. Ange d?rf?r attributet URIEncoding="UTF-8" p? l?mpligt Connector-element i server.xml.

F?ljande system properties ska g?ras tillg?ngliga f?r HRIV om anslutning till v?rdvalssystemet ska fungera:<br/>
javax.net.ssl.keyStoreType: Exempelvis pkcs12.<br/>
javax.net.ssl.keyStore: S?kv?g till keystoren som h?ller klientcertifikatet som anv?nds f?r att ansluta till v?rdvalssystemet.<br/>
javax.net.ssl.keyStorePassword=L?senord f?r ovan n?mnda keystore.<br/>
ssnEncryptionKey: Nyckel som anv?nds f?r kryptering av personnummer vid v?rdvalslistning. Ska vara 24 tecken.

Note: Efter uppgradering till JDK 1.6.0_19 s? verkar det som om Sun/Oracle har styrt upp s?kerheten lite och d? fungerar det inte att peka ut nyckeln till V?rdvalslistningen enbart pga n?gon re-negotiation. F?r att det skall fungera m?ste ?ven
-Dsun.security.ssl.allowUnsafeRenegotiation=true l?ggas till.