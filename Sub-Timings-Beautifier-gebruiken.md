Een dergelijk veelzijdig programma behoeft natuurlijk uitleg over hoe het allemaal werkt. Hieronder volgt per functie een handleiding met voorbeelden waar van toepassing.

![Hoofdscherm](https://i.imgur.com/CU8tq6W.png)

### 1. Video
Kies hier de video waarvoor je een sub wilt mooimaken. Uit de video zullen de exacte timecodes van de frames worden gehaald, en natuurlijk de beeldwissels.

Als je dit al voor deze video hebt gedaan (te zien aan de de bestanden .timecodes.txt en .shotcuts.txt naast de video), dan worden die ingeladen en kun je gelijk verder.

### 2. Detect shotcuts
Gebruik dit vakje om aan te geven of je wel of niet beeldwissels wilt detecteren. Als de optie uitstaat, zal de tool alle cues wel op de frame-timecodes zetten, maar geen rekening houden met beeldwissels.

Heb je al een lijst met beeldwissels (in seconden of milliseconden)? Dan kun je die importeren met de knop 'Import...'.

### 3. Threshold
Stel hier de gevoeligheid in voor het detecteren van beeldwissels.

Bij een serie of film met veel lichte beelden kun je rond de 0,15 of 0,20 zitten. Bij een serie met veel donkere beelden ('s nachts), moet je al snel onder de 0,10 gaan zitten wil je alle beeldwissels meenemen. Bij lichte scènes krijg je dan wel meer _false positives_.

### 4. Analyze video
Klik hier om het analyseren van de video (het uitlezen van frame-timecodes en het detecteren van beeldwissels, indien aangevinkt) te beginnen. Dit kan enige tijd duren, afhankelijk van - voornamelijk - de resolutie van de video.

De gedetecteerde timecodes en beeldwissels worden (als milliseconden) weggeschreven in een bestand naast de video, zodat je die later weer kunt inladen en in Subtitle Edit of andere programma's kunt importeren.

### 5. Voortgangsbalk timecodes
De bovenste balk geeft de voortgang van het uitlezen van de frame-timecodes aan.

### 6. Timecodes verwijderen
Met deze knop kun je de gedetecteerde frame-timecodes verwijderen.

### 7. Voortgangsbalk beeldwissels
De bovenste balk geeft de voortgang van het detecteren van beeldwissels aan.

### 8. Beeldwissels verwijderen
Met deze knop kun je de gedetecteerde beeldwissels verwijderen, bijvoorbeeld als je de detectie opnieuw wilt doen met een andere nauwkeurigheid.

### 9. Status
Hier wordt de status/voortgang weergegeven.

### 10. Copy shot cuts to clipboard
Na het detecteren van de beeldwissels kun je die met deze knop met één klik naar het klembord kopiëren (als milliseconden), bijvoorbeeld om ze in Subtitle Edit te plakken.

### 11. Maximum shot cut offset
Deze instelling bepaalt hoe ver een cue van een beeldwissel af mag zitten om op die beeldwissel te worden gezet. Cues die verder dan deze afstand liggen, blijven dus ongemoeid.

Als het om twee aangesloten titels gaat, wordt de dichtstbijzijnde cue (outcue van titel 1 of incue van titel 2) op de beeldwissel gelegd.

![](https://i.imgur.com/NgmOgbH.png)

### 12. Only allow gaps before shot cuts
Sommige vertaalrichtlijnen (waaronder die van Netflix) staan alleen een gap vóór een beeldwissel toe. Hiermee kun je dat afdwingen.

Bij twee aangesloten titels wordt dan dus altijd de incue van titel 2 op de beeldwissel gelegd, ongeacht of de outcue van titel 1 dichterbij ligt.

![](https://i.imgur.com/MaMWVsx.png)

### 13. Snap "free" in cues to shot cuts if within X frames
Als een incue 'vrij' ligt, dat wil zeggen er zijn geen andere titels ervoor in de buurt, dan zorgt deze optie ervoor dat de incue op een beeldwissel die in de buurt ligt (binnen het aantal ingestelde frames) wordt gezet.

**NB:** Als de incue binnen de offset (zie 11) van een beeldwissel ligt, wordt die er sowieso op gezet.

![](https://i.imgur.com/9P33yLV.png)

### 14. Extend only
Standaard wordt de incue alleen vervroegd (en wordt de titel dus langer). Vink deze optie uit als je titels ook wilt inkorten als er een beeldwissel binnen het aantal ingestelde frames ligt. De incue wordt dan verlaat tot die beeldwissel.
**Pas hier goed mee op**, anders verschijnen er naderhand titels pas ná het begin van de spraak.

**NB:** Als de incue binnen de offset (zie 11) van een beeldwissel ligt, wordt die er sowieso op gezet, ook als de titel dan korter wordt.

![](https://i.imgur.com/brgv5av.png)

### 15. Snap "free" out cues to shot cuts if within X frames
Als een outcue 'vrij' ligt, dat wil zeggen er zijn geen andere titels erna in de buurt, dan zorgt deze optie ervoor dat de outcue op een beeldwissel die in de buurt ligt (binnen het aantal ingestelde frames) wordt gezet.
In feite wordt de uitloop van de titel dan verlengd om op een beeldwissel uit te komen, wat een mooier beeld oplevert.

**NB:** Als de outcue binnen de offset (zie 11) van een beeldwissel ligt, wordt die er sowieso op gezet.

![](https://i.imgur.com/MfbJodd.png)

### 16. Extend only
Standaard wordt de outcue alleen verlaat (en wordt de titel dus langer). Vink deze optie uit als je titels ook wilt inkorten als er een beeldwissel binnen het aantal ingestelde frames ligt. De outcue wordt dan vervroegd tot die beeldwissel.
**Pas hier goed mee op**, anders verdwijnen er naderhand titels vóór het einde van de spraak.

**NB:** Als de outcue binnen de offset (zie 11) van een beeldwissel ligt, wordt die er sowieso op gezet, ook als de titel dan korter wordt.

![](https://i.imgur.com/E1oKb0P.png)

### 17. For "free" out cues, overshoot shot cuts by X frames
Sommige richtlijnen schrijven voor dat als een titel over een beeldwissel heen gaat, dat dat dan met een minimale hoeveelheid frames moet (Hoek & Sonépouse schrijft bijvoorbeeld over 10 frames en Netflix over 12). Hiermee kun je dat afdwingen.

Komt er binnen die X frames een titel, dan wordt de titel verlengd tot de die volgende titel, rekening houdend met de gap.

Komt er binnen die X frames een andere beeldwissel, dan wordt de titel verlengd tot die beeldwissel.

![](https://i.imgur.com/IEFYX1E.png)

### 18. Gap
De gap (of 'tussenruimte' of 'interval', de hoeveel tijd tussen twee aangesloten ondertitels) die wordt toegepast.

In frames, aangezien dat de nauwkeurigheid is van videobeelden (zie dit bericht). Hoeveel milliseconden het in resulteert, hangt dus af van de video (fps).

### 19. Detect max. gap (ms)
Deze waarde bepaalt de maximale ruimte tussen twee opvolgende titels om ze als aansluitende titels aan te merken. Aansluitende titels vlak bij beeldwissels worden daar 'omheen' gezet, afhankelijk van welke cue dichter bij de beeldwissel ligt (zie 11).

De standaardwaarde is meestal wel goed. Werk je met geripte teletekst- of DVB-ondertiteling, dan kun je weleens een hogere waarde moeten instellen, omdat daadwerkelijk aansluitende titels daar een gap van tot wel 400 milliseconden kunnen hebben.

![](https://i.imgur.com/g4r3Q1P.png)

### 20. Connect max. gap (ms)
Deze functie is vergelijkbaar met de functie 'Hiaten overbruggen' van Subtitle Edit. Alle gaps die kleiner zijn dan deze waarde worden naar de ingestelde gapgrootte gebracht. Dit zorgt voor de consistente gaps voor een gelijkmatig ritme en dus een rustiger beeld.

Vanzelfsprekend houdt het programma rekening met de beeldwissels. De outcues worden op de eventueel 'in de weg liggende' beeldwissels gezet. En gaps van bijvoorbeeld 400 ms waarbij de outcue al op een beeldwissel lag, blijven ongemoeid. Dit maakt deze functie aardig _foolproof_.

De functie en de standaardwaarden zijn gebaseerd op de volgende in Nederland gebruikelijke richtlijn:
> Komt er na een [outcue] minder dan 1 seconde tussenruimte voor de volgende titel, dan moeten de titels aansluiten, dus met 3 frames tussenruimte.

(uit [Huisstijl Hoek & Sonépouse Ondertiteling BV](http://www.opensubtitles.org/addons/documents/subtitling_guide_nl.html))

Je kunt dit gaan verlagen, maar dan verspil je eigenlijk het hele consistent maken. Smokkel je af en toe een gap van 980 ms, dan zou je hem wel iets lager kunnen zetten.

![](https://i.imgur.com/4vl5EdK.png)

### 21. Also connect TO shot cuts
Als er een tussenruimte kleiner dan 1000 ms is en de outcue van titel 1 ligt op een beeldwissel, dan blijft de korte tussenruimte in stand.

Als de outcue van titel 1 'vrij' ligt maar de incue van titel 2 ligt op een beeldwissel, dan worden de twee titels toch op elkaar aangesloten, omdat dat tijdens het kijken - in mijn ervaring - toch raar voelt.

Wil je dat niet? Vink dan deze optie uit.

![](https://i.imgur.com/dFmPmGf.png)

### 22. Extend out cues where/until possible by X ms
Hiermee worden alle titels voor zover mogelijk verlengd met de opgegeven hoeveelheid milliseconden:
- Zit er een titel 'in de weg', dan wordt de titel daarop aangesloten, rekening houdend met de gap.
- Zit er een beeldwissel 'in de weg', dan wordt de outcue daarop gezet. Staat de outcue al op een beeldwissel, dan blijft die daarop staan.

Let wel op dat de andere bewerkingen (cues snappen, hiaten overbruggen) hierna nog worden toegepast.

![](https://i.imgur.com/1NfwKfE.png)

Hiermee kun je bijvoorbeeld Vlaamse ondertitels (die de outcues altijd wat te vroeg hebben staan) aanpassen zonder dat je outcues die op beeldwissels staan verpest.

De meeste Amerikaanse ondertitels (en vertaalde Amerikaanse ondertitels, zoals bij Netflix en Amazon Prime Video), zijn zó slecht dat je aan deze functie alleen niet genoeg hebt. Die ondertitels bevatten titels die pas verschijnen **nadat** acteurs zijn begonnen met praten en titels die al verdwijnen **voordat** de acteurs zijn uitgesproken, omdat ze te veel zijn doorgeschoten met syncen op beeldwissels (je kunt die belachelijke instructies [hier](https://partnerhelp.netflixstudios.com/hc/en-us/articles/215758617-Timed-Text-Style-Guide-General-Requirements) bekijken).

In dit geval kun je ofwel deze functie toepassen en alles naderhand nalopen, ofwel **alle** titels met bijvoorbeeld Subtitle Edit verlengen, controleren op eventuele vertaalde beeldtitels die nu natuurlijk te lang in beeld staan en vervolgens de ondertitel weer door deze tool halen om alles wat in de buurt van beeldwissels zit strak te syncen.

### 23. Process SRT
Klik op deze knop om de .srt te openen die je mooi wilt maken. Na het verwerken kun je kiezen waar je de mooi gemaakte .srt wilt opslaan.

### 24. Make back-up when overwriting existing file
Mocht je bij het opslaan een bestaand bestand overschrijven, dan wordt met deze functie een back-up gemaakt van het overschreven bestand (als .backup.srt).

Als de back-up al bestaat, dan wordt er een getal aan de bestandsnaam toegevoegd (bijv. .backup 2.srt) zodat je nooit werk kwijtraakt.