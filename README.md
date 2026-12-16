# Simulateur DJU — Méthode COSTIC

Application web autonome permettant de calculer les **Degrés Jours Unifiés (DJU)** selon la méthode **COSTIC (« professionnel de l'énergie »)** à partir d'une température de base modifiable (18 °C par défaut) et des températures journalières minimales (`Tn`) et maximales (`Tx`), avec station par défaut configurée sur **Riorges / Saint-Léger-sur-Roanne (`42253001`)**.

## Fonctionnalités

- Calcul journalier et cumulé des DJU selon la formule COSTIC (cas `Tn ≥ base`, `Tx ≤ base` et demi-saison `Tn < base < Tx`).
- Ajustement dynamique de la température de base (°C) et filtrage par plage de dates (date de fin par défaut à aujourd'hui).
- Sélection de station météorologique et gestion asynchrone des commandes / téléchargements CSV via l'API **Météo-France DPClim**.
- Importation de fichiers CSV ou collage direct, visualisation graphique interactive et export CSV des résultats.
- Sauvegarde locale des préférences et de la clé API par profil utilisateur (`localStorage`) avec gestion d'échéance à 6 mois.
