# Blokkendok

Een schuifpuzzel voor één speler. Sleep elk blok over het ponton naar de poort in zijn eigen kleur tot het dok leeg is.

- 100 levels die steeds lastiger worden en allemaal oplosbaar zijn
- Elke dag een nieuwe dagpuzzel, makkelijk op maandag en lastig op zondag, met een reeks
- Vaste palen, pijlblokken die maar in één richting schuiven en bevroren blokken die smelten als er genoeg andere weg zijn
- Vier seizoenen die vanzelf met de kalender meewisselen, of zelf te kiezen onder de levelknop
- Sterren op basis van het kleinst mogelijke aantal zetten, met hints en onbeperkt terugdraaien
- Installeerbaar als app en speelbaar zonder internet

## Op je iPhone zetten

Open de pagina in Safari, tik op Deel en kies Zet op beginscherm.

## Techniek

Alles staat in `index.html`, zonder bibliotheken en zonder bouwstap. De levels staan bovenaan het script in `LEVELS`, met `par` als het kleinst mogelijke aantal zetten. Level 26 en hoger en de 364 dagpuzzels in `DAG` zijn ingepakt tot korte regels, de uitleg staat erbij. Na 52 weken begint de rij dagpuzzels opnieuw. `sw.js` zorgt voor offline spelen. De voortgang staat in de browser van de speler (`localStorage`).

## Een nieuwe versie uitbrengen

Hoog het versienummer op in `sw.js` en in `<meta name="versie">` in `index.html`. Beide nummers moeten gelijk zijn. De app op de telefoon ziet de update bij het openen en toont een knop om bij te werken. De voortgang blijft staan.

## Lokaal draaien

Lokaal draaien kan met `python3 -m http.server`.

De lettertypen Lilita One en Nunito vallen onder de SIL Open Font License, zie de map `fonts`.
