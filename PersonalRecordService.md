

#!PersonalRecord REST service

Servicen anv?nds f?r att h?mta ut namnuppgifter f?r ett visst anv?ndarid.

Strukturen p? webservicen ?r f?ljande;
 [ _dom?nnamn_ ]  ( _dom?nnamn_ ) / [ _s?kv?g_ ]  ( _s?kv?g_ ) /rest/personalrecord/{*anv?ndarid*}
d?r *anv?ndarid* ?r parametern som anv?nds av webservicen f?r att s?ka upp person information.

t.ex. kan url till webservicen se ut som f?ljande;
![](http://hittavard.vgregion.se/hrivws/rest/personalrecord/*davbe1*)

Om tj?nsten hittar personinformation f?r ett visst anv?ndarid kommer ett ifyllt personRecord xml att returneras. Skulle personinformation inte hittas returneras ett tomt personRecord element.

    <personRecord>
        <fullName> [ person ]  ( person ) (en)(p?)(namnet)(Fullst?ndiga)</fullName>
        <firstName> [ F?rnamn ]  ( F?rnamn ) </firstName>
        <lastName> [ Efternamn ]  ( Efternamn ) </lastName>
    </personRecord>
    