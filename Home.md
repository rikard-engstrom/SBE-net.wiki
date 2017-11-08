# Unorganized notes in Swedish

H: Jag har också en fråga när det gäller NDepend som du kanske kan svara på? Jag gillar inte att den räknar feature.cs-filer (som alltså har genererats av VS) som JustMyCode. Har du också sett detta? Har du hittat en lösning?

H: Och kanske en fråga till... Om man ignorerar en rule (dvs bockar bort den): Kan man se att den har ignorerats? Kan man få tillbaka den? Är det bara de specifika issues som fanns just när regeln ignorerades som har tagits bort, dvs kommer regeln tillbaka med nya issues på samma regel?

R: Tycker inte jag haft något problem med feature.cs-filer men har gjort en del andra anpassningar i queries tex kravet om att klasser som inte är statiska ska instansieras
!t.HasAttribute("NUnit.Framework.TestFixtureAttribute")

R: Man kan också referera till ett ndpend-klassbibliotek och använda ignore-attribut från den men tycker det borde bli mer återanvändbart att ha anpassade queries men känns inte helt lätt att få ut vilka frågor man ändrat

H: Okej. Bra tips. Man bör alltså versionshantera sina regler? Jag gjorde klassen statisk. Det funkar det med. Men då får man kanske ändra på sättet Specflow genererar step-filer?

R: Jag checkar in ndproj-filen som innehåller regler och allt

H: Om man vill återanvända sina regeländringar mellan Solutions då?

R: Tror att det blir svårt, jag använder till exempel namespace för att tillåta stora objekt i och med att man vill att svarsobjekten ska se ut på ett särskilt sätt
!t.FullName.StartsWith("SomeAssembly.Api.Models.")
jag markerar alla anpassningar i queries med //Custom då kan man i alla fall hitta vilka man justerat

R: Jag stänger av regler genom att lägga till 1 == 0
Men för att hitta dom du stängt av borde du kunna söka på Active="False" i ndproj

H: JA! Bra! Man borde kunna göra en liten snurra som hämtar ut vilka regler som är avstängda. Kanske t o m displaya statistik om hur många (och vilka?) regler som är avstängda på lämplig plats i portalen...

R: Absolut, borde helt klart visas vilka regler som är avstängda. Man borde också kunna samla på sig vilka regler som har olika definitioner och på så sett se vilka som är anpassade

H: Vad sägs om detta? Skapa ett ndproj som inte har några som helst ändrade regler och jämför med det. Sedan en konvention: Alla regler som ändras måste ha en kommentar som börjar med t ex @CustomizedRule som förklarar syftet med ändringen. Det borde kunna ge oss mycket bra koll på alla regler. :)

R: Absolut, det låter som en smidig lösning
R: Då kan man också ha regler som är datumstyrda. Tex jag vill inte att man straffas för att man ändrar i api-kontrakt förrän en version är releasad

H: Bra synpunkt. Då måste man veta när man releasar. Major version? Men vad skall hända när man har en ny major-version?

R: Man får nog styra det på datum och lägga in planerat release datum
R: Annars är kanske ett attribut bra, ha ett attribut som sticker lite i ögonen i stil med UnderDevelopment eller något sånt

H: Ja. Men det gäller väl hela Solution? Något i en global fil kanske?

R: Man kommer ju arbeta med parallella versioner så jag tänker mig att delar av koden är releasad och andra under utveckling

R: Man borde få en varning om inte alla projekt i lösningen analyseras av depend. Jag missar rätt ofta att inkludera nya projekt i analysen.

H: Jo. Det borde ingå. Evt så borde man också kunna säga att vissa projekt inte skall ingå. Tänk legacy från förre milenniet som vi inte vill jobba med...

H: Det kanske kan stå "Opt out" i NDepend-vyn?

H: Jag kom på en sak till, från the trenches... Om man har scenarion på gammal kod där automattestning inte är möjligt i praktiken så vore det bra att kunna markera dessa scenarios som implementerade men endast manuellt testade. Från the threnches som sagt :)

R: Bra grej, blir ju också ett bra underlag på hur de manuella testerna ska gå till.

H: Klarar den portallösningen du nu har Specflow utan Code behind? http://gasparnagy.com/2017/04/specflow-without-code-behind-files/

R: Har inte testat. Men borde va lugnt. Enda som krävs är att testet körs och får ett resultat.

R: Hej! Jag har två ideer till: Behålla information om iteration (t.ex. iteration 13) så att man kan gå tillbaka till den iterationen och kolla i ett senare skede. Och att man även på detaljsidan kan klicka på grafiken för scenarios för att få ut dokumentationen. Låter detta görbart? Och smart?

R: Sedan har jag nu fått accept på att vi också vill köra portalen. Det är goda nyheter tycker jag :) Det innebär att jag om ett tag får ta in dig som konsult här hos oss under en begränsad period samt att jag och någon/några andra från kan bidra till open scource-projektet. Det finns möjligheter att prata om portalen och arbetssättet på utvecklarkonferenser med. Där kan du och jag samt ** göra gemensam sak med. Om intresse finns.