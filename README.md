# # Smart Energy Dashboard — Prototype Multi-Usines (Simulé)

## Concept général
Ce tableau de bord intelligent simule en temps réel la gestion et la redistribution d'énergie entre plusieurs usines, agissant comme un « chef d'orchestre énergétique ».  
Le système se met à jour automatiquement toutes les 2 secondes pour :
- simuler les besoins des usines ;
- redistribuer l'énergie disponible (logique IA / 5G simulée) ;
- afficher les résultats sous forme de graphiques et textes explicatifs.

## Architecture — Les 3 pièces clés
1. **Le Déclencheur (Intervalle)**  
   - Composant : `dcc.Interval` (id=`interval-component`)  
   - Rôle : minuterie qui déclenche la mise à jour toutes les 2 secondes.

2. **Le Cerveau (Callback)**  
   - Fonction : `update_graph(n)`  
   - Étapes :  
     1. Simuler la consommation par usine.  
     2. Appliquer la logique de redistribution (ex : prélever l'excédent des usines >90% et redistribuer aux usines <60%).  
     3. Construire le graphique et le texte explicatif.

3. **L'Affichage (Output)**  
   - Composants : `dcc.Graph` et `html.Div`  
   - Rôle : afficher les barres de consommation, la consommation après redistribution et la description des ajustements.

## Fonctionnalités incluses (prototype)
- Simulation en temps réel (2s) des consommations.
- Redistribution simple basée sur seuils (90% / 60%).
- Graphiques Plotly (consommation actuelle, après redistribution, différence).
- Texte synthétique décrivant la redistribution par usine.

## Améliorations recommandées (pour prototype avancé)
- Simulateur multi-capteurs (courant, tension, température, vibration, consommation).  
- Historique temporel & stockage (SQLite/CSV) pour tracer l'évolution.  
- Algorithme d'optimisation (priorités, contraintes, optimisation linéaire ou heuristique).  
- UI : sélecteur d'usine, alertes colorées, tableaux d'état, dashboard multi-cartes.  
- Simulation de flux IoT (MQTT/HTTP) / démonstration « comme si » via 5G.  

## Lancer le prototype
1. Installer les dépendances :
```bash
pip install dash plotly
