

### Het ophalen van de Git repository van GitHub:

1. Log in op je GitHub account en navigeer naar de repository van studievereniging Indicium.
2. Klik op de knop "Clone or download" en kopieer de URL van de repository.

### Het instellen van je ontwikkelomgeving:

0. Als je nog geen Node.js (NPM) hebt download en installeer deze dan. [van de node js website](https://nodejs.org/en/download/)
Kies dan voor de LTS versie. 20 LTS is prima (21 werkt nog niet in januari 2024)
1. Installeer [VS Code](https://code.visualstudio.com/) als je deze nog niet hebt.
2. Open VS Code en druk op Ctrl+Shift+P (of Cmd+Shift+P op macOS) om het Command Palette te openen.
3. Typ "Git: Clone" en selecteer deze optie. Plak de gekopieerde URL van de repository en druk op Enter.
4. Kies een locatie op je computer waar je de repository wilt opslaan.

### Het aanpassen van de Vue site:

1. Open de gekloonde repository in de gewenste map van de Vue site in VS Code.
2. Maak de gewenste aanpassingen in de bestanden. Kijk in de hoofstukken VUE en Pinia over hoe de website werkt

### Het indienen van een pull request:

1. Nadat je tevreden bent met de aanpassingen en deze getest hebt, open je het Source Control paneel in VS Code door te klikken op het Git-icoontje aan de linkerkant van de zijbalk.
2. Typ een korte en duidelijke beschrijving van je wijzigingen in het invoerveld bovenaan en klik op de vinkjes om de wijzigingen te bevestigen.
3. Klik op de drie puntjes bovenaan het Source Control paneel en selecteer "Push". Hierdoor worden je wijzigingen naar de GitHub repository gepusht.
4. Ga naar de repository op GitHub en navigeer naar het tabblad "Pull Requests". Klik op de knop "New pull request" om een nieuw verzoek aan te maken.
5. Om met het sluiten van de pull request de bijbehorende issue automatisch te laten sluiten, schrijf ergens in de beschrijving: `closes #<issuenr>`. Bijvoorbeeld: `closes #24`.
6. Controleer de wijzigingen en beschrijving opnieuw en klik op de knop "Create pull request" om het verzoek in te dienen.

Gefeliciteerd! Je hebt zojuist je eerste wijzigingen aan de Vue site van studievereniging Indicium gemaakt en een pull request ingediend. Nu is het wachten op de beoordeling en goedkeuring van je mede-ICT commissieleden. Veel succes met je verdere bijdragen aan het ICT-team van Indicium!