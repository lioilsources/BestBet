# ROADMAP — BestBet

Výzkumný projekt „Vlna“: pravděpodobnostní model hokejových zápasů a hint appka proti sázkovému trhu (nepřijímá sázky), Go + Postgres.

Rozdíl mezi plánem a skutečným stavem k **31. 12. 2026**, ověřeno proti hlavní větvi repa. Co z repa ověřit nejde, je označené „neověřeno“.

## Stav

- Stav: aktivní
- Poslední commit 2026-12-29

## Zbývá

- [ ] Brána G1 a A1 (edge proti trhu) neprošla; hint appka (Dnes / Zápas / Evaluace / Data) otevřena jako „informace z trhu“ (`Prompts/03-PLAN-M3-appka-hint.md`, `docs/DECISIONS.md`)
- [ ] M3b: sestavy a absence z veřejného NHL API, nové pravidlo jen po bráně B2; sestavy Allsvenskan neověřeny (`Prompts/04-PLAN-M3B-sestavy-a-provoz.md`, `docs/DECISIONS.md`)
- [ ] Provoz živých kurzů: kvóta OddsPapi free tieru neznámá, při 429 zpět na 3 h (`docs/DECISIONS.md` 2026-11-17)

## Údržba

Po milníku odškrtni hotové, doplň nové a oprav datum. Podrobnosti patří do plánů, tady je jen výtah.
