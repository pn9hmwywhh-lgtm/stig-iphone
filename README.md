# Stig för iPhone

Personlig GPS-turdagbok för vandring, snowboard och andra turer. Kräver iOS 17 eller senare. Topografisk karta, höjdprofil, sträcka, stigning, negativa höjdmeter och maxfart med markerad mätsträcka. Inspelningen är konfigurerad för bakgrund och låst skärm.

## Nytt: karta på låsskärmen

Version 0.3.0 innehåller en Live Activity med komprimerad topografisk närkarta, senaste position och statistik. Slå på **Karta på låsskärmen** i Stig och starta en tur med appen öppen. Tillåt Liveaktiviteter under Inställningar → Stig. Kortet visas automatiskt under inspelningen; det är ingen vanlig widget att lägga till manuellt.

Statistik skickas tidigast var 15:e sekund och kartbild tidigast var 30:e sekund när GPS-fixar kommer. Kartans klockslag visar bildens senaste position. Utan internet används en märkt spåröversikt eller den tidigare kartbilden. Tryck på kortet för att öppna inspelningssidan i appen. iOS bestämmer när uppdateringar visas och kan avsluta kortet efter åtta timmar. Inspelningen påverkas inte av att kortet försvinner.

Kartbilden skickas direkt i ActivityKit-uppdateringen inom dess storleksgräns. Inga App Groups, Apple-certifikat, pushserver eller betalt utvecklarkonto behövs i byggflödet. Funktionen är en testversion; faktisk visning, uppdatering och SideStore-signering behöver provas på fysisk iPhone.

## Hämta och installera

1. Öppna **Actions** och välj den senaste gröna körningen av **Bygg Stig för iPhone**.
2. Hämta artefakten **Stig-iPhone**, packa upp ZIP-filen och välj `Stig.ipa`.
3. Installera SideStore via Windows enligt [SideStores guide](https://docs.sidestore.io/docs/installation/install.html).
4. Med Wi-Fi och LocalDevVPN aktiva: välj **SideStore → My Apps → +** och IPA-filen. **Behåll widgettillägget** om SideStore frågar.
5. Installera som uppdatering av Stig. Avinstallera inte den gamla appen eftersom turerna sparas lokalt. Exportera gärna viktiga turer till GPX först.
6. Starta en kort provtur utomhus, tillåt Exakt plats och lås skärmen. Kontrollera kartbildens klockslag, statistik, paus, fortsätt och spara.

Förnya både SideStore och Stig före sju dagar via telefonen med Wi-Fi. Tillägget kan använda ett extra App-ID hos Apple. Windows behövs normalt vid första SideStore-installationen, och ibland igen om parkopplingen upphör.

## Källkod och verifiering

`Stig-iPhone-projekt.zip` innehåller hela Swift/Xcode-projektet, 21 modelltester, byggskript och `INSTALLERA-WINDOWS.md`. Byggflödet packar upp projektet, kör modelltesterna och bygger båda arm64-binärerna (Stig och StigLive) till en osignerad IPA på en standardrunner med macOS. Flödet körs bara i publika repo.

Testerna täcker bland annat GPS-filter, pauser, höjd/summan nedför, maxfart över minst fem sekunder, GPX, begränsad låsskärmsdata och spåröversiktens segment. Ett grönt bygge verifierar kompilering och modelltester. Det verifierar inte låsskärmens verkliga visning, GPS eller batteriförbrukning på din iPhone. Svep inte bort Stig från appväxlaren under inspelning.

Turerna lagras lokalt; GPX används för säkerhetskopiering och flytt mellan appar. Kartor: © OpenStreetMap, SRTM, OpenTopoMap (CC BY-SA). Kartleverantören tar emot förfrågningar för de kartutsnitt som visas.
