# Schéma cz-ndic_d2-itp-table-v2.1

DATEX II 3.4, vstupní soubor `DATEXII_3_D2Payload.xsd`.

* Schéma vzniklo ve webtoolu DATEX II 3.4 z `sel/cz-ndic_d2-itp-table.sel` (10. 12. 2026) a obsahuje anotace z modelu.
* Výběr je zúžený na obsah, který tabulka skutečně publikuje (produkce 2606 a vzorky). Proti verzi 2.0 je vypnuto
  128 nepoužitých tříd, 66 nepoužitých volitelných členů a literály, které vylučuje dokumentace (`confidentiality`,
  `informationStatus`, `accessType`, `elementDescriptor`, `hierarchyElementType`, `vehicleType`,
  `alertCAffectedDirection`). Číselníky služeb, vybavení, skupin uživatelů, plateb, zabezpečení, způsobu stání
  a dostupnosti zůstávají celé. Rozbor: `ndic-d2to3-interni/formaty/cz-ndic_d2-itp-table/README-zuzeni-profilu.md`.
* Asociační třídu `AssociatedFacility` (odkaz služby na bod zájmu) je ve webtoolu potřeba zapnout ručně
  i s členem `facilityReference`, jinak se vygeneruje prázdná.
* Soubory `DATEXII_3_EnergyInfrastructure.xsd` a `DATEXII_3_LocationExtension.xsd` po zúžení odpadly.
* Výčet `VehicleTypeEnum` hodnotu `heavyVehicle` neobsahuje. Dodávka GN 2026.06 ji měla ručně doplněnou; podle rozhodnutí
  z 9. 12. 2026 se jediné takové místo přeřadí na `lorry`.
