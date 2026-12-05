# Boussole

Page ouverte dans Telegram par le bouton « 🧭 Panorama » du bot de Norbert, un assistant personnel.
Elle lit dans le téléphone la position et la direction visée, puis les renvoie au bot avec `Telegram.WebApp.sendData`.
Elle n'envoie rien ailleurs.

- À plat : la direction du haut du téléphone. Debout : celle de l'appareil photo arrière.
- Position et boussole de Telegram (Bot API 8.0) ; sinon celles du navigateur.
- Couleur de la page selon la précision de la position (05/12/2026) : verte jusqu'à ± 20 m (et une vibration quand elle le devient), orange jusqu'à ± 50 m ou inconnue, rouge au-delà. Avant : seulement le texte « Position : ± N m », illisible en conduisant.
- Publiée par GitHub Pages : https://pmarmaroli.github.io/boussole/

Ce dépôt est public : n'y mettre aucun secret ni rien de privé.
