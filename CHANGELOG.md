# Changelog

Vanaf versie 1.0: 1.0.x voor kleine verbeteringen en reparaties, 1.1, 1.2, … voor nieuwe onderdelen.

## 1.30.1 (2026.12.23)
- **Knop Bijkopen** bij elke open positie: vult het aankoopformulier met dat fonds en de datum van vandaag. Een bijkoop is een eigen aankoop; de eerdere aankoop blijft ongewijzigd (eigen koers, datum en kosten). Uitleg boven het formulier.

## 1.30 (2026.11.17)
- **Geen stil verdwenen NAIC-oordeel meer.** Had een aandeel in uw portefeuille een NAIC-oordeel en nu niet, dan staat het bij Signalen (en op de tegel), met het laatst bekende oordeel en de datum. Ligt het aan ontbrekende gegevens, dan heet het “NAIC tijdelijk onbekend”: dat zegt niets over het bedrijf en is geen verkoopsignaal. Bij Kansen staat zo’n fonds onder “Niet meer Kopen” als “tijdelijk onbekend”.
- Komt het oordeel na een storing ongewijzigd terug, dan telt het niet als “nieuw”, en de pushmeldingen sturen bij een storing geen koop- of verkoopmelding (ook niet als het oordeel terugkomt).

## 1.29.1 (2026.11.17)
- Reparatie: in de nacht van 17 november gaf Yahoo Finance de bedrijfsinformatie niet door (fout 'Invalid Crumb'). De jaarcijfers van onder meer MTU, Allianz en BASF kwamen daardoor binnen zonder valuta, en zonder valuta berekent de app geen NAIC-oordeel en geen Bevestigd. Nu geldt dan de valuta van de vorige run of van de aangeleverde cijfers (met een opmerking bij het fonds), en de controle na de nachtelijke run waarschuwt als fondsen hun valuta kwijtraken.

## 1.29 (2026.11.15)
- **Knop AI-mening** naast NAIC Kopen en het moment (bijvoorbeeld Gunstig moment), in Kansen en in de fondsenlijst. Een tik opent het fonds op het tabblad Oordeel met de AI-tweede mening al open.

## 1.28.1 (2026.11.15)
- Kwaliteitscheck, punt 13: het verloop van het aantal aandelen is nu gecorrigeerd voor splitsingen (bij Novo Nordisk leek de splitsing van 2023 op bijna een verdubbeling van het aantal aandelen).
- AI-tweede mening via Groq (model gpt-oss-120b), met Nederlandse termen in plaats van Engelse afkortingen.

## 1.28 (2026.11.15)
- **AI-tweede mening** op het tabblad Oordeel bij elk fonds met NAIC Kopen: een tik opent wat een taalmodel ervan vindt — wat ervoor pleit, wat ertegen pleit, wat u zelf nog moet nagaan, en een korte afweging. Elke nacht gemaakt met een taalmodel via Groq (gratis, zonder creditcard; de sleutel staat als geheim AI_SLEUTEL in GitHub), alleen op basis van de gecontroleerde cijfers in de app, zonder actueel nieuws. Een mening wordt pas vernieuwd als het oordeel, de koerszone of het laatste boekjaar verandert, of na 14 dagen. Geen beleggingsadvies.

## 1.27 (2026.11.14)
- **Kwaliteitscheck (15 punten van Fisher) met ondersteunende gegevens**: onder tien van de vijftien vragen staan feiten met hun bron, als hulp bij uw eigen antwoord. Omzetgroei en verwachte groei (punt 1), onderzoek en ontwikkeling en verkoopkosten als deel van de omzet (3, 4), marges tegenover het midden van de sector (5, 6), herziene oude cijfers en de risicoscore voor de controle (10), rendement op eigen vermogen en stabiliteit van de marge (11), verwachtingen en advies van analisten (12), verloop van het aantal aandelen en de schuld (13) en de risicoscores voor het bestuur (15). Bij de punten 2, 7, 8, 9 en 14 bestaan geen betrouwbare gratis gegevens. De app vult geen antwoord in en geeft geen score.
- De nachtelijke run haalt daarvoor ook onderzoek en ontwikkeling, verkoopkosten, de sectorindeling en de verwachte groei op (eenmalig alle fondsen opnieuw).

## 1.26 (2026.11.14)
- **Start in een logischer volgorde**: eerst Mijn portefeuilles met daaronder de signalen, dan De markt (Kansen, met Marktbeeld en Alle fondsen naast elkaar), en tot slot Volgen en zekerheid (Zekerheid, Volglijst, Modelportefeuille).

## 1.25 (2026.11.14)
- **Tegel Alle fondsen** op Start (onder De markt): opent de volledige fondsenlijst met zoeken, sorteren en filteren, net als 'Alle fondsen' onder Marktbeeld.

## 1.24 (2026.11.14)
- **Meer oudere jaarcijfers uit officiële jaarverslagen**: Franse verslagen over 2020 opgehaald (de brug tussen de oude pdf's en ESEF), de pdf-lezer herkent nu ook Britse tabellen met 'Diluted EPS 10.30c', en Nederlandse AFM-verslagen opnieuw uitgelezen. Nieuw Bevestigd (10 jaren nagerekend): IMI, BP en IMCD. Langere nagerekende reeksen o.a. LVMH (5 → 8), Thales, EssilorLuxottica, Eurofins, Publicis.
- Geen verandering in werking of scherm.

## 1.23 (2026.11.13)
- **Splitsing na het laatste jaarverslag**: staat een splitsing of uitgifte van bonusaandelen al in de koers maar nog niet in een jaarverslag, dan rekent de app de winst per aandeel van alle jaren daarvoor om (zoals het volgende verslag zal doen), met uitleg bij het fonds. Zo kloppen K/W en NAIC-grafiek ook in die tussenperiode. Bij een ADR alleen als ook de lokale notering splitste.
- **Chunghwa Telecom** loopt nu tot en met 2025: een nieuwer jaarverslag dat in de SEC-database ontbreekt, wordt ook via het indieningsregister gevonden.
- HDFC Bank blijft buiten de app: door de fusie met HDFC Ltd. (2023) springt het aantal aandelen, en de splitsing van 2019 en de bonusaandelen van 2025 zijn niet in alle oude jaren verwerkt. ICICI Bank levert geen XBRL-cijfers bij de SEC.

## 1.22 (2026.11.13)
- **Jaarcijfers over 2025 rechtstreeks uit het jaarverslag**: staat het nieuwste 20-F wel in het SEC-register maar nog niet in de SEC-database (companyfacts), dan leest de app het XBRL-bestand van het verslag zelf. TSMC, UMC, KB, Shinhan, Woori, KEPCO en KT lopen nu tot en met 2025 (alle 10 jaren nagerekend). Geldt voor elk SEC-fonds waar dit speelt.
- **Splitsingen per valuta beoordeeld**: een gemaksomrekening in dollars naast de eigen munt verstoorde het bewijs voor een splitsing. Daardoor erbij: **Wipro** (India, 10 van 10).
- **Cemex** (Mexico, via New York): 1 ADS = 10 CPO's = 30 gewone aandelen, 9 jaren nagerekend.
- **Sector** voor 82 fondsen zonder sector in Wikidata (o.a. Besi, IMCD, Aalberts, Rio Tinto en veel kleinere fondsen): de sectorindeling van Yahoo Finance, in het Nederlands en met bronvermelding.

## 1.21.2 (2026.11.12)
- **Gekocht op een andere beurs** (bijv. CGI in New York in dollars, terwijl de app Toronto volgt): kies gewoon het fonds en vul de valuta van uw aankoop in. De app rekent de koers om met de ECB-koers van vandaag; de waarde in euro is dezelfde. Geen dubbele fondsen meer: de aparte regel "CGI (New York)" uit 1.21.1 is weer weg, een aankoop daaronder staat automatisch bij CGI.

## 1.21.1 (2026.11.12)
- **CGI ook in New York** (GIB, koers in dollars), naast de notering in Toronto: een aankoop in dollars krijgt zo een koers en waarde in de portefeuille. Jaarcijfers in Canadese dollars, omgerekend naar dollars.

## 1.21 (2026.11.12)
- **9 grote fondsen uit Taiwan en Zuid-Korea** (via New York, bij Saxo en DEGIRO te koop): TSMC, United Microelectronics, ASE Technology, Chunghwa Telecom, KB Financial, Shinhan, Woori, KEPCO en KT. Officiële cijfers uit het SEC-jaarverslag in Taiwanese dollars of won, omgerekend naar dollars per ADS.
- De controle van de winst per aandeel struikelde over de dollarbedragen die deze bedrijven ter informatie naast hun eigen munt zetten; dat is opgelost.
- Kwartaalwinst van een ADR: de app herkent of Yahoo die per gewoon aandeel in de eigen munt of per ADS in dollars geeft.

## 1.20 (2026.11.12)
- **Novo Nordisk, Ambev en Sasol** (via New York): jaarverslag in Deense kronen, Braziliaanse real en rand bij de SEC, omgerekend naar dollars met ECB-jaargemiddelden.
- De controle van de winst per aandeel herkent nu ook bedragen in centen of pence (Rio Tinto, NatWest, Vodafone, Barclays) en controleert splitsingen beter (Toyota): Bevestigd 114.
- Bedrijfsinformatie (sector, beschrijving) voor 53 nieuwe fondsen.

## 1.19 (2026.11.12)
- **8 grote fondsen uit andere landen die alleen via New York te koop zijn** (Saxo en DEGIRO), met officiële cijfers uit hun SEC-jaarverslag in dollars: Infosys (India), BHP (Australië), Teva, Check Point, Elbit Systems en ICL (Israël), Gold Fields (Zuid-Afrika) en Sea Limited (Singapore). In de app de groep *Overige landen (New York)*, vergeleken met de S&P 500.

## 1.18 (2026.11.12)
- **Officiële cijfers uit de SEC voor 20 Europese en Britse fondsen** (jaarverslag 20-F): o.a. ArcelorMittal, STMicroelectronics, Aegon, RELX, HSBC, GSK, Lloyds, WPP, IHG, Barclays, NatWest, Vodafone, Prudential, Rio Tinto. Bevestigd: 82 → 90. Per fonds telt het dossier (SEC of ESEF) met de meeste nagerekende jaren.
- **Omrekenen naar de valuta van de notering**: rapporteert een bedrijf in dollars maar noteert het in euro of ponden, dan rekent de app de jaarcijfers per boekjaar om met het ECB-jaargemiddelde (na de controle). Zo krijgen ook HSBC, Rio Tinto, ArcelorMittal, STMicro, Prudential en IHG een K/W en NAIC-koerszones.
- **32 grote Canadese en Japanse fondsen** op hun eigen beurs (Toronto in CAD, Tokio in JPY; bij Saxo en DEGIRO te koop), met officiële cijfers uit hun SEC-jaarverslag: o.a. TD, Royal Bank, Bank of Nova Scotia, BMO, CIBC, Canadian Natural, Enbridge, Shopify, Brookfield, Mitsubishi UFJ, Mizuho, Sony, Toyota en Takeda. Indexen: S&P/TSX en Nikkei 225; koersen in euro met de ECB-koers.

## 1.17 (2026.11.10)
- Instellingen › Meldingen › **Controleren**: toestemming, het kenmerk van dit toestel, het laatst ontvangen bericht (ook als het systeem het niet liet zien) en een knop **Proefbericht op dit toestel**. De testrun op GitHub noemt nu het kenmerk van het toestel waarnaar hij stuurt, zodat u ziet of het geheim bij dit toestel hoort.
- Uitleg: meldingen zijn pushberichten, geen e-mail; GitHub toont een geheim na het opslaan niet meer.

## 1.16 (2026.11.10)
- Bovenaan Start: **of de nachtelijke update gelukt is** (groen), mislukt of ontbreekt (rood, met de datum van de gegevens die u ziet), bezig, of dat er nieuwere gegevens klaarstaan (knop Verversen). De app kijkt daarvoor in de openbare gegevens van de GitHub-workflow, zonder sleutel.
- Tijden altijd in Nederlandse tijd.

## 1.15 (2026.11.10)
- **Dividend in aandelen** (keuzedividend): per portefeuille in te stellen bij *Portefeuilles beheren* › Dividend: *Contant* (standaard) of *In aandelen waar het kan, restant contant*. De app herbelegt elk dividend in hele aandelen tegen de koers van die dag; het restant is contant en een te klein dividend helemaal contant. Ontvangen aandelen tellen mee voor de waarde, latere dividenden en verkopen; de inleg verandert niet.
- Per aankoop een knop **Dividend** met elke uitkering sinds de aankoop. Wijkt het afschrift af, dan vult u het aantal aandelen in dat u kreeg (0 = contant).
- Dividendkalender en overzicht tonen contant en in aandelen apart. Verkopen mag tot het echte aantal (met splitsingen en dividend in aandelen).

## 1.14 (2026.11.09)
- **Koersen vernieuwen** bovenaan Start: naast de tijd van de laatste koersen een knop *Vernieuwen*, voor als het een keer nodig is. Met een eigen GitHub-sleutel (Instellingen › Koersen vernieuwen; alleen deze repository, Actions lezen en schrijven; alleen op dit toestel, niet in de back-up) start de knop de koersupdate en laadt de app de nieuwe koersen zodra ze klaar zijn, meestal binnen 2 tot 5 minuten. Zonder sleutel legt de knop uit hoe het via GitHub kan.

## 1.13 (2026.11.07)
- **Nieuwe cockpit op Start**, in drie groepen: *Mijn portefeuilles*, *Volgen* en *De markt*. Het getal op een tegel is precies het aantal regels op het scherm dat de tegel opent.
- **Mijn portefeuilles:** elke portefeuille op een eigen regel met waarde en rendement (geen totaal); een tik op een regel opent die portefeuille.
- **Signalen in mijn portefeuilles:** alle portefeuilles samen, per portefeuille gegroepeerd, alleen aandelen die u nu bezit (niet meer de volglijst). Dringend eerst (verkoopzone, kwaliteit, Vermijden, middellang negatief), daarna bijkopen. Op de tegel het aantal per portefeuille. De pushmeldingen volgen dezelfde lijst.
- **Kansen:** een eigen scherm met alle fondsen met NAIC Kopen in plaats van de vijf sterkste, met filters (gunstig koopmoment, onder koopprijs, nieuw sinds de vorige update, index). Onderaan wat niet meer Kopen is.
- **Volglijst-tegel** telt de aandelen in de koopzone en opent met die bovenaan; de modelportefeuille staat ernaast.
- Modelportefeuille: de koersen worden ook bij de koersupdate overdag bijgewerkt; de nachtelijke update neemt een nieuwere Europese slotkoers van de middag over (Yahoo loopt 's nachts voor Europa een dag achter).

## 1.12 (2026.11.05)
- **Pushmeldingen voor uw eigen portefeuilles** (Instellingen › Meldingen): een bericht op uw telefoon als een aandeel uit uw portefeuilles in de koopzone of de verkoopzone komt, of als de middellange termijn omslaat. Niet voor de volglijst of de modelportefeuille. De app maakt op het toestel een eigen sleutel en abonnement; die zet u met de beurscodes één keer als geheim MELDINGEN in GitHub. De nachtelijke update stuurt de berichten; testen kan met Actions › Meldingen testen.
- **Dividendkalender** in de portefeuille: ontvangen dit jaar en verwacht de komende 12 maanden, per maand en per fonds (schatting op basis van het afgelopen jaar, bruto).
- **Maandelijkse fondsencontrole** (GitHub-melding bij aandachtspunten). Eerste ronde: InPost is overgenomen (Advent/FedEx) en uit de lijst; Compass Group en InterContinental Hotels noteren in Londen in dollars en Metlen in euro's; die koersen komen nu weer goed binnen.

## 1.11.3 (2026.11.05)
- **Galapagos heet nu Lakefront Biotherapeutics** (beurscode LKFT, sinds mei 2026); de oude code gaf geen koersen meer. Jaarcijfers, bronnen en koppelingen gaan mee.

## 1.11.2 (2026.11.05)
- **Koersen ook overdag:** op werkdagen rond 18:00 uur (na het sluiten van de Europese beurzen) een lichte update die alleen de koersen vernieuwt; de nachtelijke update blijft alles opnieuw maken. Onderaan Start staat wanneer de koersen voor het laatst vernieuwd zijn. Amerikaanse koersen zijn om 18:00 uur nog tussenkoersen. De modelportefeuille rekent alleen met de nachtelijke update.

## 1.11.1 (2026.11.04)
- **Overige lokale fondsen op Euronext Amsterdam** (13, zonder index): AFC Ajax, Azerion, Cabka, Ctac, Ebusco, Heineken Holding, Holland Colours, Hydratec, Morefield, NX Filtration, Royal Delft (Porceleyne Fles), Value8 en Vivoryon. Bij Markt onder *Amsterdam overig (lokaal)*. Vergelijkingsindex: de AMX. Niet opgenomen (geen koersen meer): Beter Bed, Brill, DGB, KAS Bank, Rood Testhouse; Nedsense (lege beursschil).

## 1.11 (2026.11.04)
- **Nederlandse lokale fondsen erbij: de AScX** (19 fondsen): Accsys, Acomo, Alfen, Avantium, Brunel, CM.com, Envipco, Fastned, Ferrari Group, ForFarmers, Kendrion, Nedap, NSI, PostNL, Sif, Sligro, TomTom, Vastned (noteert in Brussel) en Wereldhave. B&S Group is van de beurs gehaald. Ze staan bij Markt onder *AScX (Amsterdam smallcap)*.
- Jaarcijfers via de officiële ESEF-jaarverslagen (LEI-codes gekoppeld waar die er zijn); verder Yahoo. Bij kleine fondsen zijn er vaak minder jaren, dus vaker geen NAIC-oordeel.
- Yahoo heeft geen AScX-index: relatieve sterkte en de vergelijking met de index gaan bij deze fondsen tegen de AMX.

## 1.10.1 (2026.11.04)
- **Aandeel zoeken in plaats van de hele lijst doorlopen.** Boven de keuzelijst bij *Aankoop toevoegen* en bij *Vergelijken* staat een zoekveld: typ een deel van de naam of de beurscode en tik op een treffer (Enter kiest de eerste). De lijst blijft eronder staan.

## 1.10 (2026.11.03)
**Uw portefeuille zoals de modelportefeuille, in euro, met kosten en verkopen.**
- **Kosten met de hand:** aankoopkosten bij elke aankoop, verkoopkosten bij elke verkoop; ze tellen mee in het rendement.
- **Verkopen vastleggen:** per aankoop *Verkopen* (ook een deel), met datum, koers, kosten en het ontvangen bedrag in euro. Verkochte posities staan apart onder *Verkocht*, met het gerealiseerde resultaat. Met *Bewerken* vult u aan of verbetert u (ook een verkoop schrappen).
- **In euro:** bij dollars en ponden het betaalde bedrag in euro zoals op het afschrift (de app vult een schatting in met de ECB-koers van vandaag); de waarde nu met de ECB-koers van vandaag. Oudere aankopen zonder eurobedrag worden geschat, met een opmerking.
- **Overzicht:** waarde nu, resultaat (na kosten, met dividend), rendement, totaal ingelegd, dividend (bruto, automatisch sinds de aankoopdatum), open/verkocht, per aankoop de looptijd en het rendement per jaar.
- **Vergelijking met de index:** wat dezelfde bedragen in de eigen index deden, ook zonder dividend; grafiek van de laatste 2 jaar.
- Splitsingen na de aankoop passen het aantal automatisch aan. De tegel op Start toont de waarde en het resultaat in euro.
- Nachtelijke update: dividend en splitsingen van 12 jaar per fonds, ECB-koersen en 10 jaar indexstanden per week.

## 1.9.3 (2026.11.03)
- **Londen: koers in pence herkend.** Vult u bij een Londens aandeel een aankoopkoers in die zo'n 100 keer de huidige koers in ponden is (bijv. 94,98 terwijl de koers 0,96 GBP is), dan vraagt de app of dat pence zijn en zet de valuta op GBX. Een eerder zo ingevoerde aankoop krijgt een waarschuwing met een knop om het met één tik te verbeteren (geen −99% meer).

## 1.9.2 (2026.11.03)
- **Uitleg in de hulp, niet tussen de gegevens.** Elk scherm toont de gegevens en de conclusie; hoe het werkt, de regels en de uitkomsten van het terugrekenen staan in de hulp (het vraagteken) van dat scherm, met kopjes. Een link **ⓘ Hoe werkt dit?** bij een onderdeel opent de hulp meteen op de goede plek.
- Doorgevoerd op: Modelportefeuille (de regels), Signalen, Aandeel › Oordeel (hoe het oordeel tot stand komt, koopmoment), Koers (middellange termijn, trendsignaal, relatieve sterkte, analisten en kwartaalcijfers, korte termijn, risico), NAIC (de gids, begrippen, koersbereik), Gezondheid (kwaliteitscheck, uw beoordeling), Markt (volgorde) en Datakwaliteit.
- Blijft op het scherm: gegevens (zoals de terugrekentabel bij een oordeel), bediening (back-up, portefeuilles) en waarschuwingen bij een concreet getal. Achtergrond › De methode blijft de uitlegpagina.

## 1.9.1 (2026.11.03)
- **Modelportefeuille, derde regel: ook verkopen bij zwakkere kwaliteit.** Dezelfde aankopen als *Alle kansen*, maar een fonds wordt ook verkocht als de kwaliteit wegvalt: geen groeibedrijf meer, een verliesjaar, of een NAIC-kwaliteitstoets valt af (omzet, marge vóór belasting, rendement op eigen vermogen). Zo is te zien of verkopen bij verslechtering beter werkt dan verliezers laten staan. Ook teruggerekend vanaf 2018.
- Bij een verkoop staat de reden: verkoopzone of kwaliteit viel weg.

## 1.9 (2026.11.03)
**Modelportefeuille.** Een fictieve portefeuille die de signalen van de app automatisch volgt, om te zien hoe betrouwbaar ze over langere tijd zijn. In een eigen paarse kleur met het label *fictief*, zodat hij nooit met uw eigen portefeuille verward wordt.
- **Regels:** bij NAIC Kopen voor ongeveer € 1.000 kopen (minstens 1 aandeel), bij de verkoopzone verkopen. Uitgevoerd tegen de slotkoers van de handelsdag ná het signaal, met € 3 kosten per transactie. Dollars en ponden met de dagkoers van de ECB; dividend bruto op de ex-datum; splitsingen passen het aantal aan.
- **Twee regels naast elkaar:** alle kansen, en alleen kansen met een gunstig koopmoment.
- **Vergelijking met de index:** bij elke aankoop hetzelfde bedrag fictief in de eigen index, verkocht op hetzelfde moment.
- **Zekerheid vastgelegd:** bij elke aankoop hoe zeker de cijfers waren (Bevestigd, uit jaarverslag, indicatief), om later te zien of dat uitmaakt.
- **Elke nacht bijgewerkt** op de server, voor iedereen gelijk; aankopen en verkopen worden nooit achteraf veranderd (tak *model*).
- **Teruggerekend vanaf 2018** met dezelfde regels (wekelijkse signalen), apart en duidelijk gemarkeerd.
- Tegel op Start; scherm met resultaat in euro en procent, grafiek tegenover de index, open en verkochte posities (aantal, aankoop- en verkoopdatum, dividend, winst of verlies per aandeel, rendement per jaar) en de regels.

## 1.8 (2026.11.01)
**Meerdere portefeuilles.**
- Houd naast uw eigen portefeuille bijvoorbeeld die van een beleggingsclub bij (Portefeuille › Nog een portefeuille bijhouden). Bovenaan wisselt u met één tik; elke portefeuille heeft eigen aankopen, totalen en spreiding. Naam wijzigen en verwijderen (met bevestiging) kan ook.
- De tegel op Start toont de gekozen portefeuille en hoeveel andere er zijn. Signalen gelden voor de aandelen uit alle portefeuilles samen.
- Een back-up kan een portefeuille meenemen: Terugzetten › Toevoegen zet die er als aparte portefeuille bij; uw eigen portefeuille blijft zoals hij is. Bestaande aankopen horen automatisch bij de eerste portefeuille.
- Een aankoop van een fonds dat de app niet volgt, houdt zijn naam en zegt dat er geen koers is.

## 1.7.4 (2026.11.01)
- **Meer fondsen Bevestigd: 76 → 81**, onder meer Brenntag, Zalando en Symrise (10 of meer jaren winst per aandeel nagerekend met het eigen jaarverslag).
- Duitse jaarverslagen: het aantal aandelen wordt ook gevonden als er woorden tussen staan ("Number of Brenntag SE shares") of als de getallen op de volgende regel staan; elk jaar met een verslag wordt nagerekend, ook als dat jaar nog niet in de reeks stond.
- Alleen jaarverslagen van de groep: een enkelvoudig verslag van de moedermaatschappij (Hannover Rück 2023 bij EQS) wordt herkend en vervangen door het groepsverslag van de eigen site.
- Niet gelukt: Hannover Rück (winst per aandeel 2022 herrekend door IFRS 17, dus geen doorlopende reeks) en Merck (site weigert de download van de verslagen 2022–2023).

## 1.7.3 (2026.10.31)
- **Signalen bij een omslag op de middellange termijn:** slaat het oordeel voor de middellange termijn van een aandeel op uw volglijst of in uw portefeuille om naar positief of negatief (of daarvandaan), dan staat dat bij Signalen en telt de tegel Signalen het mee. Bijgehouden per gegevensupdate, op dit toestel.
- **Koopmoment:** bij NAIC Kopen met een negatieve middellange termijn staat een extra waarschuwing (teruggerekend −18% na 1 jaar, 16 gevallen). Getoetst of het koopmoment beter op de middellange termijn kan rusten dan op de trend: nee (NAIC Kopen + positief kwam maar 17 keer voor en deed het niet beter), dus het blijft de trend.

## 1.7.2 (2026.10.31)
- **Tabblad Koers compacter:** per laag eerst de conclusie; de onderbouwing (trendsignaal, relatieve sterkte, analisten), meer koerscijfers en het koersbereik over 10 jaar zijn dichtgeklapt.
- **Middellange termijn als geheel teruggerekend** (2016–2026, 21.105 waarnemingen met trend, relatieve sterkte en kwartaalcijfers): positief deed het na 12 maanden gemiddeld 6,9 procentpunt beter dan negatief (t 4,1; 76% van de maanden), beter dan elk onderdeel apart. Zwaarder wegen van trend en relatieve sterkte maakte het niet beter; de onderdelen blijven even zwaar.
- **Achtergrond:** nieuwe tabel met de uitkomsten van alle technische maatstaven.
- **Hulp en rondleiding** bijgewerkt: de drie termijnen en het koopmoment.

## 1.7.1 (2026.10.31)
- Het onderdeel **kwartaalcijfers tegenover de verwachting** is teruggerekend (2014–2026, 251 fondsen, 8.652 bekendmakingen). Na een verrassing van meer dan +5% deed een fonds het in de 6 maanden erna gemiddeld 1,3 procentpunt beter dan na cijfers onder de verwachting, gemeten vanaf de dag ná de bekendmaking. De regel van de app (+1 tegen −1) gaf 0,8 procentpunt na 3 maanden en 1,4 na 6 maanden. Klein maar meetbaar; de uitleg in de app zegt dat nu.

## 1.7 (2026.10.31)
**Analyse per termijn.** NAIC blijft de lange termijn (3–5 jaar); daarnaast nu de middellange en de korte termijn.
- **Tabblad Koers in drie lagen:**
  - *Middellange termijn (3–12 maanden):* één oordeel (positief, neutraal of negatief) uit vier onderdelen: trend, relatieve sterkte, **bijstellingen van de winstverwachting door analisten** (nieuw) en **kwartaalcijfers tegenover de verwachting** (nieuw). Daaronder het trendsignaal (voorheen “kortetermijnsignaal”; het terugrekenen liet zien dat het op 3–12 maanden werkt), de relatieve sterkte en de cijfers van de analisten.
  - *Korte termijn (dagen tot weken):* alleen feiten, geen signaal: de datum van de volgende kwartaalcijfers, de verwachte bandbreedte voor de komende maand, RSI en de afstand tot de top.
  - *Risico:* zoals in 1.6.1.
- Op het tabblad Oordeel staan onder het NAIC-oordeel twee regels: middellange termijn en korte termijn.
- Ook in het fondsrapport.
- Trend en relatieve sterkte zijn teruggerekend; voor de winstverwachtingen en kwartaalcijfers steunen we op onderzoek, want Yahoo bewaart die geschiedenis niet. Dat staat er ook bij.
- Technisch: de nachtelijke update haalt per fonds de bijstellingen, de verrassingen en de cijferdatum op (verwachting.py).

## 1.6.2 (2026.10.31)
- Bij Relatieve sterkte en bij Risico staat nu wat het terugrekenen (2016–2026) liet zien: het sterkste vijfde deel over 12 maanden deed het het jaar erna gemiddeld 8,7 procentpunt beter dan het zwakste vijfde deel; de afstand tot de top en de grootste daling zeiden niets over het rendement daarna.

## 1.6.1 (2026.10.31)
- **Risico en terugval** op het tabblad Koers: hoeveel de koers onder het hoogste punt van het afgelopen jaar staat, de grootste daling in 5 jaar (met de periode), de beweeglijkheid per jaar en de beta tegen de index. Ook in het fondsrapport. Informatie, telt niet mee in het oordeel.
- Technisch: het terugrekenen van het kortetermijnsignaal toetst nu ook de relatieve sterkte, de beweeglijkheid, de terugval en de beta.

## 1.6 (2026.10.31)
**Technische analyse als aanvulling op NAIC: NAIC kiest wát, het kortetermijnsignaal wannéér.**
- **Koopmoment bij NAIC Kopen.** Op het tabblad Oordeel staat bij NAIC Kopen of het moment gunstig is (koers in een stijgende trend), neutraal, of dat u beter kunt afwachten (koers nog in een dalende trend). Teruggerekend 2018–2025 deed NAIC Kopen het na 1 jaar −1,5% bij een gunstig moment tegen −15,2% bij afwachten, ten opzichte van het gemiddelde (kleine aantallen).
- Beste kansen zet de fondsen met een gunstig koopmoment bovenaan; in de lijsten, bij uw volglijst en bij de signalen staat het koopmoment erbij. De tegel Kansen telt hoeveel koopkansen een gunstig moment hebben.
- **Nieuwe koersgrafiek** op het tabblad Koers: 6 maanden of 2 jaar, met het gemiddelde van 200 dagen, de NAIC-koopzone als groene band en uw gemiddelde aankoopkoers.
- **Relatieve sterkte**: hoeveel procent het fonds het beter of slechter deed dan zijn index (AEX, DAX, S&P 500, …) over 3, 6 en 12 maanden. Ook in de regel Timing op het tabblad Oordeel en in het fondsrapport.
- Bij het kortetermijnsignaal staat nu de uitkomst van het terugrekenen (2016–2026: na 12 maanden gemiddeld 5,7 procentpunt verschil tussen gunstig en afwachten).
- Technisch: de nachtelijke update bewaart per fonds de weekkoersen van 2 jaar met het 200-daags gemiddelde, en haalt de koersen van de indices op.

## 1.5.1 (2026.10.30)
- "Made by Frans Thijssen" onderaan Start, bij Achtergrond, bij Instellingen en in de voet van het fondsrapport.
- Fondsrapport (PDF): de **managementfeiten** staan nu bij stap 2 (topman of -vrouw, bezit van bestuur en insiders, insidertransacties, aantal aandelen, governance-risico en de topbestuurders), en het **kortetermijnsignaal** met zijn vijf checks staat bij Koers.

## 1.5 (2026.10.30)
**Nieuwe indeling: van overzicht naar detail.**
- **Hoofdmenu met vijf knoppen**: Start, Markt, Volglijst, Portefeuille en Achtergrond.
- **Start is een dashboard met zes tegels** en verder niets: Portefeuille, Volglijst en Signalen (uw eigen aandelen), en Kansen, Marktbeeld en Zekerheid (de markt). Elke tegel opent één scherm.
- **Markt** voegt het marktbeeld, de beste kansen volgens NAIC en alle fondsen per index samen. Tik op een index en de lijst eronder toont die fondsen.
- **Signalen** heeft een eigen scherm (via de tegel). De cijfertabel en uw koerszones staan bij Volglijst, de spreiding per land bij Portefeuille.
- **Achtergrond**: datakwaliteit, hoe het NAIC-oordeel het in het verleden deed, de methode, hulp, instellingen en vergelijken.
- **Per aandeel vijf tabbladen**, van oordeel naar onderbouwing:
  - *Oordeel*: NAIC-oordeel met aandachtspunten, één regel timing, zekerheid en gezondheidscheck, analistenadvies en het bedrijf;
  - *NAIC*: de zes stappen, met de managementfeiten bij stap 2;
  - *Gezondheid*: de zes metingen, kentallen ter informatie en uw eigen onderzoek (beoordeling en checklist);
  - *Koers*: koers en timing;
  - *Cijfers*: zekerheid, jaarcijfers, ontbrekende cijfers invullen en bronnen.
  Het tabblad Verdiepen is opgegaan in Gezondheid (uw beoordeling en checklist), NAIC (de managementfeiten, bij stap 2) en Cijfers (ontbrekende cijfers).
- **Terug** brengt u naar het scherm waar u vandaan kwam (bijv. "‹ Markt").
- Oude links blijven werken.

## 1.4.1 (2026.10.29)
- **Fondsrapport (Afdrukken / PDF) bijgewerkt** met de recente aanpassingen in de app:
  - de NAIC-gids in **zes stappen**, met stap 2 *Evaluatie van het management* (winstmarge, rendement op eigen vermogen en schuld t.o.v. totaal kapitaal);
  - de **aandachtspunten uit de gezondheidscheck** onder "Wat betekent dit?";
  - de uitkomst van het **terugrekenen** (stand 28 oktober);
  - het **datakwaliteitslabel** (Uit jaarverslag, Twee bronnen eens, Indicatief) bij niet-bevestigde fondsen;
  - gezondheidscheck-woorden (Gezond/Zwak) in plaats van Kopen/Vermijden, en geen "bèta" meer.

## 1.4 (2026.10.29)
- **Nieuw: Management: feiten** op het tabblad Verdiepen, boven uw eigen beoordeling. Per fonds: wie de topman of -vrouw is, hoeveel aandelen bestuur en insiders bezitten, aan- en verkopen door insiders in de afgelopen 12 maanden (met het aantal personen), hoe het aantal aandelen in 5 jaar veranderde (inkoop of uitgifte), het rendement op eigen vermogen aan begin en eind van 5 jaar, en de governance-scores van ISS (audit, bestuur, beloning, rechten van aandeelhouders). Bij elke regel staan bron en datum; ontbreekt iets, dan staat er "onbekend".
- Alleen feiten, geen oordeel: het blok verandert het NAIC-oordeel, de gezondheidscheck en uw eigen score niet.
- Insidertransacties zijn er vooral voor Amerikaanse en Britse fondsen. Bij Britse fondsen tellen ook kleine maandelijkse aankopen via personeelsregelingen mee; dat staat erbij.
- Technisch: de nachtelijke update haalt de bestuurders, het bezit en de governance-scores uit de Yahoo-bedrijfsinfo die al werd opgehaald, plus één extra aanroep per fonds voor de insidertransacties. Gecontroleerd op echte gegevens van 13 fondsen in de VS, Nederland, Duitsland, Frankrijk en het VK. Nieuwe controle in de inspectie-workflow: `MANAGEMENT` gevolgd door tickers.

## 1.3 (2026.10.29)
- **Nieuw: kortetermijnsignaal** op het tabblad Koers, voor wie het moment van kopen wil kiezen. Vijf vaste checks op de dagkoersen: koers boven het gemiddelde van 200 dagen, gemiddelde van 50 dagen boven dat van 200 dagen (met sinds hoeveel handelsdagen), koers hoger dan 6 maanden geleden, MACD boven de signaallijn en RSI onder 70. Uitkomst: **Gunstig moment** (4 of 5), **Neutraal** (2 of 3) of **Afwachten** (0 of 1). Ontbreekt een check, dan staat er "Onvoldoende gegevens" in plaats van een gok.
- Het signaal staat volledig los van het NAIC-oordeel en de gezondheidscheck en verandert die niet. Bij een koers ouder dan 7 dagen wordt het niet getoond.
- Technisch: de nachtelijke update berekent nu ook MACD (12, 26, 9), het rendement over 126 handelsdagen en de leeftijd van de laatste kruising van de gemiddelden, uit dezelfde dagkoersen als voorheen. Gecontroleerd tegen een onafhankelijke berekening.

## 1.2.2 (2026.10.28)
- **De zes metingen zijn nu een gezondheidscheck, geen tweede koopadvies.** Het NAIC-oordeel (Kopen, Neutraal, Vermijden) is het enige advies. De zes metingen zeggen hoe het bedrijf ervoor staat: **Gezond**, **Gemengd** of **Zwak** (zelfde berekening als eerder Kopen/Neutraal/Vermijden).
- Bij het NAIC-oordeel staan nu de **aandachtspunten**: elke ongunstige meting als "Let op" (bijv. goedkoop volgens NAIC, maar hoge schuld). Geen aandachtspunten? Dan staat dat er ook.
- Beste kansen: alleen nog volgens NAIC (de keuze App/Beide is weg). In lijsten heet de tweede chip nu "Check".

## 1.2.1 (2026.10.28)
- **Terugrekenen opnieuw gedaan** met de verbeterde cijfers (2642 fonds-peildata, 2018–2025). Uitkomst: NAIC Kopen deed het in deze periode niet beter dan gemiddeld (na 1 jaar −6,3%, na 3 jaar +1,7%; 113 gevallen). Bij "Hoe deed dit oordeel het in het verleden?" staan nu deze cijfers en een eerlijke uitleg. De eerdere toets (25 okt, 75 gevallen, +4,5%) was te klein.
- Technisch: alle automatische taken draaien vast op Ubuntu 24.04; een wankele schermtest is stabiel gemaakt; het terugrekenen gebruikt geen recente kwartaalwinst meer (dat zou vooruitkijken zijn).

## 1.2 (2026.10.28)
- **Kwaliteitsbewaker**: de nachtelijke update vergelijkt elke nacht de kerngetallen (fondsen met jaarcijfers, Bevestigd, ≥ 6 jaar winst per aandeel, verse koersen, officiële cijfers) met de vorige run. Bij een duidelijke daling volgt een waarschuwing met de fondsen die iets kwijtraakten; bij een ernstige daling blijven de gegevens van gisteren staan.
- **Europese fondsen naar Bevestigd**: de oudere (pdf-)jaarverslagen van Nederlandse, Franse en Britse fondsen worden nu ook gelezen op aantal aandelen en nettowinst. Een jaar telt als nagerekend als het verslag zelf de winst per aandeel bevestigt (winst per aandeel × aantal aandelen = nettowinst uit hetzelfde verslag), ook als het cijfer zelf van Yahoo of uit uw aanlevering komt. Samen met de jaren die de officiële controle al onderbouwde, kan zo een reeks van 10 jaar ontstaan.

## 1.1.5 (2026.10.28)
- Winst per aandeel uit de eigen jaarverslagen nu ook voor Hannover Rück (13 jaar), Rheinmetall (13), adidas (6) en Daimler Truck (4), en daarmee narekenen waar dat kan.
- Dividendcontrole: bij de Duitse fondsen staat bij Bronnen hoeveel jaren het dividend van Yahoo klopt met het jaarverslag.
- Elk voorjaar worden de nieuwe Duitse jaarverslagen automatisch opgehaald en verwerkt.

## 1.1.4 (2026.10.28)
- Meer Duitse fondsen met winst per aandeel uit de eigen jaarverslagen: Infineon (11 jaar), Zalando (12), Munich Re (15), Continental (8, was 4), Siemens (11, was 9). Eén ontbrekend verslag in een reeks wordt overbrugd; bij Henkel telt het preferente aandeel; een onleesbaar decimaalteken in de pdf wordt hersteld.
- Veiligheid: een reeks uit de jaarverslagen wordt niet gebruikt als een jaar meer dan 15% afwijkt van Yahoo Finance, en een onzinwaarde (meer dan 20× de middelste) valt weg.
- Narekenen telt nu ook de officiële ESEF-jaren mee (winst per aandeel × aantal aandelen uit de tekst van het verslag = nettowinst).

## 1.1.3 (2026.10.28)
- Lezer van de Duitse jaarverslagen verbeterd: bij gewone én preferente aandelen (BMW) de winst per gewoon aandeel; getallen uit een andere kolom en losse tekst tellen niet mee. Daardoor nu ook winst per aandeel uit de jaarverslagen voor Deutsche Börse (12 jaar) en Symrise (10 jaar), en BMW 12 jaar (was 8).
- Narekenen vindt de nettowinst nu ook in de winst-en-verliesrekening en de kerncijfers (o.a. Merck, Siemens, RWE, MTU), niet alleen naast het aantal aandelen.

## 1.1.2 (2026.10.28)
- Narekenen van de Duitse winst per aandeel ook met de nettowinst uit hetzelfde jaarverslag (binnen 1%), en ook met de vergelijkende (soms herziene) cijfers uit het verslag van het jaar erna. Daarmee worden meer jaren nagerekend; o.a. BASF en RWE kunnen Bevestigd worden.

## 1.1.1 (2026.10.28)
- Start leest nu van groot naar klein: na uw eigen aandelen het blok **Kansen in de markt**, eerst het marktbeeld per index en direct daaronder de beste kansen. De tegel Kansen springt naar dat blok.

## 1.1 (2026.10.28)
- **Duitse fondsen nagerekend**: de winst per aandeel uit de pdf-jaarverslagen wordt nagerekend met het gemiddeld aantal aandelen uit hetzelfde verslag: winst per aandeel × aandelen moet (binnen 1,5%) uitkomen op de nettowinst uit een andere bron (Yahoo, of uw aanlevering voor oudere jaren). Zijn de laatste 10 jaren allemaal nagerekend, dan krijgt het fonds het label Bevestigd. Bij Bronnen staat per fonds hoeveel jaren kloppen.

## 1.0.1 (2026.10.28)
- **ADR's**: Shell (SHEL) en AstraZeneca (AZN) staan genoteerd als Amerikaans aandeelbewijs (ADS). Eén Shell-ADS is twee gewone aandelen, één AstraZeneca-ADS een half. De winst per aandeel wordt nu omgerekend naar winst per ADS, zodat koers en winst over hetzelfde gaan: de K/W (ook bij de zes metingen) en de kwartaalwinst kloppen nu. De NAIC-koerszones veranderen niet (daar viel het verschil tegen elkaar weg). Novartis is 1 : 1.

## 1.0 (2026.10.27)
- **Eerste volwaardige versie**: geen “beta” meer.
- **Zekerheid van de cijfers dichtbij**: bij elk fonds is het label (Bevestigd, Uit jaarverslag, Twee bronnen eens, Indicatief) bovenaan aan te tikken en leidt naar Bronnen, dat nu begint met een kwaliteitskaart: label en waarom, jaren winst per aandeel en uit welke bron, actuele winst, tweede bron, correcties en aanvullingen.
- **Start**: vierde tegel “Zekerheid van de cijfers” (hoeveel fondsen een NAIC-oordeel hebben, hoeveel uit officiële jaarverslagen, met een gekleurde balk); tikken opent Datakwaliteit.
- **Fondsen**: keuze “Zekerheid van de cijfers” (officieel, alleen bevestigd, minstens twee bronnen eens, alleen indicatief) in plaats van alleen “bevestigd”.
- Uitleg bij indicatieve cijfers en cijfers uit het jaarverslag bijgewerkt: het NAIC-oordeel rekent er gewoon mee (vanaf 4 jaar winst per aandeel).

## 2026.10.27-beta.98
- Winst van de laatste 4 kwartalen alleen als die binnen een factor 2 van de laatste jaarwinst ligt (was 3): voorzichtiger bij grote eenmalige posten of een andere aandelenbasis.

## 2026.10.27-beta.97
- **Actuele winst**: NAIC rekent de huidige K/W en de verwachting nu vanaf de winst per aandeel van de laatste 4 kwartalen (Yahoo Finance), als die recenter is dan het laatste boekjaar, in dezelfde valuta en binnen een factor 2 van de jaarwinst. In stap 4 van de gids staat welk vertrekpunt gebruikt is.
- **Uitschieters buiten de groeitrend**: een jaar dat meer dan een factor 1,5 van de trendlijn ligt (eenmalige winst of last) telt niet mee in de groei, zoals NAIC voorschrijft (hoogstens 2 jaren, minstens 5 blijven over). Stap 1 van de gids noemt welke jaren.
- **Twee bronnen eens**: een indicatief fonds waarvan de eigen winst per aandeel in minstens 5 jaar overeenkomt met uw tweede bron krijgt dat label en telt iets zwaarder mee.
- **Nieuwe pagina Datakwaliteit** (link onderaan Start en bij Fondsen): per soort gegevens het aantal fondsen, hoeveel klopt met de tweede bron, wat gecorrigeerd en aangevuld is, en een filterbare lijst per fonds.

## 2026.10.27-beta.96
- **Valutawissel**: bij bedrijven die van rapportagevaluta wisselden (Compass, Diageo, Rentokil: van ponden naar dollars) vervangen aangeleverde cijfers in de huidige valuta het hele oude jaar, zodat de reeks in één valuta loopt. Het aanvulsjabloon vraagt die jaren opnieuw, met het huidige cijfer in de opmerking. Bij Bronnen staat welke jaren vervangen zijn.

## 2026.10.27-beta.95
- Correctie met de tweede bron strenger: als bewijs tellen alleen de eigen cijfers van de app (nettowinst, aantal aandelen), nooit aangeleverde, want die komen vaak uit dezelfde tweede bron (zo werd Merck 2016 ten onrechte aangepast). Een splitsing wordt nu ook herkend als één jaar ernaast uit de toon valt (Aena 2022–2024).

## 2026.10.27-beta.94
- **Winst per aandeel hersteld met de tweede bron**, alleen waar de eigen cijfers van de app het aantonen: (1) een splitsing die niet verwerkt was (oudere jaren steeds met dezelfde factor anders, nettowinst en laatste jaar kloppen, aantal aandelen veranderde met die factor, bijv. Aena); (2) nettowinst ÷ aantal aandelen geeft het cijfer van de tweede bron en niet dat van de app (bijv. Cellnex). Klopt de app, dan blijft alles staan (bijv. Shell, Tesco). Nooit bij bevestigde fondsen. Bij Bronnen staat per jaar de oude en nieuwe waarde; het fonds heet dan “Indicatief”.

## 2026.10.27-beta.93
- **Tweede bron**: bij Bronnen staat per fonds hoe de cijfers van de app overeenkomen met een tweede bron die u aanlevert (tabblad Controle van het aanvulsjabloon): hoeveel cijfers kloppen en een tabel met de afwijkingen (ook “andere eenheid”). Er wordt niets vervangen.
- Aanvulsjabloon, tweede ronde: ontbrekende jaren krijgen de valuta waarin het bedrijf rapporteert; bij cijfers die vorige keer niet gebruikt zijn staat in een opmerking welk getal en waarom (andere valuta, factor 10). Een nieuwe aanlevering komt bij de vorige; per cijfer wint de nieuwste.

## 2026.10.27-beta.93
- **Afdrukken / PDF per fonds.** Bij elk aandeel staat bovenaan de knop “Afdrukken / PDF”. Die opent een overzichtelijk rapport van een paar A4’tjes met alles over het fonds: het NAIC-oordeel met de vijf stappen en waarom elke stap wel of niet doorgaat, de koopprijs, “Wat betekent dit?” in gewone taal, de koersband over 5 jaar met de koers van nu, de volledige berekening (met de formule onder elk getal), de groeigrafiek, de jaarcijfers van 10 jaar, de zes metingen met hun rekenwerk, alles ter informatie (ook uw eigen invoer), koers, analisten, de status en bronnen van de gegevens, het bedrijf en de begrippenlijst. Met “Afdrukken of bewaren als PDF” kiest u een printer of bewaart u het als PDF, ook op de telefoon. Het rapport rekent met precies dezelfde cijfers en regels als de app.
## 2026.10.26-beta.92
- **Door u aangeleverde jaarcijfers verwerkt** (het teruggestuurde aanvulsjabloon, vooral EODHD). 15.727 cijfers bij 320 fondsen. Regels: alleen lege plekken worden gevuld, een officieel cijfer (SEC, ESEF, jaarverslag) of een Yahoo-cijfer wordt nooit vervangen; alleen in dezelfde valuta als de jaarcijfers; een cijfer dat meer dan een factor 10 afwijkt van het jaar ernaast (andere eenheid) vervalt; winst per aandeel moet kloppen met nettowinst ÷ aandelen (Londense pence omgerekend naar ponden). Winst per aandeel wordt alleen aangevuld bij fondsen met minder dan 6 jaar eigen winst per aandeel; die fondsen heten dan “Indicatief”. Bij Bronnen staat per fonds wat er is aangevuld en wat niet gebruikt is.
- Het label “Indicatief (Yahoo)” heet nu “Indicatief”: de bron kan Yahoo Finance of uw eigen aanlevering zijn.

## 2026.10.26-beta.91
- **NAIC-gids in zes stappen**: 1 Visuele analyse van de groei, 2 Evaluatie van het management (marge vóór belasting, rendement op eigen vermogen en nu ook de schuldgraad), 3 Koers/winst-geschiedenis, 4 Verwachte hoge en lage koers, 5 Risico en rendement (zone en 3 : 1), 6 Verwacht totaalrendement. Het officiële deel 4 van het formulier is zo in twee stappen gesplitst, zoals het meestal wordt uitgelegd. Ook de uitleg bij het oordeel en de hulp spreken nu van stappen.

## 2026.10.26-beta.90
- **NAIC-gids in de vijf delen van de Stock Selection Guide**, in dezelfde volgorde als het NAIC-formulier: 1 Groei, 2 Management (winstmarge vóór belasting en rendement op eigen vermogen), 3 Koers/winst-geschiedenis (met relatieve waarde), 4 Risico en beloning (verwachte hoge en lage koers, zones, 3 : 1) en 5 Vijfjaarspotentieel (totaalrendement, PAR, koopprijs). Elk deel begint met de vraag die het beantwoordt en toont de uitkomst van de toets. Voorheen stonden er vier eigen stappen die niet op de NAIC-indeling aansloten. Uw eigen koerszones staan nu onder deel 4; de nettomarge onder “Aanvullend”.

## 2026.10.26-beta.89
- Het blok **Rekenvoorbeeld** onder de NAIC-gids is weggehaald. Het rekende met eigen aannames (standaard 10% rendement) naast de NAIC-gids, die al de koopprijs volgens de NAIC-regels (15%) geeft; twee antwoorden naast elkaar was verwarrend. Uw eigen koerszones blijven.

## 2026.10.26-beta.88
- **Stippen in een kleurschaal van donkergroen naar rood.** De zes metingen tonen nu ook hoe sterk ze zijn: donkergroen ✓ gunstig, lichtgroen ✓ licht gunstig, half groen en half rood = neutraal, lichtrood ✗ licht ongunstig, rood ✗ ongunstig. Een lege ring blijft: geen gegevens. Het oordeel zelf en de chips (Kopen, Neutraal, Vermijden) zijn niet veranderd.

## 2026.10.26-beta.87
- **Start is nu een overzicht (cockpit).** Bovenaan drie tegels: Portefeuille (waarde en rendement), Actie bij uw aandelen (koop- of verkoopzone, kwaliteit loopt terug) en Kansen (aantal NAIC Kopen, en hoeveel daarvan onder hun koopprijs). Tik op een tegel om in te zoomen.
- **Marktbeeld**: per index een gekleurde balk met de verdeling Kopen, Neutraal, Vermijden en zonder oordeel. Tik op een index en Fondsen opent met die index.
- **Beste kansen** staat als eigen blok (de vijf sterkste). Het grote blok “van … aandelen bevestigd” is een korte regel onderaan geworden.

## 2026.10.25-beta.86
- Bij de koopprijs staat nu ook de koers van nu (bijv. “Kopen onder 156,89 USD · Koers nu 100,00 USD: 36,3% onder de koopprijs”). In de lijsten: “Koers 100,00 · 8% boven koopprijs 92,50”.

## 2026.10.25-beta.85
- **Eenvoudige en uitgebreide weergave.** In Instellingen kiest u Eenvoudig (per aandeel het NAIC-oordeel, de vijf stappen, de koopprijs en één zin uitleg; in de lijsten zonder de zes stippen) of Uitgebreid (alles, zoals tot nu). Per toestel bewaard. Ook mee te geven in de link: <code>?weergave=eenvoudig</code>, handig om de app met iemand anders te delen. Bij een aandeel kunt u met “Alle details tonen” terug naar uitgebreid.
- **Hoe vers zijn de cijfers?** Onder het oordeel staat tot welk boekjaar de cijfers lopen (en hoe zeker ze zijn) en van welke dag de koers is, met een waarschuwing als het jaarverslag over het laatste boekjaar nog ontbreekt of de koers verouderd is.

## 2026.10.25-beta.84
- **Waarom dit oordeel, in één oogopslag**: onder het NAIC-oordeel de vijf stappen als vinkjes: groeibedrijf, goed bedrijf, koopzone, 3 : 1 en 15% per jaar. ✓ klopt, ✗ klopt niet, lege ring = onbekend.
- **Koopprijs: “Kopen onder …”**: de hoogste koers waarbij alle NAIC-prijsregels kloppen, met hoe ver de koers er nu boven of onder zit en welke regel de grens bepaalt. Alleen bij een groeibedrijf zonder afgevallen kwaliteitstoets. In de lijsten staat “x% boven koopprijs” of “Onder koopprijs”; Fondsen kan sorteren op afstand tot de koopprijs en de volglijst op “Dichtst bij koopprijs” (een wachtlijst).
- **Stevig of op het randje**: of het oordeel hetzelfde blijft als de groei 2 procentpunt lager of hoger uitvalt.
- Woordenlijst en hulp aangevuld (koopprijs, stevig of op het randje).

## 2026.10.25-beta.83
- **Bij het NAIC-oordeel: hoe deed dit oordeel het in het verleden?** Uitklapbaar onder het oordeel van elk aandeel: het teruggerekende rendement over 2018–2025 voor Kopen, Neutraal en Vermijden (na 1 en 3 jaar, ten opzichte van het gemiddelde van alle fondsen), met het eigen oordeel gemarkeerd en de kanttekeningen erbij (uitschieters, korte periode, geen voorspelling).

## 2026.10.25-beta.82
- **Tabblad NAIC voor elk aandeel met een NAIC-oordeel.** De gids in stappen (groei, rendement op eigen vermogen, marge, K/W-geschiedenis, koerszones en rekenvoorbeeld) verscheen alleen bij 10 jaar bevestigde winst per aandeel, terwijl het NAIC-oordeel op Overzicht ook bij cijfers uit een jaarverslag of van Yahoo staat. Nu verschijnt de gids bij minstens 4 jaar winst per aandeel, met bovenaan hoe zeker de cijfers zijn. Uw eigen koerszones worden met de koers vergeleken zodra die vers is en in dezelfde valuta staat als de jaarcijfers. Het label bij de plek in het koersbereik blijft voorbehouden aan bevestigde gegevens.

## 2026.10.25-beta.81
- **Oudere omzet, winst vóór belasting, nettowinst en eigen vermogen uit Duitse jaarverslagen.** Bij DAX-fondsen kwamen deze cijfers alleen van Yahoo (4 jaar), waardoor NAIC vaak niet kon toetsen of omzet en winst gelijk op groeien en of marge en rendement standhouden. Nu worden ze uit dezelfde pdf-jaarverslagen gelezen (tot 15 jaar), met dezelfde controle over de verslagen heen. Een reeks wordt alleen gebruikt als hij in de gedeelde jaren klopt met Yahoo (binnen 5%); een Yahoo-cijfer wordt nooit vervangen. Onder andere BMW, Beiersdorf, Brenntag, Volkswagen, Henkel, Mercedes-Benz, MTU, Zalando en Symrise. Op het tabblad Bronnen staat welke cijfers zijn aangevuld.

## 2026.10.25-beta.80
- **Rondleiding vernieuwd** (5 stappen): welkom, het oordeel volgens NAIC, waar de cijfers vandaan komen (Bevestigd, Uit jaarverslag, Indicatief), volgen en signalen, en uw gegevens. Opnieuw te bekijken via Hulp.
- **Hulp bijgewerkt** op alle pagina's: NAIC als hoofdoordeel, signalen en “nieuw sinds de vorige update”, eigen groeiverwachting, relatieve waarde en verwacht rendement, cijfers uit pdf-jaarverslagen en van Yahoo. De pagina Hulp legt het oordeel nu stap voor stap uit, met de uitkomst van het terugrekenen en de kanttekening daarbij.
- **Woordenlijst uitgebreid**: NAIC, koop-/houd-/verkoopzone, opwaarts tegen neerwaarts (3 : 1), totaalrendement, relatieve waarde, verwacht gemiddeld rendement (PAR) en Bevestigd/Uit jaarverslag/Indicatief. Verouderde begrippen eruit.
- Onderhoud: GitHub Actions bijgewerkt (geen verouderde onderdelen meer), en bij elke wijziging draaien nu automatisch alle tests.

## 2026.10.25-beta.79
- **CaixaBank met 5 jaar winst per aandeel** (2021–2025). CaixaBank zet de winst per aandeel niet als getal in zijn digitale (ESEF) jaarverslag; de app leest die nu uit de tabellen van het leesbare verslag zelf en controleert de jaren met het vergelijkende cijfer in het verslag erna.
- **Winst per aandeel van Yahoo als laatste redmiddel**: bij een fonds met officiële cijfers maar zonder één bruikbaar jaar winst per aandeel (o.a. Visa, dat de winst alleen per aandelenklasse meldt) neemt de app die van Yahoo Finance over. Het fonds heet dan “Indicatief (Yahoo)”; omzet, kasstroom en balans blijven uit de officiële bron. Op het tabblad Bronnen staat dat erbij.
- Onderzocht maar (nog) niet bruikbaar: de verslagen van de andere Italiaanse en Spaanse banken staan maar deels bij de Europese verzamelplaats, of hun tabellen zijn als plaatjes of losse tekstblokken opgemaakt; bij Iberdrola, Air France-KLM en Vodafone spreekt de tekst de getagde cijfers tegen. Die blijven buiten de reeks.

## 2026.10.25-beta.78
- **Veel meer Europese fondsen met een winstreeks van 5 tot 10 jaar.** Bij ongeveer 50 fondsen kon de app het aantal aandelen maar voor de laatste paar jaar nagerekenen, en gebruikte daardoor maar 2 tot 5 jaar winst per aandeel, terwijl de jaarverslagen samen een langere, onderling controleerbare reeks gaven. Nu wint de langste reeks zolang er minder dan 6 jaar is nagerekend. Onder andere L'Oréal en Pernod Ricard (8 jaar), BP (10), National Grid, WPP, Experian, Barclays, Rio Tinto, LSEG, Haleon, Bunzl, Philips en KBC.
- Tesla: de kwartaalcijfers voor het bevestigen van een splitsing worden alleen nog gebruikt als de jaarcijfers het niet kunnen (bij Tesla gaf de preciezere datum een onterechte afwijzing).

## 2026.10.25-beta.77
- **Honeywell weer met 10 jaar bevestigde winst per aandeel.** Honeywell voegde in juni 2026 aandelen samen (1 nieuw voor 2 oud). Die samenvoeging stond alleen in een kwartaalbericht en werd daarom afgewezen, waardoor Honeywell geen enkel bruikbaar jaar had. Nu bevestigt de app een recente splitsing of samenvoeging ook met kwartaalcijfers: het kwartaal van vóór de samenvoeging staat in het eerste kwartaalbericht erna opnieuw, met precies dubbele winst per aandeel. Alle jaren worden omgerekend naar de nieuwe aandelen en zijn onafhankelijk nagerekend.
- **Meer Europese reeksen over jaarverslagen heen.** Als twee jaarverslagen dezelfde winst noemen maar een andere winst per aandeel, kan dat alleen door een ander aantal aandelen (bonusaandelen, splitsing) of een schaalfout in het bestand komen. Bij een zuivere verhouding (bijvoorbeeld 1 op 10, of x100) rekent de app de oudere jaren nu om; een willekeurige verhouding blijft een stopteken. Nieuw of langer: Air Liquide (7 jaar), AB InBev (6), Cellnex (5), Aviva (4), Engie, National Grid, GSK, Michelin, RELX, Standard Chartered, Umicore en Veolia.
- **Herstel brug over een ontbrekend jaarverslag**: een eerdere omrekening (bonusaandelen in een later jaar) geldt nu ook voor de jaren vóór het gat. Een duidelijke toename van het aantal aandelen (7–12%) zonder bewijs is geen brug meer: dat kunnen onbewezen bonusaandelen zijn (Prysmian valt daardoor terug).

## 2026.10.25-beta.76
- **Uw eigen groeiverwachting in het NAIC-oordeel.** Op de NAIC-kaart van elk aandeel kunt u, zoals in de echte Stock Selection Guide, zelf de verwachte groei van de winst per aandeel invullen. Het oordeel, de koerszones en het totaalrendement rekenen dan daarmee; de historische trend blijft ter vergelijking zichtbaar. Leeg laten = de app neemt de trend (hoogstens 15%). Wordt bewaard op dit toestel en zit in de back-up.
- **NAIC deel 3 en 5 vollediger** (ter informatie, telt niet mee in het oordeel):
  - **Relatieve waarde**: K/W nu gedeeld door de gemiddelde K/W van 5 jaar. NAIC ziet het liefst 85–110%; daarboven is het aandeel duur ten opzichte van de eigen geschiedenis.
  - **Verwacht gemiddeld rendement (PAR)**: het rendement per jaar als de K/W over 5 jaar op het gemiddelde staat, plus dividend.
- **Tweede bron voor de winst per aandeel uit pdf-jaarverslagen**: per jaar vergeleken met Yahoo Finance (binnen 5%). Op het tabblad Bronnen staat in hoeveel jaren het klopt en welke jaren afwijken.

## 2026.10.25-beta.75
- Nog drie DAX-fondsen met winst per aandeel uit de eigen jaarverslagen: BMW (8 jaar), E.ON (5) en Mercedes-Benz (4). Samen nu 18 DAX-fondsen. Voor Munich Re, adidas, DHL, Rheinmetall, Vonovia en enkele andere is nog geen bruikbaar verslag gevonden.

## 2026.10.25-beta.74
- **Signalen op Start.** Bij de aandelen in uw portefeuille en op uw volglijst ziet u wanneer ze volgens NAIC in de **koopzone** of **verkoopzone** staan, of wanneer de **kwaliteit terugloopt** (omzet draagt de winst niet, marge of rendement daalt). Ook in de portefeuille en de volglijst zelf staat bij elk aandeel het NAIC-oordeel met het signaal.
- **Nieuw sinds de vorige update.** Welke fondsen sinds de vorige gegevensupdate die u zag naar NAIC Kopen of Vermijden gingen (uw eigen aandelen altijd). De app onthoudt dat alleen op dit toestel; er is geen server of abonnement voor nodig.
- **Meer Duitse jaarverslagen gelezen.** De uitlezer begrijpt nu ook meerjarenoverzichten (5 jaar op één regel), gewone winst per aandeel als er geen verwaterde staat, en kiest bij twijfel de lezing die aansluit op het oudere verslag. Ontbreekt een verslag, dan vult het meerjarenoverzicht van een later verslag dat jaar. Nieuw: Bayer (10 jaar), Merck (11), Heidelberg Materials (11), Brenntag (12), Deutsche Telekom (6) en Continental (4); langer: RWE (13) en Siemens (9). Samen nu 15 DAX-fondsen.
- Herstel: de regel onder een aandeel op de volglijst kreeg per ongeluk de opmaak van de knop “Volgen”.

## 2026.10.25-beta.73
- **Herstel: winst per aandeel uit Duitse jaarverslagen kwam niet in de app.** Bij fondsen zonder officiële bron hergebruikte de nachtelijke update de cijfers van de vorige nacht in plaats van Yahoo opnieuw op te halen, waardoor de jaarverslagcijfers niet werden toegepast. Nu wordt Yahoo eerst geprobeerd; alleen als dat mislukt blijven de vorige cijfers staan, en ook dan komen de jaarverslagcijfers erbij.

## 2026.10.25-beta.72
- **Winst per aandeel uit Duitse jaarverslagen (pdf).** Duitse bedrijven leveren geen ESEF-bestanden bij filings.xbrl.org; daarom leest de app nu de gerapporteerde verwaterde winst per aandeel uit de jaarverslagen zelf (via de IR-sites / EQS). Elk jaar wordt gecontroleerd met het vergelijkende cijfer in het volgende verslag; past dat niet, dan stopt de reeks.
- Nieuw met een reeks van minstens 4 jaar: BASF (12 jaar), Beiersdorf (12), Allianz (11), Volkswagen (11), Fresenius Medical Care (10), Siemens (7), MTU Aero Engines (7), RWE (5) en Scout24 (4). Daarmee kan NAIC voor deze fondsen rekenen met een langere groeitrend en K/W-geschiedenis.
- Deze cijfers heten “uit jaarverslag” (gerapporteerd, niet nagerekend). Omzet, kasstroom en balans blijven indicatief (Yahoo Finance). Op het tabblad Bronnen staan per jaar het verslag, de pagina en een link.
- Bij Volkswagen is het de winst per gewoon aandeel (preferente aandelen krijgen € 0,06 meer).

## 2026.10.25-beta.71
- **Het oordeel volgt nu de NAIC-regels.** Bovenaan elk aandeel staat het NAIC-oordeel (Stock Selection Guide); de zes metingen van de app (kasstroom, schuld, groei, K/W, trend, rust) staan eronder als *aanvullend* en tellen niet mee. Ook Kansrijk (standaard NAIC), de fondsenlijst (standaard gesorteerd op NAIC) en de volglijst zetten NAIC voorop.
- **NAIC deel 5 toegevoegd: totaalrendement.** Koersstijging tot de verwachte hoge koers plus het gemiddelde dividendrendement (5 jaar) moet minstens 15% per jaar zijn (geld verdubbelen in 5 jaar). Haalt een aandeel in de koopzone dat niet, dan is het hoogstens Neutraal. Een onbekend dividend telt als 0% (voorzichtig).
- Tabblad Bronnen: bij winst per aandeel uit pdf-jaarverslagen staan de gebruikte verslagen (boekjaar, pagina, link). Wordt zichtbaar zodra die cijfers er zijn.

## 2026.10.25-beta.70
- **Brug over een ontbrekend jaarverslag.** Bij 35 Europese bedrijven ontbreekt één ESEF-jaarverslag in de reeks (ook bij de bron, filings.xbrl.org). Het jaar erna staat wel als vergelijkend cijfer in het volgende verslag, maar er was geen gedeeld jaar om te controleren of beide op hetzelfde aantal aandelen rekenen. Nu wordt dat gecontroleerd met het aantal aandelen uit beide verslagen: ongeveer gelijk → de reeks loopt door; een zuivere splitsingsfactor → omgerekend; anders stopt de reeks zoals voorheen. Minstens één kant moet een gerapporteerd aantal aandelen hebben (bij Air France, met een samenvoeging van aandelen in 2023, blijft de reeks daarom gesplitst).
- Gevolg: langere reeksen voor o.a. Saint-Gobain, Hermès, Bureau Veritas, DiaSorin, Eurofins en ICG; nieuw met een bruikbare reeks: Amplifon, Prysmian, Acciona en Logista.
- Alle jaarcijfers worden bij de eerstvolgende nachtelijke update opnieuw opgehaald.

## 2026.10.25-beta.69
- **NAIC compleet met deel 1 en 2 van de Stock Selection Guide** (“Is het een goed bedrijf?”), zichtbaar op de NAIC-kaart:
  - **Groeien omzet en winst gelijk op?** De omzet moet groeien en de winst per aandeel mag niet meer dan 10 procentpunt per jaar sneller groeien; anders komt de winstgroei uit hogere marges of minder aandelen en houdt die meestal niet lang aan.
  - **Management: marge vóór belasting en rendement op eigen vermogen** over 5 jaar stabiel of stijgend (helling van de lijn). Bij banken en verzekeraars tellen omzet en marge niet; bij heel klein eigen vermogen (veel inkoop van eigen aandelen, zoals Home Depot) zegt het rendement niets en wordt het niet getoetst.
  - Valt een toets af, dan geeft NAIC hoogstens Neutraal: NAIC koopt alleen een goed bedrijf.
- **Groei als trendlijn**, zoals NAIC hem tekent (rechte lijn door alle jaren, hoogstens 10), in plaats van van eerste naar laatste jaar. Eén ingezakt jaar zoals 2020 weegt zo veel minder.
- Op de cijfers van 22 oktober: NAIC-oordeel bij 210 fondsen (14× Kopen, 79× Neutraal, 117× Vermijden). NAIC is daarmee bewust streng.
- Nieuw hulpmiddel voor ontwikkeling: **terugrekenen** (`hulp/terugrekenen.py` en `.js`, workflow “Terugrekenen”): wat zeiden de app en NAIC op vroegere peildata en wat deed de koers daarna.

## 2026.10.24-beta.68
- **NAIC als tweede oordeel naast dat van de app.** Bij elk aandeel staan nu twee oordelen: dat van de app (zes metingen) en dat volgens de NAIC Stock Selection Guide, automatisch berekend met voorzichtige aannames:
  - groei: historische groei van de winst per aandeel (laatste 5 jaar), hoogstens 15% per jaar; minder dan 5% is geen NAIC-groeibedrijf (Vermijden);
  - gemiddelde hoge en lage K/W van de laatste 5 jaar; ongewone jaren (eenmalige lasten, K/W boven 60) worden weggelaten, zoals NAIC voorschrijft;
  - verwachte hoge koers over 5 jaar en lage koers (laagste winst per aandeel van 5 jaar × lage K/W), met drie zones: kopen, houden, verkopen;
  - Kopen: koers in de koopzone met minstens 3 : 1 opwaarts tegen neerwaarts; verkoopzone: Vermijden; anders Neutraal.
- **Waar te zien**: een NAIC-kaart op het Overzicht van elk aandeel (groei, gemiddelde K/W, verwachte koersen, zones, opwaarts tegen neerwaarts, verwacht rendement per jaar), een NAIC-chip naast het oordeel in Fondsen en Kansrijk, sorteren op “NAIC-oordeel”, en bij Kansrijk de keuze **App · NAIC · Beide**. Eigen aannames blijven mogelijk op het tabblad NAIC.
- Op de cijfers van 22 oktober: een NAIC-oordeel bij 188 fondsen (36× Kopen, 57× Neutraal, 95× Vermijden); bij 16 fondsen zeggen app en NAIC allebei Kopen. Zonder NAIC-oordeel vooral door minder dan 4 jaar vergelijkbare winst per aandeel.
- Het label bij de plek in het koersbereik heet nu “Onderin, ruim opwaarts / Midden / Bovenin”, om verwarring met het NAIC-oordeel te voorkomen.

## 2026.10.24-beta.67
- **Meer winst per aandeel uit de Europese jaarverslagen.** Bij veel fondsen bleef de winst per aandeel buiten beeld, omdat de jaarverslagen onderling niet aansloten. De koppeling over de jaren is verbeterd, met het gemiddelde aantal aandelen uit de rapporten als ijkpunt (winst ÷ winst per aandeel moet daarbij passen):
  - **Tagfouten hersteld**: een macht van tien of een verkeerd minteken in de getagde waarde (3i in pence als ponden; Poste Italiane 1.483.000 i.p.v. 1,483; Solvay en Fagron een factor 100; ook Logista, Greggs en Generali, maar daar zijn nog te weinig jaren voor een reeks). Het minteken volgt dat van de winst.
  - **Bonusaandelen en splitsingen**: alleen omgerekend als winst en aantal aandelen dat bevestigen (Veolia, Nexi). Een verschil zonder die bevestiging (bijv. een herrekening naar alleen voortgezette activiteiten) stopt de reeks, zoals voorheen.
  - **Kleine herzieningen** (tot 6%): het nieuwste cijfer telt.
  - Winst per aandeel uit alleen voortgezette activiteiten als laatste terugval (zoals al bij SEC-bedrijven).
  - Minimum voor een reeks uit het jaarverslag: 4 jaar (was 5), gelijk aan wat de meting Groei nodig heeft.
- Gevolg op de cijfers van 22 oktober: 34 fondsen extra met winst per aandeel uit het jaarverslag, waaronder BNP Paribas, AXA, Engie, Safran, Veolia, Poste Italiane, UniCredit, Redeia, D'Ieteren, Solvay, 3i, Antofagasta, IHG, Prudential en Sainsbury's. Groei bekend bij 184 fondsen (was 153), K/W bij 253 (was 223), een oordeel bij 308 (was 296).
- Deze cijfers zijn gerapporteerd, niet onafhankelijk nagerekend; ze krijgen nooit het label Bevestigd.
- Alle jaarcijfers worden bij de eerstvolgende nachtelijke update opnieuw opgehaald.

## 2026.10.24-beta.66
- **Ontbrekende investeringen aangevuld.** Veel Europese bedrijven geven hun investeringen in hun ESEF-jaarverslag op onder een eigen begrip in plaats van het standaardbegrip, soms in het Frans of Spaans (Air Liquide: “AcquisitionDimmobilisationsCorporellesEtIncorporelles…”, Wolters Kluwer: “CapitalExpenditure”). Die zijn voor 54 bedrijven per bedrijf nagekeken en vastgelegd (`esef_investeringen.json`, met de indiening per jaar). Waar een bedrijf de investeringen in delen opgeeft, worden die opgeteld (KPN: software + overige materiële + overige immateriële activa; Vopak: groei + onderhoud + immaterieel). Daarnaast een iets breder standaardbegrip als terugval (IFRS: materiële en immateriële vaste activa samen; SEC: PaymentsToAcquireProductiveAssets, o.a. Amazon, Nvidia, Visa, PepsiCo, Home Depot). Bij elk aangevuld cijfer staat welk begrip is gebruikt.
- Gevolg op de cijfers van 22 oktober: vrije kasstroom bekend bij 275 fondsen (was 188); na de nachtelijke update komen er ongeveer tien Amerikaanse bij. Fondsen met een oordeel: 296 (was 272).
- **Banken en verzekeraars beter herkend**, ook zonder melding in de gegevens: geen omzet (alleen rente- of premie-inkomsten) en verplichtingen van minstens 80% van de bezittingen. Voor hen telt rendement op eigen vermogen in plaats van vrije kasstroom, en schuldgraad vervalt. Eerder kregen onder meer ABN AMRO, NN, Aegon, BNP Paribas, Barclays en HSBC ten onrechte een ongunstige schuldgraad.
- Alle jaarcijfers worden bij de eerstvolgende nachtelijke update één keer opnieuw opgehaald, zodat de aanvulling overal doorwerkt.
- Vastgoedfondsen: de investeringen tellen alleen materiële en immateriële vaste activa, niet de aankoop van vastgoedbeleggingen (WDP, Aedifica, Montea), zodat de definitie gelijk blijft.

## 2026.10.24-beta.65
- **Geen dubbeltellingen meer: het oordeel rust op zes metingen die elkaar niet overlappen.** Op de 347 fondsen is nagemeten hoe sterk de methoden samenhangen. Een deel bleek grotendeels hetzelfde te meten (bijvoorbeeld trend van 200 dagen en momentum 0,79; nettomarge en rendement op eigen vermogen 0,54; koers/winst en dividendrendement 0,59), waardoor zulke kenmerken dubbel telden. Het oordeel gebruikt nu alleen: vrije kasstroom (banken: rendement op eigen vermogen), schuldgraad (nieuw: verplichtingen ÷ bezittingen), groei van de winst per aandeel, koers/winst, trend van 200 dagen en rust (volatiliteit). Grootste onderlinge samenhang: 0,26. Alle zes tellen even zwaar.
- **Oordeel in de woorden van NAIC: Kopen, Neutraal of Vermijden.** Kopen bij een gemiddelde vanaf +0,5 (duidelijk gunstig), Vermijden vanaf −0,25, daartussen Neutraal. Pas een oordeel bij minstens 4 van de 6 metingen (instelbaar onder Instellingen). Het NAIC-label op de plek in het koersbereik heet nu ook Kopen in plaats van Positief.
- **Meningen tellen niet mee.** Uw eigen beoordeling, de kwaliteitscheck en het advies van analisten staan erbij ter informatie. Een ontbrekend cijfer dat u zelf invult (een feit uit het jaarverslag) vult wel de bijbehorende meting aan.
- **Duidelijk wat ontbreekt.** Per aandeel staat “5 van 6 metingen”, met per meting de waarde en de bron, of in gewone woorden waarom ze ontbreekt (“de investeringen staan niet in de jaarcijfers”). Onder Fondsen staat voor alle fondsen samen per meting hoeveel er beschikbaar zijn en wat het vaakst ontbreekt.
- **Analisten van Yahoo Finance** (ter informatie): gemiddeld advies, aantal analisten en gemiddeld koersdoel, met de kanttekening dat analisten gemiddeld optimistisch zijn.
- Balans en kasstroom tellen nu ook bij bedrijven waarvan de winst per aandeel nog niet bevestigd is (een aandelensplitsing zonder bewijs raakt alleen de winst per aandeel). Daardoor hebben meer fondsen een oordeel uit jaarcijfers.
- Andere kentallen (marge, Piotroski, Altman, Magic Formula, dividend, omzetgroei, regelmaat, trend 50 dagen, momentum, RSI, plek in het bereik) blijven zichtbaar onder “Ter informatie”, per onderwerp.
- De regelknoppen (NAIC, Kwaliteit, Trendvolger) van beta.64 zijn vervangen door het ene oordeel; Kansrijk toont de aandelen met Kopen. Op de cijfers van 22 oktober: 78× Kopen, 161× Neutraal, 33× Vermijden, 75 zonder oordeel (te weinig metingen).

## 2026.10.23-beta.64
- **Vijf vragen per aandeel in plaats van één totaaloordeel.** Elk aandeel krijgt vijf antwoorden: *Is het een goed bedrijf?* (rendement, marge, kasstroom, schuld, Piotroski, Altman), *Groeit het?* (omzet- en winstgroei, regelmaat), *Is de prijs aantrekkelijk?* (K/W, Magic Formula, dividend, plek in het koersbereik), *Hoe staat de koers ervoor?* (trends, RSI, momentum, schommelingen) en *Wat vindt u zelf?* (uw kwaliteitscheck en beoordelingen). Per vraag: gunstig (✓), neutraal (=), ongunstig (✗) of te weinig gegevens (lege ring). Een sterk bedrijf met een hoge prijs blijft zo zichtbaar, in plaats van weg te vallen in één gemiddelde.
- **Duidelijk waar het advies vandaan komt.** Op het aandeelscherm staat per vraag een kaart met elk cijfer dat meetelt, of het gunstig of ongunstig is, en de bron: gecontroleerd, uit jaarverslag (met boekjaar), koersdata (met datum), indicatief (Yahoo) of uw eigen invoer. Wat nog onbekend is staat erbij. Bij banken staat welke methoden niet van toepassing zijn; die tellen niet mee.
- **Kansrijk volgens een regel die u kiest**: NAIC (goed bedrijf, groeit, prijs gunstig), Kwaliteit voor een redelijke prijs, Trendvolger of Alle vragen. Te kiezen met knoppen bij Kansrijk en bij Fondsen; de keuze wordt onthouden. Fondsen sorteert eerst op wie aan de regel voldoet.
- **Over het bedrijf**: korte beschrijving, sector, hoofdkantoor, oprichtingsjaar en website, uit Wikipedia (CC BY-SA) en Wikidata (CC0), met bronvermelding. Beschikbaar voor 323 van de 347 fondsen; gekoppeld via LEI of SEC-nummer, de rest op naam en nagekeken. De sector staat ook in de lijsten.
- Instellingen: “Minimale onderbouwing per vraag” (standaard 40%) vervangt “Minimale dekking”.
- Volglijst en aankopen “op signaal” bewaren nu de vijf antwoorden en de regel van dat moment. Oudere momentopnames blijven leesbaar.

## 2026.10.22-beta.63
- **Fout hersteld in de automatische uitlezer (zat in beta.62).** Bij boekjaren die niet op 31 december eindigen (bijvoorbeeld DCC, maart) en bij Britse documenten met een afwijkende publicatiedatum werd het tweede jaar uit een jaarverslag soms een jaar te vroeg vastgelegd. DCC stond daardoor ten onrechte op 10 bevestigde jaren met verkeerde oudere cijfers. Het tweede jaar komt nu uit de jaartallenkop van de tabel zelf. Een winst per aandeel of winst van precies 0 telt niet meer. Controle achteraf: alle 184 automatisch uitgelezen jaren die ook getagd in een ESEF-rapport staan, komen daarmee overeen.
- **Londense fondsen met de hand afgemaakt** (BAE Systems, DCC, Marks & Spencer, Smiths, St. James's Place, BP), met letterlijke tekst en pagina uit de officiële jaarverslagen. Een Brits jaarverslag dat bij een ESEF-rapport hoort, staat nu onder hetzelfde kenmerk, zodat winst per aandeel en aantal aandelen in één indiening te vinden zijn.
- **Nu volledig bevestigd (10 jaar): BAE Systems, DCC (nu met de juiste cijfers), Imperial Brands, Marks & Spencer en Smiths**, naast Coca-Cola HBC en Glencore. Computacenter en St. James's Place 9 jaar (voor 2016 staat geen jaarverslag op naam in het Britse register), BT 7. Volledig bevestigd: 66. Bevestigde jaren in Londen opgeteld: 194 → 221.
- Niet gelukt: BP (de jaarverslagen taggen ook de winst per ADS met hetzelfde begrip, waardoor het jaar 2020 dubbelzinnig blijft).

## 2026.10.22-beta.62
- **Fondsen: compacte filterbalk.** Zoekveld bovenaan, daaronder index, weergave en sortering naast elkaar zonder losse kopjes, en het vinkje voor bevestigde cijfers. De uitleg over de woorden staat nu onder de lijst. Op een telefoon begint de lijst daardoor ongeveer een half scherm hoger.
- **Londense jaarverslagen uit het officiële Britse register** (FCA National Storage Mechanism) met de nieuwe hulpworkflow 'Britse jaarverslagen ophalen (ontwikkeling)': 430 jaarverslagen (boekjaren 2015-2021) van 83 Londense fondsen opgehaald, als tekst bewaard met publicatiedatum en officiële link.
- **Automatische uitlezer verbeterd** (`hulp/pdf_uitlezen.py`): winst per aandeel in pence of cents, Britse tabellen met winst en gewone/verwaterde winst per aandeel op één regel, kolommen gewoon/verwaterd per jaar, labels die over twee regels lopen, toelichtingsnummers voor de getallen, html-tabellen met één cel per regel, en de orde van grootte van het aantal aandelen uit de ESEF-jaren als controle (duizenden of miljoenen). Nog steeds alleen vastgelegd als beide jaren op de cent kloppen en er precies één combinatie past. Test op de met de hand gelezen Nederlandse jaarverslagen: 40 van 40 uitgelezen jaren juist (was 33), geen enkele fout.
- **Nu volledig bevestigd (10 jaar): Coca-Cola HBC, DCC en Glencore.** Ook vooruit: Computacenter 9 jaar, BT 8, Imperial Brands 6. Volledig bevestigd van 59 naar 62; niets achteruit.
- Gebroken boekjaren van 52/53 weken (bijv. Marks & Spencer) krijgen de echte periode uit de ESEF-cijfers.

## 2026.10.22-beta.61
- **Nieuw menu-onderdeel Fondsen** (vervangt Zoeken): alle aandelen per index gegroepeerd (AEX, AMX, BEL 20, CAC 40, DAX, FTSE 100, IBEX 35, FTSE MIB, Verenigde Staten), per groep het aantal fondsen en het aantal met een positief oordeel. Standaard staan per index de vijf meest kansrijke bovenaan, met “Alle tonen” voor de rest. Kies “Eén lijst” om alle fondsen samen te rangschikken.
- **Sorteren op kansrijkheid**: eerst positief, dan neutraal, dan vermijden, dan te weinig gegevens; binnen elke groep de hoogste score, gewogen met de onderbouwing. Ook te sorteren op naam, plek in het koersbereik, afstand tot het gemiddelde, winst- en omzetgroei, marge en opwaarts tegen neerwaarts. Zoeken op naam of beurscode en filteren op index of alleen bevestigde cijfers blijven.
- **Start opgeruimd**: de lange lijst met alle aandelen en het blok “Interessante aandelen” zijn weg. Het dashboard toont de 8 kansrijkste, met een knop naar Fondsen. De cijfertabel staat er alleen nog voor uw eigen volglijst.
- **Duidelijkere woorden bij het oordeel.** Een oordeel heeft twee delen: het oordeel zelf (positief, neutraal, vermijden: wat de cijfers samen zeggen) en de onderbouwing (goed, redelijk, beperkt of zwak onderbouwd: hoeveel van de mogelijke gegevens bekend is). Dit vervangt “stevig / redelijk / voorlopig / zeer voorlopig”, dat naast “voorlopig oordeel” verwarrend was. Uitleg onder “Wat betekenen positief, neutraal, vermijden en onderbouwd?” bij Kansrijk en Fondsen.

## 2026.10.22-beta.60
- **Aantal aandelen uit de tekst van de ESEF-rapporten 2020-2025, nu ook buiten Nederland** (Londen, Parijs, Madrid, Milaan, Brussel, Frankfurt): 231 fondsen automatisch uitgelezen met dezelfde controle (winst / aandelen = gemelde winst per aandeel op de cent; hetzelfde jaar in twee rapporten gelijk). De uitlezer kent nu ook Franse, Spaanse, Italiaanse en Duitse labels en Europese getalnotatie (1 234 567 en 25,13).
- Resultaat (bevestigde jaren, opgeteld): Londen 3 → 176, Parijs 43 → 80, Madrid 20 → 71, Milaan 25 → 41, Brussel 27 → 40, Frankfurt 13 → 17. Voorbeelden: Coca-Cola HBC, Qiagen, Endesa, Bureau Veritas en argenx 7 jaar; Saint-Gobain, Thales, Naturgy, Glencore, BT en Informa 6. Niets achteruit.
- **Nieuw: Franse jaarverslagen uit het officiële Franse register** (info-financiere.gouv.fr, open data van de AMF/DILA), met hulpworkflow 'Franse jaarverslagen ophalen (ontwikkeling)'. Alleen documenten waarin de winst per aandeel staat; per jaar automatisch uitgelezen en alleen vastgelegd als winst / verwaterd aantal aandelen de gemelde winst per aandeel geeft en er precies één passende combinatie is. Getest op de met de hand gelezen Nederlandse jaarverslagen: 33 van 33 uitgelezen jaren juist, de rest niet uitgelezen. Vastgelegd voor o.a. LVMH, Air Liquide, Capgemini, Dassault Systèmes, L'Oréal, Orange, Pernod Ricard (gebroken boekjaar juni), Publicis en Société Générale.
- Nog geen extra fondsen met tien jaar: voor de meeste Franse fondsen staan de volledige jaarverslagen van vóór 2020 niet in dat register (alleen persberichten), en Duitse ESEF-rapporten staan nauwelijks in de openbare database.

## 2026.10.22-beta.59
- **AMX, stap 2: jaarverslagen 2015-2019 uit het AFM-register.** Per jaar winst per aandeel, teller en verwaterd aantal aandelen met de hand gelezen en vastgelegd met AFM-kenmerk, pagina en tekst; elk jaar nagerekend (winst / aandelen = gemelde winst per aandeel).
- **Nu volledig bevestigd (10 jaar): Aalberts, AMG, Arcadis, BAM, Corbion, Flow Traders, Heijmans, SBM Offshore, Signify, TKH, Van Lanschot Kempen en Vopak.** Basic-Fit 9 jaar (beursgang 2016: aantal aandelen +25%, dus 2016 buiten de reeks). Volledig bevestigd van 47 naar 59; niets achteruit, geen bestaande EPS gewijzigd.
- Let op: AMG en SBM Offshore rapporteren in dollar, de koers is in euro. De winst per aandeel is bevestigd, maar koers-winstverhouding en dergelijke worden (zoals bij andere fondsen met twee valuta) niet berekend.
- Bewust niet: Pharming (rapporteert sinds 2020 in dollar, daarvoor in euro: geen vergelijkbare reeks), Fugro en HAL (aangepaste aantallen door claimemissie en stockdividend), Theon, CSG, CVC, Havas, Allfunds, CTP en InPost (te korte historie of andere valuta).
- AFM-hulpscript zoekt nu ook op oude bedrijfsnamen (Philips Lighting, Aalberts Industries, Van Lanschot) en vult de index aan in plaats van te overschrijven.

## 2026.10.22-beta.58
- **AMX toegevoegd (Amsterdamse midcaps, 25 fondsen)** volgens de Euronext-herzieningen tot en met juni 2026 (september 2026: geen wijzigingen). Nieuw in de app o.a. Arcadis, BAM, Basic-Fit, Corbion, CTP, Flow Traders, Fugro, HAL, Heijmans, Pharming, Signify, TKH, Van Lanschot Kempen, Vopak, Allfunds, AMG, Air France-KLM, Fagron, Galapagos, Havas, Theon en CSG. Filter 'AMX (Amsterdam midcap)' in de keuzelijst.
- **AEX bijgewerkt naar de huidige samenstelling:** CVC, InPost, WDP, SBM Offshore en Aalberts erbij; Randstad staat sinds maart 2026 in de AMX.
- **Aantal aandelen uit de tekst van de ESEF-rapporten 2020-2025** voor de nieuwe fondsen (zelfde controle als bij de AEX, nu ook voor Nederlandstalige verslagen en tabellen waarin de winst in miljoenen staat; afgeronde aantallen zoals '27 miljoen' tellen automatisch niet mee). Met de hand aangevuld: Arcadis, BAM, Heijmans, TKH, Van Lanschot Kempen, Vopak, Aalberts, Basic-Fit.
- Resultaat (bevestigde jaren): Vopak 7, Van Lanschot Kempen 7, Signify 7, AMG 6, Arcadis 6, Basic-Fit 6, Corbion 6, Flow Traders 6, Heijmans 6, Pharming 6, SBM Offshore 6, TKH 6, BAM 5, Aalberts 5, WDP 5, CTP 4. Tien jaar vraagt de jaarverslagen 2016-2019 uit het AFM-register (volgende stap).
- Een getagd ESEF-feit dat hetzelfde getal is maar afgerond (127.626.000 tegenover 127.626.399 in de tekst) maakt een document niet meer ongeldig.
- Nog geen jaarcijfers: Theon en CSG (geen ESEF-rapporten in de openbare database), InPost (rapporteert in zloty), Fugro en HAL (aangepaste aantallen door claimemissie/stockdividend).

## 2026.10.22-beta.57
- **AEX, stap 2: jaarverslagen 2016-2019 uit het AFM-register.** De jaarlijkse financiële verslagen die beursfondsen bij de AFM deponeren, opgehaald via de nieuwe hulpworkflow 'AFM-jaarverslagen ophalen (ontwikkeling)' (één officiële bron, met de echte deponeringsdatum). Per jaar winst per aandeel, teller en verwaterd aantal aandelen met de hand gelezen en vastgelegd met AFM-kenmerk, pagina en tekst; elk jaar nagerekend.
- **Nu volledig bevestigd (10 jaar): Heineken, NN, Wolters Kluwer, ASM, Randstad en ABN AMRO.** KPN 9 jaar (2018: KPN meldt 0,06 terwijl winst / aandelen 0,053 geeft). Volledig bevestigd van 41 naar 47; niets achteruit, geen bestaande EPS gewijzigd.
- **Schaalfouten in getagde winst per aandeel hersteld met bewijs:** alleen als de getagde waarde niet past bij winst / aandelen uit hetzelfde rapport en precies één macht van tien dat wel op de cent doet (Randstad 2020/2021: 1.610.000 → 1,61; AkzoNobel 2021/2022: 0,0446 → 4,46). Vastgelegd in `eenheid_correcties`. AkzoNobel van 4 naar 6 jaar.
- Teller voor de verwaterde winst per aandeel telt ook als enige winstcijfer van een jaar (pdf-jaarverslagen die alleen die teller noemen).
- Bewust niet gedaan: AkzoNobel 2016-2019 (samenvoeging van aandelen in 2019), IMCD 2016-2019 (verwaterde winst per aandeel met aangepaste teller, hoger dan de gewone), ArcelorMittal (cijfers in dollar, koers in euro).

## 2026.10.22-beta.56
- **AEX, stap 1: aantal aandelen uit de tekst van de ESEF-rapporten 2020-2025.** Automatisch uitgelezen en per getal gecontroleerd (winst / aandelen = gemelde winst per aandeel op de cent; een getal mag maar bij één jaar passen; hetzelfde jaar in twee rapporten moet gelijk zijn), aangevuld met de hand waar het automatisch niet lukte (KPN, NN, Randstad, AkzoNobel, ABN AMRO). Ook de teller na aftrek van coupons/eeuwigdurende obligaties waar het bedrijf die gebruikt (ABN AMRO, KPN, NN). Alles met bron in `jaarverslag_bronnen.json`.
- Resultaat (bevestigde jaren): ABN AMRO 0→6, Adyen 0→7, KPN 0→6, NN 0→6, Wolters Kluwer 0→6, Randstad 0→5, AkzoNobel 0→4, ASR 0→3, ASM 2→7, Eni 9→10 (nu volledig bevestigd). Volledig bevestigd van 40 naar 41. Niets achteruit, geen bestaande EPS gewijzigd.
- **Fout hersteld: teller per jaarverslag.** De controle koos het type winst (winst voor aandeelhouders of totale winst) voor het hele bedrijf; bij ASM (winst voor aandeelhouders pas vanaf 2025 getagd) vielen daardoor alle oudere jaren weg. Nu per jaarverslag.
- **Tagfout in valuta hersteld:** Wolters Kluwer tagde de winst per aandeel 2025 als dirham (AED) terwijl het hele rapport in euro is. Alleen als een rapport voor alle bedragen één valuta heeft en alleen de per-aandeelbedragen in een andere, verder ongebruikte valuta staan, wordt dat gecorrigeerd en vastgelegd (`eenheid_correcties`).
- Gevonden en bewust niet gerepareerd: schaalfouten in ESEF-rapporten (winst per aandeel ×1.000.000 bij ASR 2022 en Randstad 2021, ×100 bij AkzoNobel 2021); die jaren worden niet bevestigd.
- Nog niet gelukt (complexe aandelenstructuur of beperkte historie): Aegon, BE Semiconductor, DSM-Firmenich, Exor, Prosus, RELX, Universal Music Group.

## 2026.10.22-beta.55
- **Proef: cijfers uit officiële jaarverslagen die niet machineleesbaar zijn** (nieuw `jaarverslag_bronnen.py` en register `jaarverslag_bronnen.json`). Voor Ahold Delhaize zijn uit de pdf-jaarverslagen 2017 en 2019 de verwaterde winst per aandeel, de winst en het gewogen aantal verwaterde aandelen over 2016-2019 vastgelegd, en uit de tekst van de ESEF-rapporten 2021-2025 het aantal verwaterde aandelen (staat daar niet getagd). Per getal: document, pagina en oorspronkelijke tekst. Eén keer uitgelezen, nooit opnieuw opgehaald; een officieel getagd ESEF-feit wordt nooit overschreven en een afwijkend getal maakt het hele document ongeldig. De bestaande controle beslist daarna.
- Resultaat Ahold Delhaize: van 0 naar 9 bevestigde jaren (2017-2025), elk jaar nagerekend (winst / aandelen = gemelde winst per aandeel). 2016 valt buiten de reeks door de fusie met Delhaize (aantal aandelen +24%). Tien jaren zijn voor Ahold Delhaize dus pas haalbaar vanaf boekjaar 2026.
- **Verwaterde teller (IFRS):** de winst voor de verwaterde winst per aandeel (inclusief terugboeking van preferent dividend) telt als tweede teller.
- **Aandelenreeks na een fusie:** springt het aantal aandelen in een ouder jaar (fusie), dan geldt de controle voor de langste stabiele reeks tot en met het nieuwste jaar, in plaats van alles te blokkeren. Een sprong in het nieuwste jaar blokkeert nog steeds. Linde 7 jaar (na Praxair), Stellantis 5 (na FCA/PSA), Eni 9, ook Capgemini, Renault en Diageo krijgen bevestigde jaren. Niets achteruit, geen bestaande EPS gewijzigd.
- Hulpmiddel voor ontwikkeling: workflow 'Jaarverslagen ophalen (ontwikkeling)' zet officiële pdf-jaarverslagen op de aparte tak `jaarverslagen`.
- Nieuw: `test_jaarverslag_bronnen.py` (6 tests) en een test voor de aandelenreeks.

## 2026.10.21-beta.54
- **Gewone winst per aandeel als laatste terugval:** meldt een bedrijf voor een boekjaar geen verwaterde winst per aandeel, maar wel de gewone (ABN AMRO e.a. zonder opties of converteerbare leningen, waar beide gelijk zijn), dan wordt die gebruikt. Ook 'gewoon en verwaterd' in één cijfer telt nu als verwaterd. Het dossier meldt bij 'Let op' voor welke jaren de gewone winst per aandeel is gebruikt (`eps_gewoon` per jaar). De herberekening beslist daarna nog steeds: bij merkbare verwatering blijft een jaar onbewezen.
- ABN AMRO, Inditex, Leonardo en Naturgy krijgen een winstreeks (niveau 'Uit jaarverslag', met K/W-historie); argenx van 5 naar 7 en Montea van 4 naar 5 bevestigde jaren. Niets achteruit, geen bestaande EPS gewijzigd.
- Splitsingscontrole: per jaar maar één uitwijkbegrip, nooit twee door elkaar.

## 2026.10.21-beta.53
- **Londen in ponden:** Yahoo geeft Londense koersen in pence (GBX). De update deelt koersen en koershistorie nu door 100 (een vaste eenheid, geen wisselkoers) en de app toont en rekent Londense aandelen in ponden (GBP). Daardoor krijgen Londense bedrijven die in ponden rapporteren voor het eerst een K/W, dividendrendement, koersbereik op jaarbasis en scoremodellen. Bedrijven die in dollars rapporteren (Shell, BP, AstraZeneca, HSBC, Diageo) houden verschillende valuta en blijven zonder K/W: daarvoor zou een wisselkoers nodig zijn.
- Dividenden van Londense aandelen staan bij Yahoo meestal in pence, soms al in ponden: per uitkering vastgesteld aan de hand van de koers van die dag.
- Controle blijft: geeft Yahoo voor Londen geen pence op, dan komt er geen koers.
- **Portefeuille en volglijst:** aankopen en momentopnamen die eerder in pence (GBX) zijn ingevoerd tellen gewoon mee (1 pond = 100 pence). Bij het invoeren van een Londense aankoop staat een hint om GBX te kiezen als uw bank de koers in pence geeft.
- Nieuw: `test_londen.py` (4 tests) en een JavaScript-test voor de portefeuille.

## 2026.10.21-beta.52
- **Winst voor gewone aandeelhouders als tweede teller:** reproduceert de vaste teller (nettowinst) de gemelde EPS niet, dan mag een andere officiële teller uit hetzelfde jaarverslag het bewijs leveren: winst na preferent dividend (US-GAAP) of winst toerekenbaar aan gewone aandeelhouders (IFRS, na AT1-coupons). Alleen als die de gemelde EPS binnen 0,4% oplevert. De vaste volgorde blijft, dus bij ING en Sanofi (beta.32) verandert niets. JPMorgan en Santander nu volledig bevestigd (10 jaar), Eni van 4 naar 7 jaar. Volledig bevestigd van 38 naar 40; niets achteruit.
- **Totale schulden afgeleid** voor bedrijven die ze niet zelf melden (Amazon, Walmart, Coca-Cola, Eli Lilly, Merck, Amgen, Oracle, Thermo Fisher, Nike, Disney, AbbVie, Honeywell): balanstotaal min eigen vermogen (inclusief minderheidsbelang) min tijdelijk eigen vermogen, alle onderdelen uit hetzelfde jaarverslag en alleen als de balans sluit. 116 jaren extra. Controle bij bedrijven die het wel zelf melden: 421 van 427 jaren binnen 0,5%, de rest binnen 3% (posten tussen schuld en eigen vermogen onder ongebruikelijke namen). Dit voedt o.a. Altman Z en de schuldratio.
- Goedgekeurde bedrijven worden één keer opnieuw opgehaald als de rekenregels voor de extra kentallen veranderen (`EXTRA_VERSIE`), zodat nieuwe kentallen niet maanden op zich laten wachten door 'opslaan en afblijven'.

## 2026.10.21-beta.51
- **Terugval op het gewone gewogen aantal aandelen** als het verwaterde aantal in een jaarverslag ontbreekt (US-GAAP en IFRS). De herberekening vergelijkt nog steeds met de gemelde verwaterde EPS, dus dit lukt alleen als verwatering verwaarloosbaar is (minder dan 0,4%). Exxon Mobil nu volledig bevestigd (10 jaar, gelijk aan het jaarverslagarchief); IMCD en Montea krijgen 5 en 4 bevestigde jaren, argenx 5. Volledig bevestigd van 37 naar 38; niets achteruit.
- Vastgesteld: bij 237 van de 258 Europese (ESEF-)bedrijven staat het aantal aandelen niet in het machineleesbare deel van het jaarverslag (alleen als tekst in de toelichting, gecontroleerd bij onder meer Ahold Delhaize). Voor die bedrijven is onafhankelijk narekenen van de EPS uit de ESEF-gegevens niet mogelijk; zij houden niveau 'Uit jaarverslag'.

## 2026.10.21-beta.50
- **Splitsingen uit de jaarverslagen in de EPS-controle:** als opeenvolgende jaarverslagen de winst per aandeel én het aantal aandelen met dezelfde eenvoudige factor herwerken, telt dat nu als splitsing of samenvoeging, ook als het bedrijf het niet als splitsing tagt. De controle bevestigt de gebeurtenis daarna nog onafhankelijk met de EPS van vóór en na. Gevonden: Mastercard 10:1 (2014) en de samenvoeging van Unilever (8 nieuwe voor 9 oude aandelen, 2025). Unilever had daardoor een niet-vergelijkbare reeks (oude EPS te laag, bv. 2017: 2,14 in plaats van 2,41); dat is hersteld. Alleen de EPS die verschuift (zoals bij een nieuwe boekhoudregel) telt níet als splitsing.
- **Tesla:** splitsingen in verliesjaren worden nu bevestigd (-4,92 -> -0,98 bij de 5:1 van 2020); dezelfde splitsing die de SEC onder veel latere datums herhaalt, blokkeert niet meer. Zes jaren bevestigd met de juiste EPS (2019: -0,33 op huidige basis). Ook strenger: bewijs dat even goed bij 'geen verschil' past telt niet als bevestiging, en dezelfde splitsing onder twee datums met hetzelfde bewijsvenster wordt nooit dubbel toegepast.
- **Ontbrekend oudste jaar blokkeert niet meer alles:** ontbreekt in het oudste jaar (vaak buiten het dossier) de EPS of het aantal aandelen, dan geldt de controle voor de aaneengesloten reeks daarna. Een gat in het midden of in het nieuwste jaar blokkeert nog steeds. Onder meer LVMH, Philips, argenx, Eni, Unibail.
- **Afronding:** een herberekende EPS die minder dan 0,4% van de gemelde afwijkt, telt als consistent (Johnson & Johnson 2023: 13,7295 tegen 13,72). Een splitsing of schaalfout geeft altijd een veel groter verschil.
- Resultaat (offline nagerekend op de SEC- en ESEF-gegevens van 21 oktober): volledig bevestigd van 35 naar 37 (Johnson & Johnson, Unilever), Mastercard van 4 naar 9 jaar, Tesla van 0 naar 6, 26 andere aandelen krijgen bevestigde jaren; geen enkel aandeel gaat achteruit en geen enkele EPS van een al bevestigd aandeel verandert.
- Splitsingen in de app als '4-voor-1' of '8-voor-9 (samenvoeging)'.
- Hulpmiddel voor ontwikkeling: workflow 'SEC-bestanden ophalen (ontwikkeling)' zet de SEC-bestanden op de aparte tak `ontwikkeldata` (alleen handmatig te starten, raakt de app niet).
- Nieuw: `test_eps_beta50.py` (14 tests).

## 2026.10.21-beta.49
- **Jaarverslagarchief in twee lagen** (nieuw `jaarverslag_archief.py`). Laag 1: elk SEC-jaarverslag (10-K, 20-F, 40-F en correcties) wordt per verslag precies zoals gerapporteerd bewaard in `archief/sec/<CIK>/` en daarna nooit meer aangepast. Geeft de SEC later andere cijfers voor een verslag dat al bewaard is, dan blijft het archief staan en komt er een melding. Laag 2 wordt elke run opnieuw uit laag 1 berekend: de winst per aandeel per boekjaar op de huidige aandelenbasis.
- **Melding bij een nieuw jaarverslag:** wat het nieuwe verslag over eerdere jaren zegt, wordt vergeleken met wat er al stond. Splitsing (winst per aandeel en aantal aandelen met dezelfde eenvoudige factor), schaalcorrectie (aantal ×1000 of ×1.000.000, winst per aandeel gelijk) of herwerking (al het andere). Staat per aandeel in `status.json` onder `archief` (`nieuwe_meldingen`; de terugblik bij de eerste opbouw apart).
- **Tweede berekening van de winst per aandeel:** laag 2 wordt naast de bestaande controle gelegd (`archief.eps_controle`). Proef met NVDA (17 jaarverslagen): 10 van 10 jaren gelijk, beide splitsingen (4:1 in 2021, 10:1 in 2024, de laatste niet als splitsing getagd) en de schaalwissel in het verslag van 2012 gevonden. Het archief verandert niets aan de bestaande controle of het label-slot.
- **Opslaan en afblijven:** een volledig bevestigd bedrijf wordt niet meer elke 30 dagen opnieuw opgehaald, maar pas wanneer een nieuw jaarverslag mogelijk is (vanaf 390 dagen na het laatste boekjaareinde, dan wekelijks tot het er is) en anders uiterlijk na 90 dagen.
- **Minder SEC-verkeer:** binnen een run wordt elk SEC-bestand één keer opgehaald (voorheen tot drie keer per bedrijf, en de SEC-tickerlijst bij elk bedrijf opnieuw).
- Nachtelijke update: het archief wordt tussen runs bewaard in de gratis GitHub-cache. Raakt die cache kwijt, dan wordt het archief bij de volgende run opnieuw opgebouwd uit de SEC (er gaat niets verloren; meldingen van die opbouw tellen als terugblik).
- Nieuw: `test_jaarverslag_archief.py` (15 tests). Opmerking: `test_bouw_webdata.py` en `test_boekjaar_en_miljoenen.py` draaien niet omdat `apple_like_fixture.py` niet in de repository staat (was al zo vóór deze versie).

## 2026.10.21-beta.48
- **Indicatieve jaarcijfers van Yahoo Finance** voor bedrijven zonder officiële bron (vooral de Duitse): nieuw `yahoo_jaren.py`. Minimaal 4 boekjaren; kenmerk 'Indicatief (Yahoo)' in plaats van 'Bevestigd'; geen NAIC-label, geen koersdoel en een lager gewicht (0,5) in het totaalbeeld. Twijfelgevallen vervallen: winst per aandeel voor een aandelensplitsing, sprongen in de EPS die niet bij de winst passen, onbekende verslagvaluta (dan geen K/W). Banken krijgen een waarschuwing.
- **Steekproef om Yahoo te toetsen:** bij elk vierde bedrijf met officiële cijfers legt de update de Yahoo-cijfers ernaast. Het resultaat (hoeveel jaren binnen 1% en 5% voor omzet, winst, EPS, kasstroom en eigen vermogen) staat in `status.json` onder `yahoo_vergelijk`.

## 2026.10.21-beta.47
- **XOM hersteld:** oorzaak gevonden met de nieuwe diagnose. Exxon is sinds 2026 een holding (ExxonMobil Holdings Corp, CIK 2115436) en de SEC-tickerlijst wijst daarheen, maar die heeft alleen kwartaalcijfers. De jaarverslagen staan bij de oorspronkelijke Exxon Mobil Corp (CIK 34088); de update gebruikt nu die registrant voor XOM.

## 2026.10.21-beta.46
- **Back-up duidelijker:** bovenaan een gekleurde status ('Uw gegevens zijn veilig bewaard' of 'Er is iets veranderd na uw laatste back-up' met het aantal dagen) en wat er nu op het toestel staat. 'Back-up bewaren' opent op een telefoon het deelmenu (Bestanden, Google Drive, OneDrive, mail); het moment van back-up wordt pas vastgelegd nadat u echt een plek koos, en na afloop staat er waar het bestand is. Sluit u het menu zonder te kiezen, dan meldt de app dat er niets is bewaard.
- **Terugzetten op een telefoon:** de bestandskiezer toont nu alle bestanden (voorheen verborg de telefoon .json-bestanden). Na het kiezen ziet u eerst wat in de back-up zit, wat er nu op het toestel staat en wat nieuw is; daarna kiest u 'Toevoegen' (aanbevolen) of 'Alles vervangen' (met extra bevestiging), of annuleert u. De tekstvariant staat nog onder 'Lukt het niet met een bestand?'.
- **Diagnose SEC:** bij een bedrijf zonder jaarcijfers (zoals XOM) legt de update nu ook vast hoe groot het ontvangen SEC-bestand was, zodat de oorzaak te vinden is.

## 2026.10.21-beta.45
- **Methode aanklikken:** in het Totaalbeeld (en bij 'Wat ontbreekt er nog') opent elke methode een venster met: wat het meet, de cijfers van dit aandeel die erachter zitten, hoe het wordt beoordeeld (drempels), het gewicht en de betrouwbaarheid. Bij Piotroski ziet u alle 9 punten met ✓, ✗ of ? (gegevens ontbreken). Bij een ontbrekende methode staat wat er nodig is.

## 2026.10.21-beta.44
- **Hulp per pagina:** een vraagteken in de kop, naast Instellingen, legt uit wat u op precies deze pagina ziet (Start, Zoeken, Volglijst, Portefeuille, Vergelijken, Instellingen en elk tabblad van een aandeel). De algemene uitleg en woordenlijst staan nog achter 'Alle uitleg en begrippen'. Het menu onderaan heeft daardoor vier onderdelen. Nieuw: `web/js/hulp.js`.

## 2026.10.21-beta.43
- **Goedgekeurde jaren niet elke nacht opnieuw:** de update bewaart het gegevensbestand van de vorige run (gratis GitHub-cache). Een bedrijf met 10 volledig bevestigde jaren wordt tot 30 dagen na de controle niet opnieuw bij de SEC opgehaald (nieuwe jaarverslagen verschijnen hooguit één keer per jaar). Koersen blijven elke nacht vers. Dat scheelt veel looptijd en kans op storingen.
- **Terugval bij uitval:** lukt het ophalen van een bedrijf niet (ook niet na de tweede poging), dan blijven de laatste goede jaarcijfers staan, gemarkeerd als 'uit vorige run' en met hun eigen controledatum. Fouten uit een vorige run worden nooit hergebruikt.

## 2026.10.21-beta.42
- **Tweede kans bij een SEC-storing:** krijgt een Amerikaans bedrijf geen jaarcijfers (time-out, tijdelijke fout, XOM in de run van 21 oktober), dan wacht de update enkele seconden en probeert het één keer opnieuw. Het blijft fail-closed: lukt het nog niet, dan staat er nog steeds geen oordeel.

## 2026.10.21-beta.41
- **Drie extra rekenmodellen (alleen uit eigen jaarcijfers, nooit geschat):** Piotroski F-score (financiële kracht, 9 punten, minimaal 6 toetsbaar), Altman Z-score (faillissementsrisico; niet voor banken) en Magic Formula (winst/bedrijfswaarde en rendement op kapitaal). Zonder alle benodigde cijfers of zonder verse koers tellen ze niet mee. Het aantal aandelen komt uit de jaarcijfers, of uit winst/EPS maar alleen als dat jaar nagerekend is.
- **Nieuwe velden in de nachtelijke update** (SEC en ESEF): totaal activa, vlottende activa en schulden, totale schulden, ingehouden winst, kas, brutowinst, bedrijfsresultaat, gewogen aantal aandelen.
- Standaardminimum voor een oordeel is nu 20% (met de nieuwe onderdelen is 22% het maximum op koersgegevens alleen). Keuzemenu: 10/20/40/60/80.

## 2026.10.21-beta.40
- **Verdiepen (stap 3):** het tabblad 'Checklist' heet nu 'Verdiepen'. Bovenaan de dekking-meter die live meegroeit, daarna uw eigen beoordeling (1-5) van management, concurrentiepositie, sectoruitzicht en risico's (met notitie), en invulplekken voor cijfers die ontbreken (groei, marge, ROE, K/W, dividend). Eigen invoer telt met gewicht 0,6 en vervangt nooit een cijfer uit een jaarverslag. De Fisher-checklist staat eronder en werkt de meter ook bij. Opgeslagen op het toestel en in de back-up (samenvoegen overschrijft nooit).
- **Volgen en portefeuille (stap 4):** bij 'Op mijn volglijst' legt de app het oordeel, de dekking en de koers van dat moment vast; de volglijst toont wat de koers deed sinds die dag en hoe het oordeel toen en nu is. Bij een aankoop kunt u 'Gekocht op basis van het signaal' aanvinken: het oordeel van dat moment wordt vastgelegd, de aankoop is herkenbaar in de portefeuille, en een kaart 'Op signaal gekocht' vergelijkt het rendement met de overige aankopen (per valuta, nooit omgerekend).
## 2026.10.21-beta.39
- **Totaalbeeld per aandeel (nieuw hart van de app):** nieuw `web/js/signaal.js`. 16 onderdelen in 4 groepen: technisch (trend 50/200 dagen, RSI, plek in 10-jaarsbereik), fundamenteel (omzet- en winstgroei, regelmaat, nettomarge, ROE, vrije kasstroom, schuld/kasstroom, K/W, dividend), kwantitatief (momentum, volatiliteit) en kwalitatief (uw Fisher-check). Elk onderdeel geeft −1…+1 of niets bij ontbrekende gegevens, nooit een schatting. Oordeel positief/neutraal/vermijden is altijd voorlopig, met **dekking in %**, de verdeling naar kwaliteit (gecontroleerd 1,0 · koersdata 0,9 · uit jaarverslag 0,7 · eigen invoer 0,6) en een zekerheidsniveau. Onder uw minimale dekking (Instellingen, standaard 25%) geen oordeel.
- **Dashboard:** 'Kansrijk' bovenaan (positieve oordelen, gerangschikt op score gewogen met dekking); oordeel-chip in de tabel. **Aandeelscherm:** kaart 'Totaalbeeld' met per methode de score, de bron en wat er nog ontbreekt. NAIC-label en eerdere controles zijn ongewijzigd.
## 2026.10.21-beta.38
- **Europese jaarcijfers via ESEF:** nieuwe bron voor bedrijven zonder SEC-notering (filings.xbrl.org, officiële jaarverslagen). 258 bedrijven gekoppeld via LEI (`esef_lei.json`), verslagen opgeslagen in één bestand `esef_bundel.json.gz`. De bestaande strenge verificatie draait ongewijzigd op deze cijfers (nieuw: terugval op ProfitLoss voor bedrijven zonder minderheidsbelang). 7 bedrijven worden nagerekend en bevestigd; 111 krijgen niveau 'Uit jaarverslag' (5-8 jaar, niet nagerekend, geen label, geen K/W). Nieuw: `esef_bron.py`.
## 2026.10.20-beta.37
- **Back-upscherm duidelijker:** uitleg waarom een back-up nuttig is, de datum van de laatste back-up vetgedrukt, en twee genummerde stappen (1 maken, 2 terugzetten). De tekstvariant staat onder 'Lukt het bestand niet?'.

## 2026.10.20-beta.36
- **Dashboard:** onder elk aandeel staat "Plek in bereik 24% · 3,1 : 1" (uit de koersreeks van 10 jaar), en je kunt sorteren op die plek (laagste eerst) of op de verhouding opwaarts/neerwaarts. Geldt ook voor aandelen zonder bevestigde cijfers, want het is een koersfeit; een label verschijnt daar nog steeds niet.

## 2026.10.20-beta.35
- **Europa via de indexen:** AEX, BEL 20, CAC 40, DAX, FTSE 100, FTSE MIB en IBEX 35 (samenstelling volgens Wikipedia, oktober 2026): 272 nieuwe aandelen, samen 320. Nieuw `europa_indexen.py`.
- Zij krijgen koers, trend, koersbereik van 10 jaar en een indexlabel, maar **geen jaarcijfers en geen label** tenzij er een SEC-jaarverslag is dat de controle doorstaat. Gekoppeld aan SEC: Deutsche Bank, BBVA, Santander, Telefónica, Grifols. Bij de overige staat "Geen SEC-jaarverslag voor dit bedrijf; alleen koersgegevens".
- **Londen:** koersen staan in pence (code GBX). Controle op de valuta die Yahoo opgeeft; verschilt die van de verwachte, of is hij onbekend bij Londen, dan komt er geen koers. Nooit een omrekening.
- Zoeken en Dashboard: filter op index; zoeken toont zonder zoekterm de eerste 40; Dashboard zonder volglijst de eerste 60.
- Koers-tab: kaart "Plek in het koersbereik" voor alle aandelen met 8+ jaar koershistorie; het label positief/neutraal/vermijden alleen bij bevestigde gegevens.
- De nachtelijke update wacht 0,4 seconde per aandeel (vriendelijk voor Yahoo) en duurt daardoor langer (ongeveer een half uur).

## 2026.10.20-beta.34
- **Labels positief / neutraal / vermijden** in plaats van koop/houd/verkoop. Op de NAIC-tab bij "Plek in het koersbereik": positief = onderste derde én minstens 3 : 1 opwaarts/neerwaarts; vermijden = bovenste derde; anders neutraal. Het label verschijnt alleen bij bevestigde gegevens; zonder bevestiging blijft alleen de beschrijving van het derde staan. Ook de teksten bij je eigen koerszones zijn aangepast (positieve zone, neutrale zone, zone om te vermijden).

## 2026.10.20-beta.33
- **NAIC-tab: plek in het koersbereik.** Hoogste en laagste slotkoers van de laatste (max. 10) boekjaren, de plek van de koers in onderste/middelste/bovenste derde, en de verhouding opwaarts tegen neerwaarts (NAIC-richtlijn 3 : 1). Idee uit een NAIC-handleiding van de gebruiker. Alleen met verse koers en minstens 8 jaar koershistorie; anders "Onbekend". Beschrijving van het verleden, geen koop- of verkoopadvies, geen invloed op het signaal.

## 2026.10.20-beta.32
Run van 15:56 UTC: 33 van 48 bevestigd. Koershistorie lukte voor 47 van 48 aandelen (alleen Exxon niet).
- **Terugdraaien:** de winsttag "gewone aandeelhouders" (beta.29) veroorzaakte dat ING en Sanofi niet meer bevestigd waren: die tag wijkt bij ING en Eni af van de standaardtag en heeft bij Sanofi omgekeerde tekens in oude indieningen. Nu wordt hij alleen gebruikt als een bedrijf de standaardtag helemaal niet heeft (Stellantis).
- Dividend aan aandeelhouders moederbedrijf (IFRS, o.a. Sanofi, Eni) herkend. Diagnose noemt nu ook winst vóór belasting.
- Bewust niet opgelost: afschrijving bij Microsoft, ABBV, TXN, Oracle (alleen losse onderdelen gerapporteerd; optellen zou een ander getal geven dan de NAIC bedoelt).

## 2026.10.20-beta.31
- **NAIC: koers/winst in het verleden.** Per boekjaar de hoogste en laagste slotkoers gedeeld door de winst per aandeel, het gemiddelde over de laatste 5 jaar (minstens 3 jaar nodig), en het dividendrendement. Knop "Neem deze K/W over in mijn koerszones" vult de hoge en lage K/W in je eigen zones.
- Nieuw `koershistorie.py`; de nachtelijke update haalt 12 jaar dagkoersen en dividenden op (koersen splitsingscorrect, niet dividendgecorrigeerd). Jaar met minder dan 200 handelsdagen of een gat aan begin of eind: onbekend. Koers in een andere valuta dan de jaarcijfers: onbekend, nooit omgerekend. Geen gevonden dividend betekent onbekend, niet nul.
- Het is een kijk op wat de markt in het verleden betaalde; geen koersdoel en geen invloed op het signaal.

## 2026.10.20-beta.30
- **Dashboard:** keuzelijst "Trend 200 dagen" (alle / koers eronder / koers erboven). Alleen aandelen met een verse koers en een bekend 200-daags gemiddelde doen mee; de rest valt bij een gekozen trend weg. Is een hulp om te zoeken, geen signaal.

## 2026.10.20-beta.29
Run van 15:00 UTC: 34 van 48 bevestigd; McDonald's, Sanofi, Ferrari, Nokia en Disney zijn nieuw groen.
- **Thermo Fisher:** jaarwinst die alleen als "beschikbaar voor gewone aandeelhouders" is getagd wordt als teller gebruikt; de herberekende EPS moet de gerapporteerde nog steeds reproduceren.
- **Stellantis, Eni (IFRS):** ook de tag "winst toerekenbaar aan gewone aandeelhouders van het moederbedrijf" wordt gebruikt; verschillen twee tellers, dan wordt het jaar weggelaten.
- **Diagnose extra cijfers:** voor aandelen met 0 jaren afschrijving, dividend of lange schuld staat in de status welke begrippen het bedrijf wel gebruikt (`extra_diagnose`).
- Bewust niet aangepast: JNJ 2023 (13,7295 herberekend tegen 13,72 gemeld), Linde (aandelen springen door de fusie), Honeywell (afgewezen splitsingsregel), Philips (verwaterd aantal aandelen pas vanaf 2024), Visa, Exxon, Tesla.

## 2026.10.20-beta.28
- **Timing (informatie)** op de Koers-tab: korte en lange trend (50 en 200 dagen), plek in het jaarbereik en RSI(14) in gewone taal. Staat los van het signaal en heeft er geen invloed op. Bij een verouderde koers verschijnt de kaart niet; bij te weinig koersgeschiedenis staat er dat de app liever niets toont dan een schatting.
- Nachtelijke update haalt nu 2 jaar koersen op en berekent SMA200, 52-wekenhoog/-laag en RSI (Wilder), getoetst tegen een onafhankelijke pandas-berekening.

## 2026.10.20-beta.27
- **Opruimen:** `opruimlijst.txt` (178 oude bestanden: Streamlit-app, `.cmd`-starters, archief, oude modules en hun tests) en een eenmalige workflow "Opruimen oude bestanden" met proefrun. De nachtelijke update en alle overgebleven tests werken aantoonbaar zonder die bestanden (op een kopie getest). Streamlit uit `requirements.txt`.
- **McDonald's:** aandelen die in miljoenen worden gerapporteerd (727 i.p.v. 727.000.000) worden vermenigvuldigd met 1.000.000, maar alleen onder 100.000 en de herberekende EPS moet de gerapporteerde EPS nog steeds reproduceren.
- **Johnson & Johnson:** 52/53-wekenjaren. Nieuw `boekjaar.py`: een afsluitdatum op 1-7 januari hoort bij het vorige boekjaar, zodat twee boekjaren niet meer in één kalenderjaar botsen.
- **Europa:** Sanofi, Ferrari, Philips, Stellantis, Nokia en Eni (euronotering, SEC 20-F in euro) en **VS/Ierland:** Disney, Honeywell, Linde, Thermo Fisher erbij. Ze krijgen alleen een oordeel als alle controles slagen.
- **NAIC/Dashboard:** tegel "Volglijst met volledig ingevulde checklist"; meer tagnamen voor afschrijving, dividend en lange schuld.

## 2026.10.20-beta.26
Run van 14:09 UTC: 27 van 37 bevestigd. De 15 nieuwe aandelen leverden 13 groen op (AstraZeneca, Novartis, Adobe, Salesforce, Oracle, Cisco, PepsiCo, Merck, AbbVie, Home Depot, UnitedHealth, Texas Instruments, Caterpillar), naast de eerdere 14. Niet bevestigd: McDonald's (aantal aandelen springt 0,00 keer tussen 2020 en 2021: waarschijnlijk een verkeerde eenheid in de bron, niet te zien zonder de waarden) en TotalEnergies (in de SEC-gegevens staat geen winst per aandeel).
- **TotalEnergies vervangen** door Amgen en Nike (TotalEnergies is in de bron niet te controleren; een aandeel dat nooit bevestigd kan worden, is ruis).
- **Betere diagnose** voor aandelen die niet bevestigd raken (Visa, J&J, McDonald's, Exxon enzovoort): `diagnose` bevat nu ook de jaarwaarden van winst per aandeel, aantal aandelen en nettowinst uit de jaarverslagen, zodat de oorzaak direct te zien is. Ruis (opties, rentevoeten) is uit de lijst gehaald.
- `status.json` toont per aandeel `extra_dekking`: in hoeveel jaren winst vóór belasting, afschrijving, dividend en schuld zijn gevonden. Zo is te zien of de nieuwe NAIC-kentallen bij echte bedrijven werken.

## 2026.10.20-beta.25
- **Fout hersteld: donker uiterlijk werkte niet.** De app zette `data-theme` op "donker"/"licht" terwijl de stijl "dark"/"light" verwacht; alleen "Automatisch" volgde het toestel. Nu werkt de keuze. De oude test controleerde alleen het attribuut en niet de kleur; de nieuwe test kijkt naar de echte achtergrondkleur, ook tegen de voorkeur van het toestel in, en na herladen.
- **Eigen koerszones bewaren** (NAIC stap 4): knop "Bewaar mijn zones" per aandeel (op het toestel, in de back-up; samenvoegen laat bestaande zones staan). Op Start staat een kaart "Mijn koerszones" met per aandeel waar de koers nu in uw zones staat. Alleen bij een bevestigd aandeel met verse koers; anders staat er de reden en geen zone. Uw aannames, geen koersdoel of advies.
- 5 + 1 JS-tests, 2 browsertests (zones; thema).

## 2026.10.20-beta.24
Kwaliteitscheck per aandeel (nieuw tabblad "Checklist"): de 15 punten van Philip Fisher over concurrentiepositie en management (ook gebruikt door NAIC-beleggers). U antwoordt zelf ja / nee / weet ik niet en schrijft een eigen notitie; bij elk punt staat waar u het antwoord vindt. De app beoordeelt niets en geeft geen score; ze telt alleen hoeveel punten zijn beantwoord.
- Opslag: alleen op het toestel, per aandeel gescheiden, onderdeel van de back-up. Terugzetten via "samenvoegen" overschrijft nooit een bestaand antwoord; "vervangen" wel. Alleen bekende punten (1–15), alleen ja/nee/onzeker, notitie maximaal 500 tekens en altijd als tekst (nooit als HTML).
- Tabbladen bij een aandeel hernoemd zodat zes tabbladen op een smal scherm passen: Overzicht, Koers, NAIC, Checklist, Cijfers, Bronnen.
- Nieuw: `web/js/checklist.js`, 6 unit-tests, 2 browsertests.

## 2026.10.20-beta.23
Meer aandelen: 15 erbij (37 totaal): AstraZeneca, Novartis, TotalEnergies (Europese bedrijven die in dollar rapporteren, genoteerd in New York zodat koers en cijfers dezelfde valuta hebben) en Adobe, Salesforce, Oracle, Cisco, PepsiCo, Merck, AbbVie, Home Depot, McDonald's, UnitedHealth, Texas Instruments en Caterpillar. Elk aandeel krijgt pas een oordeel als alle controles slagen; wat niet lukt, staat met reden in `status.json`. Er is bewust geen aandeel toegevoegd dat in een andere valuta rapporteert dan het genoteerd is (bijvoorbeeld Novo Nordisk: Deense kroon).

## 2026.10.20-beta.22
Extra NAIC-kentallen over het management (uit dezelfde SEC-bestanden, geen nieuwe bron):
- **Winstmarge vóór belasting** (de echte NAIC-maatstaf), **uitgekeerd deel van de winst** (totaal dividend gedeeld door nettowinst; bewust niet per aandeel, want dat verandert bij een aandelensplitsing), **schuld t.o.v. totaal kapitaal** en **investeringen t.o.v. afschrijvingen**, per jaar in de NAIC-tab.
- Nieuwe module `extra_kentallen.py`: alleen jaarverslagen, alleen de valuta van het boekjaar, alleen een waarde die bij precies dat boekjaareinde hoort; twee verschillende waarden in de nieuwste indiening geven niets. Ontbreekt iets, dan is het onbekend (nooit nul) en staat er een uitleg in plaats van een grafiek.
- Banken (ING, JPMorgan) krijgen alleen het uitgekeerde deel van de winst; marge, schuld en investeringen zeggen daar weinig.
- Raakt de EPS-controle en het label-slot niet; een mislukte ophaalactie van deze extra cijfers laat de run nooit mislukken.
- 6 + 2 Python-tests, 4 JS-tests, 1 browsertest; mutatiecontrole: banken-uitzondering weghalen laat de browsertest falen.

## 2026.10.20-beta.21
Dashboard op het startscherm (geen nieuwe databronnen):
- **Portefeuille in één blik:** waarde en rendement per valuta, aantal aankopen zonder waarde, en een spreiding per land (per valuta apart, nooit omgerekend).
- **Aandachtspunten:** hoeveel volglijst-aandelen geen actuele koers hebben.
- **Tabel "in cijfers":** koers t.o.v. gemiddelde, omzetgroei, winstgroei en nettomarge per aandeel; filter "alleen bevestigd" en sorteren. Groei en marge staan alleen bij bevestigde aandelen; onbekend is een streepje en staat altijd onderaan. Geen rangorde of advies.
- Nieuwe module `web/js/dashboard.js` met 8 unit-tests en 2 browsertests (smal scherm, spreiding met verse en verouderde koersen). Mutatiecontrole: spreiding tellen zonder status-controle laat een test falen.

## 2026.10.20-beta.20
Eerste echte run met 22 aandelen: 12 bevestigd (ASML, Shell, Apple, Microsoft, Amazon, Nvidia, SAP, ING, Meta, Costco, Walmart, Eli Lilly). Uit de diagnose van de overige tien:
- **Teller van de winst per aandeel:** voor banken en bedrijven met preferente aandelen (JPMorgan, Procter & Gamble) is de gemelde verwaterde winst per aandeel berekend op de winst na dividend op preferente aandelen. De herberekening gebruikt nu, in vaste volgorde van beschikbaarheid: (1) winst beschikbaar voor gewone aandeelhouders (verwaterd), (2) nettowinst, (3) winst min het aandeel van minderheidsbelangen (Mastercard, dat geen nettowinst meldt). De keuze hangt van welke naam bestaat af en nooit van de uitkomst; past het resultaat dan niet, dan blijft het jaar onbevestigd.
- **Oude splitsingen:** een splitsing van vóór het eerste boekjaar in het dossier (Coca-Cola 2012) raakt geen enkele winst per aandeel en blokkeert niet meer. Een splitsing binnen de jaren zonder bevestiging blokkeert nog steeds.
- Foutmelding bij een bedrijf zonder jaarcijfers noemt nu de status van de bron (Exxon: de SEC-gegevens bevatten alleen kwartaalcijfers van 2026). `status.json` bevat per aandeel de einddata van de boekjaren (voor Johnson & Johnson, waar twee boekjaren ontbreken).
- Bekend en voorlopig open: Visa (winst per aandeel alleen per aandelenklasse), Exxon (geen jaarcijfers in de bron), Alphabet 2016–2019 (aantal aandelen ontbreekt), Tesla (veel dubbele en tegenstrijdige splitmeldingen), Unilever 2023 en 2025 (0,2% afwijking), Johnson & Johnson (twee boekjaren ontbreken in de bron, nog uit te zoeken).
- Let op: omdat de teller nu in volgorde van beschikbaarheid wordt gekozen, kan een aandeel dat nu bevestigd is in theorie veranderen. Dat is de volgende run te controleren.
- 488 tests; de nieuwe regels zijn gecontroleerd door ze weg te halen.

## 2026.10.20-beta.19
- **NAIC-gids** (tabblad Waarde heet nu NAIC) in vier stappen: groei van omzet en winst (alle jaren en laatste vijf), rendement op eigen vermogen, nettowinstmarge en koerszones (hoge en lage koers over een horizon, verdeeld in drie zones, verhouding opwaarts tegen neerwaarts en mogelijk rendement per jaar). Daarna het bestaande rekenvoorbeeld.
- Alles is een rekenhulp met uw eigen aannames. De positie van de koers in de zones en de verhouding verschijnen alleen bij een volledig bevestigd aandeel met een verse koers; anders alleen de zones zelf. Verliesjaren of vermogen kleiner dan of gelijk aan nul geven een streepje, nooit een verzonnen getal.
- NAIC kijkt naar winst voor belasting; dat veld ontbreekt nog, dus stap 3 toont de marge na belasting (staat zo in de app). Historische K/W per jaar ontbreekt nog (vraagt jaarlijkse hoog- en laagkoersen).
- Nieuw bestand `js/naic.js` met tests; de nieuwe regels zijn gecontroleerd door ze weg te halen.

## 2026.10.20-beta.18
- **Rondleiding bij eerste gebruik:** drie korte schermpjes (wat de app doet, wat "Bevestigd" betekent, uw gegevens en back-up). Alleen de eerste keer; opnieuw te bekijken via Hulp. Overslaan telt als gezien. Sluit met Escape.
- **Vergelijken:** twee aandelen naast elkaar (koers, afstand tot gemiddelde, omzetgroei, winstgroei, nettomarge, K/W). Cijfers uit de jaarverslagen verschijnen alleen bij volledig bevestigde aandelen; anders een streepje met de reden. Alleen percentages en verhoudingen (geen bedragen in verschillende valuta's naast elkaar) en nooit een winnaar.
- **Lijst uitgebreid van 10 naar 22 aandelen:** Meta, Tesla, Costco, Walmart, JPMorgan, Visa, Mastercard, Johnson & Johnson, Eli Lilly, Procter & Gamble, Coca-Cola, Exxon Mobil. Ze krijgen pas een oordeel als alle controles slagen; wat er live uitkomt is nog niet bekend.
- Nieuw bestand `js/vergelijk.js`; tests voor vergelijken en rondleiding (ook op 320 pixels breed).
- 474 Python-tests en 38 JavaScript-tests; nieuwe regels zijn gecontroleerd door ze weg te halen.

## 2026.10.20-beta.17
- **Shell:** uit de diagnose bleek dat Shell zijn winst per aandeel meldt onder de naam `DilutedEarningsLossPerShareFromContinuingOperations`, die de app niet kende. Die naam wordt nu als uitwijk gebruikt, alleen voor een boekjaar waarvoor geen gewone EPS-naam bestaat (de gewone naam gaat altijd voor, ook als de uitwijknaam later is ingediend). Het cijfer geldt pas na dezelfde herberekening als alle andere (nettowinst / aandelen); bij afgestoten bedrijfsonderdelen wijkt het af en blijft het jaar onbevestigd.
- **Shell staat nu in de lijst als SHEL (New York, dollar)** in plaats van SHELL.AS (Amsterdam, euro). Shell rapporteert in dollar, dus koers en cijfers hebben dezelfde valuta en er wordt niets omgerekend. Een eventuele aankoop of volglijstplek onder SHELL.AS blijft bewaard maar toont "zit niet meer in de lijst".
- 470 tests; de nieuwe regels zijn gecontroleerd door ze weg te halen.
- Niet getest met echte gegevens: of Shell hiermee 10 van 10 haalt hangt af van de herberekening met de echte indieningen.

## 2026.10.20-beta.16
- Versienummer staat nu onderaan Instellingen (een test bewaakt dat het gelijk is aan het bestand VERSION).
- Diagnose: voor elk aandeel met minder dan 10 onderbouwde jaren schrijft de nachtelijke run in `status.json` (veld `diagnose`) welke winst- en aandelennamen de SEC-gegevens van het bedrijf bevatten (eenheid, soort indiening, jaarbereik). Bedoeld om Shell (alle EPS ontbreekt) gericht te kunnen oplossen. Mislukt de diagnose, dan staat de reden erin; de run mislukt nooit door de diagnose.
- 466 tests.

## 2026.10.20-beta.15
**Nieuw: Mijn portefeuille. Herstel: de app ververst zichzelf nu op elk toestel.**
- Nieuw scherm Portefeuille: aankopen invoeren (aandeel, aantal, aankoopkoers, valuta, datum), met waarde nu, winst of verlies en percentage per aankoop en per valuta. Alles blijft op het toestel en gaat mee in de back-up (samenvoegen dubbelt niets, oude back-ups blijven werken).
- Rekent alleen met een koers van maximaal 7 dagen oud en in dezelfde valuta als de aankoop. Anders staat er "Geen waarde" met de reden en telt de aankoop niet mee. Er wordt nooit omgerekend en totalen van verschillende valuta's worden nooit opgeteld.
- **Fout hersteld:** de offline-opslag bewaarde de app zelf voor altijd en haalde alleen de gegevens vers op. Verbeteringen aan de app kwamen daardoor niet op telefoons aan. Nu wordt altijd eerst vers geladen; alleen zonder internet komt de bewaarde kopie.
- Foutmeldingen van de winst-per-aandeel-controle noemen nu de boekjaren waarom het misgaat en tonen bij een herberekening het herberekende en het gemelde getal.
- 460 Python-tests, 30 JavaScript-tests; elke nieuwe regel is gecontroleerd door hem weg te halen.

## 2026.10.20-beta.14
**Fout gevonden en hersteld: verkeerde vergelijkbare winst per aandeel bij Nvidia (stond wel als bevestigd).**
- Dezelfde splitsing werd door de bron onder twee data gemeld (Nvidia: 3 juni en 19 juli 2021, 31 mei en 30 juni 2024) en de omrekening paste beide toe. Nvidia FY2017 kwam daardoor uit op 0,0016 in plaats van 0,064 (factor 1600 in plaats van 40). Dezelfde fout zat in de route "herberekening", die alleen controleert of de gemelde winst per aandeel binnen één indiening klopt en niet of de omrekening klopt.
- Nu: (1) dezelfde splitsing binnen 100 dagen telt één keer, (2) indieningen in de onzekere periode tussen die data worden niet omgerekend, (3) een omgerekend jaar mag via de herberekening alleen als bevestigd gelden als het aantal aandelen, omgerekend naar de huidige basis, een stabiele reeks vormt tot en met het nieuwste jaar. Een verkeerde of ontbrekende factor veroorzaakt een sprong en blokkeert de oudere jaren.
- De route "oorspronkelijke indiening" telde dezelfde splitsing meerdere keren mee (Alphabet: factor 8000). Gecorrigeerd.
- IFRS-bedrijven (SAP, ING, Shell, Unilever): de herberekening kijkt nu ook naar de IFRS-namen voor nettowinst van de aandeelhouders en gewogen aandelen.
- De app toont bij Bronnen een toelichting waarom de controle een aandeel niet kan bevestigen.
- 458 tests; elke nieuwe regel is gecontroleerd door hem weg te halen.
- Niet getest met echte gegevens. Het kan zijn dat aandelen die nu bevestigd zijn tijdelijk onbevestigd worden als hun aandelenaantallen niet netjes door de reeks lopen; dat is bedoeld.

## 2026.10.20-beta.13
Derde echte run: 5 van 10 (Apple, Microsoft, ASML, Amazon, Nvidia). Alphabet 4 van 10 jaren.
- Shell (SHEL) en Unilever (UL) zijn gekoppeld aan hun Amerikaanse notering, zodat hun 20-F-jaarcijfers worden gelezen zoals bij ASML, ING en SAP.
- **Valuta:** de valuta van de notering telt mee. Shell rapporteert in dollars en noteert in euro: dat geeft "Cijfers en koers staan in verschillende valuta" en dus geen "bevestigd" zolang er geen omrekening is. De Gezondheid-pagina noemt de valuta's.
- Nieuw bestand `status.json` in de uitvoer: klein overzicht per aandeel (status, aantal jaren, open jaren met reden, splitsingen, waarschuwingen).
- `aandelen.json` is compacter.
- Bij een afwijkende oorspronkelijke indiening noemt de reden nu de waarden (Alphabet 2020 en 2021).
- Niet getest met echte gegevens: Shell, Unilever, SAP en ING in de nachtelijke run.

## 2026.10.20-beta.12
Gevonden in de eerste echte nachtelijke run (Apple en Nvidia bevestigd, de rest niet):
- **Bedrijven zonder splitsing** (zoals Microsoft) bleven op "splitbewijs ontbreekt". Nu geldt: de bron meldt geen splitsing én het gewogen aantal aandelen blijft over alle jaren tussen 0,8 en 1,2 keer het vorige jaar én elk boekjaar is aanwezig. Een niet-gemelde splitsing zou als sprong zichtbaar zijn en blokkeert dan.
- **Aankondiging en doorvoering** van één splitsing (Alphabet: 1 februari en 15 juli 2022) werden als twee gebeurtenissen gezien; de aankondiging werd afgewezen en blokkeerde het hele aandeel. Nu telt een tegengesproken gebeurtenis met dezelfde verhouding en ten hoogste een jaar vóór een bevestigde splitsing als dubbele vermelding. Andere verhoudingen of grotere afstand blijven afgewezen.
- De app toont bij Bronnen per jaar waarom de winst per aandeel niet onderbouwd is (bijvoorbeeld Amazon 2018 en 2019).
- Resultaat van de tweede echte run: Microsoft en ASML bevestigd (4 van de 10 aandelen bevestigd); Alphabet van afgewezen naar 4 van 10 jaren.
- **Nieuwe route per jaar:** gebruikt het dossier voor een jaar al de herziene indiening van na de splitsing (Alphabet 2020 en 2021), dan wordt de oorspronkelijke indiening gedeeld door de bevestigde splitverhouding ermee vergeleken. Een afwijkende oorspronkelijke waarde onderbouwt dat jaar niet.
- **Afronding in de herberekening:** bronbedragen zijn afgerond (Amazon geeft aandelen in hele miljoenen). De herberekende EPS wordt nu als interval vergeleken in plaats van op één getal; exacte bedragen houden de strenge halve-centmarge.
- De reden bij een niet-bewezen jaar noemt nu ook waarom de herberekening niet lukte.
- 16 nieuwe tests; elke veiligheidsregel is gecontroleerd door hem weg te halen (test faalt dan).
- Niet getest: met de echte SEC-gegevens. Of Alphabet 2020/2021 en Amazon 2018/2019 nu slagen, blijkt na de volgende update. Jaren van vóór de splitsing die daarna niet meer zijn ingediend en waarvan de herberekening niet klopt, blijven open; dat is bedoeld.

## 2026.10.20-beta.10
**Nieuwe basis: webapp in plaats van Streamlit (map `web/`)**
- Eén link voor pc, Android en iPhone. Geen Streamlit meer nodig: de pagina's zijn gewone bestanden (zie `documentatie/WEBAPP.md`).
- Zelfde ontwerp als goedgekeurd: dashboard met "Op een rij", volglijst, interessante aandelen, menu onderin, vijf onderdelen per aandeel, licht/donker/automatisch.
- Volglijst en instellingen staan op het eigen toestel; back-up als bestand (delen of downloaden) of als tekst, terugzetten voegt toe, herinnering bij wijziging of na 14 dagen, verzoek om vast bewaren.
- Het label-slot is in JavaScript nagebouwd en getest op gelijke uitkomsten als Python. De datum van vandaag op het toestel bepaalt of een koers vers genoeg is.
- `bouw_webdata.py`: maakt de gegevens (demo uit uw Apple-praktijkrun, of `--live`). `.github/workflows/nachtelijke-update.yml` ververst ze elke nacht en publiceert gratis op GitHub Pages.
- `START_WEBAPP.cmd`: proefversie op eigen netwerk, ook voor de telefoon.
- Tests: 17 JavaScript-tests, 7 echte-browsertests (Chromium), 6 voor de gegevensbouwer, 4 pariteitstests.
- De Streamlit-app blijft in deze map staan maar wordt niet meer doorontwikkeld.
- Niet getest: echte iPhone/Android, installeren op het beginscherm, offline-modus, live bronnen vanuit GitHub.

## 2026.10.20-beta.9
- Compacter: de kaarten zijn zelf de knop. Tik op de kaart "Op een rij" om alle aandelen te controleren, op een volglijstkaart of aandeelkaart om het aandeel te openen, op "Alles zien" voor het volledige overzicht. De losse "Open"-knoppen onder elke kaart zijn vervallen; een pijltje (›) toont dat een kaart klikbaar is.
- De losse "← Terug naar het begin"-knop bovenaan staat alleen nog op de aandeelpagina; op de andere pagina's volstaat het menu onderin.
- Het overzicht "Interessante aandelen" toont de aandelen als kaarten met reden en trend; de tabel staat in een uitklapper.
- Toegankelijkheid: de onzichtbare knop op een kaart heeft nog steeds een naam en een zichtbare rand bij toetsenbordbediening.
- Op Streamlit-versies zonder vaste containers staat de knop gewoon onder de kaart.
- Niet getest in een echte browser: of de onzichtbare knop precies over de kaart ligt en klikt, moet u controleren op pc en telefoon.

## 2026.10.20-beta.8.1
- Nieuw startbestand `START_OOK_OP_TELEFOON.cmd`: start de app zo dat uw telefoon op hetzelfde wifi erbij kan, en toont het adres om op de telefoon in te typen. Het gewone `START_AANDEEL_SIGNAAL.cmd` blijft alleen voor deze computer.
- 3 tests voor de startbestanden (regeleinden, gewone start blijft lokaal, telefoonstart met waarschuwing). Niet getest: Windows zelf, de firewallvraag en het adres dat het script toont.

## 2026.10.20-beta.8
**Nieuw uiterlijk (volgens het goedgekeurde ontwerp)**
- Startscherm als dashboard: kaart "Op een rij" (hoeveel aandelen bevestigd), knop "Controleer alle aandelen", uw volglijst als kaarten met status en trend, en de bovenste aandelen uit het overzicht. Alles opent met één knop.
- Menu onderin het scherm, vast onderaan: Start, Zoeken, Volglijst, Hulp. Op de aandeelpagina staan in plaats daarvan de onderdelen als knoppen onderin: Samenvatting, Koers, Waarde, Gezondheid, Bronnen. Het uitklapmenu "Wat wilt u zien?" is vervallen.
- Licht en donker: de kleuren van de eigen kaarten en balk volgen het thema van Streamlit of anders het apparaat. Op de Hulp-pagina staat hoe u zelf kiest (menu rechtsboven, Settings, Theme). `.streamlit/config.toml` geeft de accentkleur; er is bewust geen vaste keuze licht of donker.
- Statussen zijn nooit alleen een kleur: ✓ Bevestigd en … Nog niet bevestigd.
- `requirements.txt`: streamlit minimaal 1.40 (vaste onderbalk). Op oudere versies werkt alles, maar staat de balk niet vast.

**Testen:** 411 offline tests geslaagd. **Niet getest:** het echte uiterlijk in een browser (Streamlit kon in de testomgeving niet worden geïnstalleerd). Of de onderbalk vast blijft staan, de knoppen op een telefoon naast elkaar blijven en donker er goed uitziet, moet u zelf beoordelen; meld wat afwijkt, dan pas ik de stijl (`stijl.py`) aan.

## 2026.10.20-beta.7.1
- Vanuit "Interessante aandelen" kunt u per aandeel doorklikken naar de details ("Open ..."). Het gekozen aandeel opent op de Samenvatting en gebruikt de al uitgevoerde controle (geen tweede SEC-opvraag). Bovenaan staat "← Terug naar het overzicht"; de uitkomsten blijven staan.
- 402 offline tests geslaagd (2 nieuw).

## 2026.10.20-beta.7
**Toegevoegd (stap 3: overzicht "Interessante aandelen")**
- De pagina toont per aandeel uit de lijst of de gegevens bevestigd zijn (zelfde controle als het label-slot), of de koers actueel is en hoe de koers zich verhoudt tot het 50-daags gemiddelde, met de eerste reden als iets ontbreekt. Bevestigde aandelen staan bovenaan, daarna alfabetisch.
- Geen koop- of verkoopsignaal en geen rangschikking op verwachte winst; wat telt als "bevestigd" is alleen het label-slot (10 onderbouwde jaren, verse koers, één valuta, geen afgewezen bronnen).
- De controle start pas na een druk op "Controleer alle aandelen" (10 SEC-aanvragen); de uitkomst blijft in de sessie.
- Europese noteringen (ASML, SAP, ING, Shell, Unilever) staan als "niet bevestigd" zolang hun jaarcijfers niet via dezelfde SEC-controle lopen; de reden staat erbij.
- `overzicht.py`, `test_overzicht.py` (7 tests) en 3 schermtests.

**Testen:** 400 offline tests geslaagd. Niet getest: echte SEC/Yahoo-verbinding, echt Streamlit, Windows, tijdsduur van de controle van 10 aandelen.

## 2026.10.20-beta.6
**Gewijzigd (stap 1: label koppelen aan echte controle)**
- De aandeelpagina haalt zelf de SEC-jaarcijfers op en voert dezelfde EPS-controle uit als de praktijkcontrole (`bewijs.py`), één keer per sessie en per aandeel. "Samenvatting" en "Financiële gezondheid" gebruiken dat bewijs voor het label-slot. Voor Apple geldt: alle 10 jaren onderbouwd, één valuta, geen afgewezen bronnen; ontbreekt alleen een verse koers (max. 7 dagen), dan staat dat als reden bij "Wat ontbreekt er?".
- Mislukt het ophalen (geen internet, niet door de SEC gedekt, zoals de Europese noteringen), dan staat de reden erbij en komt er nooit een label.
- SEC-contactadres is nu een instelling van de beheerder (`instellingen.py`): omgevingsvariabele `AANDEEL_SEC_EMAIL`, anders `instellingen.json` naast de app (zie `instellingen_VOORBEELD.json`), anders het standaardadres. Gebruikers hoeven geen adres in te vullen.
- Let op: bij een gehoste app horen alle aanvragen onder het adres van de beheerder; draait iedereen lokaal, zet dan ieders eigen adres in `instellingen.json`.

**Testen:** 390 offline tests geslaagd; nieuwe tests voor instellingen, bewijs en de schermkoppeling; de koppeling is gecontroleerd door de aanroep tijdelijk te verwijderen (3 tests faalden). Niet getest: echte SEC- en Yahoo-verbinding vanuit de app, echt Streamlit, Windows.

## 2026.10.19-beta.5.1
- Echte Apple-run (beta.5) bevestigd: splitsing 4:1 (2020) geaccepteerd, 2014-splitsing "niet van toepassing", 10 van 10 jaren onderbouwd, status `independently_verified`.
- Nieuw in het resultaat: `year_table` (omzet, nettowinst, EPS, vergelijkbare EPS, kasstroom, investeringen, eigen vermogen per jaar) zodat het voorbeeld uit echte brondata kan worden gebouwd.
- Let op (bekend): de herberekening toetst de interne samenhang van één SEC-indiening; het is geen vergelijking met het originele jaarverslag. De waarschuwing hierover blijft staan.

## 2026.10.19-beta.5
**Aanleiding:** de echte Apple-run toonde dat alle splitsingen werden afgewezen (geen enkel onderdeel kon een splitdatum bewijzen) en dat de oudste jaren nooit "onderbouwd" werden. Daardoor kon voor elk bedrijf met een splitsing nooit een label verschijnen.

**Toegevoegd**
- `eps_verification.py`: twee onafhankelijke bewijsroutes, beide uitsluitend uit SEC-indieningen en fail-closed.
  1. *Splitbevestiging*: een splitfeit geldt pas als de EPS van dezelfde periode in indieningen van voor én na de splitsing de splitverhouding laat zien (bijv. 11,89 -> 2,97 = 4:1, afrondingsbewust). Een tegenstrijdige of ontbrekende verhouding laat de splitsing afgewezen. Splitsingen van vóór het eerste jaar in het dossier (Apple 2014) zijn "niet van toepassing".
  2. *Herberekening*: nettowinst / gewogen verwaterde aandelen uit dezelfde indiening moet de gerapporteerde EPS geven (marge halve cent). Dit onderbouwt ook de oudste jaren.
- Status `independently_verified` bestaat nu echt (alle genormaliseerde jaren onderbouwd); het label-slot vraagt daarnaast nog minimaal 10 jaar, verse koers, één valuta.
- De app (NAIC-weergave) gebruikt dezelfde controle en levert het bewijs aan het label-slot (`eps_gate_evidence`).
- `test_eps_verification.py` met Apple-achtige, **illustratieve** testgegevens (`apple_like_fixture.py`, geen echte brondata).

**Ongewijzigd:** `valuation_approved` blijft altijd False; zonder bewijs geen label.
**Niet bewezen:** werking op de echte Apple-data op uw pc (daarvoor de nieuwe `AandeelSignaal_Apple_controle.pyz`), live Streamlit, Windows.

## 2026.10.19-beta.4.1
- Alleen verpakking, geen codewijziging: map `documentatie/` met projectstatus (met openstaande punten, routekaart) en testlogboek-sjabloon zit nu in de ZIP, zodat één ZIP over de bestaande map alles bijwerkt.
- Testlogboek heet nu `Testlogboek_SJABLOON.md`, zodat een ingevulde kopie niet door een update wordt overschreven.

## 2026.10.19-beta.4
**Gewijzigd (stap 1: interface opruimen)**
- Startscherm: drie primaire keuzes en Hulp. "Internationale bronnenproef" is verplaatst naar een uitklapper "Voor gevorderden" als "Onderzoek en bronnen".
- Aandeelpagina in onderdelen via het keuzemenu "Wat wilt u zien?": Samenvatting (standaard), Koersverloop, Waardering (rekenvoorbeeld), Financiële gezondheid, Bronnen en onderzoek. Alleen het gekozen onderdeel wordt uitgevoerd; fundamentals, NAIC en ESEF draaien dus niet meer bij elke weergave. Een keuzemenu is gekozen omdat het NAIC- en fundamentals-deel zelf uitklappers gebruiken en Streamlit geen uitklapper binnen een uitklapper toestaat.
- Samenvatting in gewone taal: koers, actualiteit, één zin over het 50-daags gemiddelde, status via het label-slot en de volglijstknop. Zonder bevestigde EPS staat er "Nog geen beoordeling mogelijk" met uitklapper "Wat ontbreekt er?".
- Hulp-pagina met vijf stappen en uitleg van vaktermen (`uitleg.py`).
- Het gekozen onderdeel wordt teruggezet naar Samenvatting bij een nieuw aandeel of terug naar het begin.
- Het bronnendeel blijft onafhankelijk van de koersopvraag (bestaande regressietest blijft slagen).

**Toegevoegd**
- `samenvatting.py`, `uitleg.py`, `test_samenvatting.py` (14 tests), 7 extra schermtests in `test_app_smoke_volglijst.py`.

**Testen**
- 371 offline tests geslaagd (353 + 18), Linux. De omgeving gaf nu Python 3.13.16 en pandas 3.0.5 (eerder 3.12.3 en 3.0.2); `TESTRAPPORT.txt` noemt de werkelijke versies.
- Nieuwe schermtests falen op de beta.3-app (6 van 11) en slagen op beta.4; twee opzettelijke fouten werden ontdekt.
- Schermtests gebruiken nagebootst Streamlit. **Niet getest:** echt Streamlit in een browser, telefoon, Windows. Of het keuzemenu en de uitklappers op een telefoon prettig werken, moet u zelf beoordelen.

**Bekend / nog open**
- De samenvatting toont voor elk aandeel "Nog geen beoordeling mogelijk", omdat de SEC-EPS-bewijsketen nog niet aan het koersscherm is gekoppeld (stap 2).
- Niet gedaan uit het ontwerp: uitleg bij eerste gebruik met Overslaan, lettergrootte/tikvlakken gemeten op echte toestellen, toetsing met twee beginnende gebruikers.
- "Interessante aandelen" is nog niet beschikbaar (stap 3).

## 2026.10.19-beta.3
**Toegevoegd**
- **Mijn volglijst** werkt: aandeel toevoegen vanaf de aandeelpagina ("Zet op mijn volglijst"), lijst bekijken, "Bekijk analyse", verwijderen met bevestiging en "Ongedaan maken", CSV-export, voorbeeldbestand en CSV-import (voegt toe, vervangt nooit, meldt afgekeurde regels).
- `watchlist.py` (opslag, validatie, CSV), `watchlist_ui.py` (schermen), 41 nieuwe tests (`test_watchlist.py`, `test_watchlist_ui.py`, `test_app_smoke_volglijst.py`).
- Opslag in `mijn_gegevens/volglijst.json` naast de app, atomisch geschreven met `.bak`. Een onleesbaar of nieuwer bestand wordt nooit overschreven zonder eerst een kopie; de gebruiker krijgt een melding.
- Startscript controleert of de ZIP is uitgepakt (melding bij ontbrekend `app.py`/`requirements.txt`).
- De versie in de kop van de app komt nu uit het bestand `VERSION` (stond vast op "Proefversie 4.6.3").

**Gewijzigd**
- `app.py`: volglijstpagina vervangen door de werkende pagina; veld "beurscode" heeft een vaste sleutel zodat de volglijst een aandeel kan openen; bij "Terug naar het begin" wordt dat veld leeggemaakt.

**Bewust niet**
- De volglijst bewaart geen scores of signalen. Geen synchronisatie met telefoon of andere apparaten (staat zo in het scherm).
- CSV-cellen die met `=`, `+`, `-` of `@` beginnen krijgen bij export een apostrof tegen formule-injectie in Excel.

**Testen**
- 353 offline tests geslaagd (312 + 41), Linux, Python 3.12.3, pandas 3.0.2.
- De schermtests gebruiken een nagebootst Streamlit en nagebootste Yahoo-gegevens. Echt Streamlit in een echte browser en Windows zijn **niet** getest. Controle dat de nieuwe tests falen op de oude code: ja (volglijstrooktest 4 van 4 gefaald op de oude `app.py`).

## 2026.10.19-beta.2
**Toegevoegd**
- `label_gate.py`: beoordelingslabel alleen bij bevestigde invoer (EPS 10 jaar onafhankelijk bevestigd, koers ≤ 7 dagen, één valuta, geen afgewezen bronnen); anders reden zichtbaar. 
- Verouderde of onbetrouwbare koers geeft geen score meer.
- `test_label_gate.py` (11 tests) en `test_label_wiring.py` (2 tests).
- `run_tests.py` / `RUN_TESTS.cmd`: één testcommando met `TESTRAPPORT.txt`.
- `VERSION`, deze changelog, `installed_versions.txt` wordt bij de eerste succesvolle start aangemaakt.

**Gewijzigd**
- `fundamentals.py`: label achter het slot. Eerder werd het label getoond op basis van twee Yahoo-jaarcijfers, zonder EPS-controle.
- Alle `.cmd`-bestanden naar Windows-regeleinden (CRLF). Het startscript had alleen LF, wat bij `goto` in batchbestanden kan vastlopen.
- Verwijzing naar een specifieke chatdienst in de praktijktest neutraal gemaakt.
- `LEES_DIT_EERST.md` herschreven; tegenstrijdige statusbestanden samengevoegd.

**Opgeruimd**
- 58 `LEESMIJ_*`-bestanden, oude statusnotities en twee losse testuitvoerbestanden verplaatst naar `archief/`. Niets verwijderd.

**Testen**
- 312 offline tests geslaagd (299 bestaand + 13 nieuw), `python run_tests.py`, Linux, Python 3.12.3, pandas 3.0.2.
- Let op: `requirements.txt` staat pandas < 3 toe, de tests draaiden op pandas 3.0.2. Een run op pandas 2.x is niet gedaan.
- Eerdere notities noemden 379 (+3 subtests) en 393 (+3) pytest-tests; deze aantallen zijn niet te herleiden en niet met 312 te vergelijken.

**Niet gedaan / niet bewezen**
- Streamlit-app niet gestart (geen Streamlit of internet in de ontwikkelomgeving); alleen syntaxis en broncodestructuur getoetst.
- Geen Windows-test, geen live SEC/ESEF/Yahoo, geen NAIC-narekening, geen productie-vrijgave.
- Pakketversies niet vastgezet; ze worden na de eerste succesvolle installatie vastgelegd.
- Koppeling van de SEC-EPS-bewijsketen aan het koersscherm ontbreekt nog (via `st.session_state['eps_gate_evidence'][ticker]`).

## Eerdere ontwikkelstanden (samengevat uit `archief/`)
- NAIC-scherm sluit aan op `bronregister.json` (ASML 2016 kasstroom, niet live bevestigd).
- `naic_growth.py` rekent alleen binnen een gelijke verslaggevingsgrondslag.
- `release_gate.py`: conservatieve controle van praktijkresultaten; `production_release_approved` blijft altijd false.
