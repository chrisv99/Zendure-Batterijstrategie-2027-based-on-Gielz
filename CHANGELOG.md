# Changelog

Alle wijzigingen aan de batterijstrategie. Het versienummer staat in het bestand `VERSION`.

## Nog niet uitgebracht

- Planner: zit de batterij onder het minimum, dan kost dat tekort nu ook iets in de terugrekening. Daardoor laadt hij weer in de goedkoopste kwartieren in plaats van het laden uit te stellen naar duurdere kwartieren. Dit herstelt een fout uit 0.3.
- Planner: plant geen *Snel opladen* meer als de batterij al vol is.
- Planner: telt ook het verder wegzakken door het eigen verbruik in rust mee bij een batterij onder het minimum. Daardoor laadt hij ook bij kleine prijsverschillen in de goedkoopste kwartieren.
- Dashboard, grafiek *Prijs en plan*: gebouwd met echarts-card in plaats van apexcharts-card (dat project wordt niet meer onderhouden). Vier panelen onder elkaar met één tijdas: de prijs per kwartier gekleurd naar de modus met de terugleverprijs als stippellijn, de batterijstand (werkelijk en verwacht) met laden en ontladen per kwartier en de ontlaadlimiet, de verwachte zon en het verbruik, en een strook met de modus. De tooltip toont per kwartier de modus, prijzen, verwachte batterijstand, energiestromen, zon en verbruik. Op een smal scherm weer twee grafieken, Vandaag en Morgen. Installeer **echarts-card** via HACS of de Marketplace; apexcharts-card is niet meer nodig.
- Dashboard, grafiek *Prijs en plan*: de lijn van de werkelijke batterijstand loopt door als de sensor even onbereikbaar was, in plaats van een gat te tonen.
- Dashboard, kaart *Verwacht netto resultaat batterij*: rekent bij een batterij onder het minimum weer vanaf de echte beginstand van de dag. Het resultaat viel daardoor te laag uit.

## 0.3 — 30 november 2026

- Planner en simulatie rekenen vanaf het echte laadpercentage, ook als de batterij onder het minimum is weggezakt. Dat tekort is niet te ontladen en wordt bij laden eerst aangevuld.
- Nieuwe instelling *Eigen verbruik batterij in rust* (helper `strategie_eigen_verbruik_batterij`, in W, onder Instellingen › Rendement). Planner en verwachte batterijstand trekken dat verbruik elk kwartier af. Op 0 W rekent de planner als voorheen.
- Dashboard, grafiek *Prijs en plan*: op een smal scherm (telefoon) twee grafieken, Vandaag en Morgen, zonder legenda en zonder as voor het batterijpercentage. Op een breed scherm blijft het één grafiek van 48 uur.
- Dashboard, grafiek *Prijs en plan*: voorbije kwartieren tonen de modus waarin de batterij echt draaide (lichter weergegeven) en een lijn met het werkelijke batterijpercentage.

## 0.2 — 26 november 2026

- Nieuwe optionele module Apart apparaat (`optionelemodules/apart-apparaat/`): meet het verbruik van één apparaat (bijvoorbeeld de airco) met een eigen meter. Het verbruiksprofiel leert dan het huisverbruik zonder dat apparaat; een apart apparaatprofiel telt per dag mee in de planning, met de knoppen *Apparaat meenemen vandaag* en *morgen*. De automatisering *apparaat dagwissel* zet om middernacht vandaag op de stand van morgen.
- Verbruik meten: slaat met de module ook de meterstand van het apparaat op en leert beide profielen. Zonder de module verandert er niets.
- Invoer: telt het apparaatprofiel per dag op bij het verbruik (vandaag en morgen apart).
- Dashboard: blok *Apart apparaat* bij Instellingen en meldingen in het blok Controle.

## 0.1 — 18 november 2026

Eerste versie.

- Basismodule: planner, prijzen, bronnen, verbruik meten en bijleren, modus sturen, dashboard.
- Optionele module Kosten bijhouden: werkelijke kosten per dag op het dashboard, met een waarschuwing als de automatisering is uitgezet.
- Optionele module Reeks en fasebeperking: laadreeksen, het maximale oplaad- en ontlaadvermogen en de fasebegrenzing (helper `strategie_max_fasestroom`, instelbaar onder Instellingen › Vermogen).
- Bestanden verdeeld over `basismodule/` en `optionelemodules/`.
