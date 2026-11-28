# Codes Météo Marine suspendus (A.C.I.S Marine)

`bloques.txt` : une **empreinte** par ligne (jamais le code, le nom ni le téléphone du client).
Écrit par le bouton « ⛔ Bloquer » des générateurs de codes (PC et téléphone).

Toutes les 10 minutes, le robot de `acis2025/meteo-courants` lit ce fichier, le **signe** avec la clé des
mises à jour et le publie dans la release `appli`. Les programmes Météo Marine ne croient que la liste signée :
modifier ce dépôt sans passer par le robot ne bloque personne.