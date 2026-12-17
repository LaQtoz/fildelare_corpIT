**Reflektioner**
Jag följde tutorials och med hjälp utav lärdomen från lektionerna och videosarna så skapade jag 3 maskiner (2 clients och 1 server).
Först gjorde jag allt manuelt innan jag kom ihåg yml och inventory filerna kan hjälpa till att installera allt som behövs på varje maskin samt ha koll på vilka maskiner som existerar i nätverket. 
Nu när jag då har gjort det manuelt och vet hur lång tid det tar att bara fixa det så har jag mycket bättre förståelse för YML och Ansible som hjälpet till att skapa up alla maskiner, sätta rät ip på allt samt installera alla program som behövs som göra det lättare att döda servrarna och återskappa dom nästa dag.

Efter att jag hade skappat minna NFS.YML och INVENTORY.INI att fungera så stöte jag på ett "problem" med SSH-nycklar och fingerprints då varje gång jag skapade om mina maskiner så ändrades påde SSH och fingerprints som gjorde testandet långsammt. Så jag frågade LLM om hur jag kan automisera detta steg för att göra det snabbare. Därför skapade jag setup.sh som är utanför uppgifterna.


**Lärdomar**
- Att om något tar tid så är det bättre att automisera det.
- Hur yml fungerar i sammband med Vagrant och inventory.
- Hur inventory med Ansible gör allt lättare genom att man alltid kan ha koll på vilka maskiner som är i nätverket.
- Hur yml gör allt lättare genom att installerar allt som behövs på varje maskin.

Allt är mycket lättare och snabbare när man använder Vagrant+Ubutu+YML. Att ha gjort allt manuelt ger mig iaf insikt på hur otroligt slösseri med tid det är, om man vill ha ett bra exempel så är all dokumentation för uppgift 1 i gemförelse med uppgift2/3 ett bra gemförelse med hur mycket man måste göra.


**Svårigheter**
- Fösta veckan så var jag upptagen och mycket av min tid för uppgiften försvan.
- Jag installerade allt manuelt på varje client sammt server första gången.
- Skapade båda klienterna samtidigt med skulle ha skapat 1 och kopierat den efter den var konfigurerad.
