Classification multimodale des aliments — Food-101
Présentation
Ce projet explore la classification multimodale en combinant deux types d'informations : des images d'aliments et les titres textuels qui leur sont associés.

L'objectif est de prédire la catégorie d'un aliment en exploitant à la fois son apparence visuelle et les informations contenues dans le texte. Le projet s'appuie sur un sous-ensemble de 20 catégories du jeu de données Food-101.
Approche
Le travail est organisé autour des étapes suivantes :
1. Exploration et préparation des données : organisation des images et des titres associés, puis vérification des données.
2. Prétraitement : préparation des images et nettoyage des textes.
3. Branche visuelle : utilisation d'un réseau de neurones convolutif (CNN) pour extraire les caractéristiques des images.
4. Branche textuelle : utilisation d'un réseau LSTM pour représenter les informations textuelles.
5. Fusion multimodale : combinaison des représentations visuelles et textuelles.
6. Classification : prédiction de l'une des 20 catégories alimentaires.
7. Évaluation : analyse des performances du modèle à l'aide de mesures et de visualisations adaptées.
