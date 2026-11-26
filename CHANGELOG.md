# Changelog

Alle wijzigingen aan de batterijstrategie. Het versienummer staat in het bestand `VERSION`.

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
