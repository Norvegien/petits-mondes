# Petits Mondes

Une collection de jeux incrémentaux (*idle games*) jouables dans le navigateur, dans l'esprit de *A Dark Room* et *Universal Paperclips*.
Tout commence petit (un carré de terre, une pelle, une goutte d'eau, un murmure) et grandit à l'infini, même quand on ne regarde pas.

**▶ Jouer : https://norvegien.github.io/petits-mondes/**

| Jeu | Concept | Mécanique centrale |
|---|---|---|
| [Le Champ](le-champ/) | Une ferme de blé qui finit par couvrir des planètes | Bâtiments à coût exponentiel, améliorations, recherche infinie, prestige par saisons |
| [Le Puits](le-puits/) | Creuser toujours plus profond, vers quelque chose qui frappe en bas | Arbitrage forage / extraction : chaque strate rapporte ×1,3 mais résiste ×3,2 |
| [Le Bocal](le-bocal/) | Un écosystème algues → daphnies → poissons | Modèle proie-prédateur (Lotka-Volterra + croissance logistique) : prélever sans faire s'effondrer |
| [La Rumeur](la-rumeur/) | Une rumeur qui part d'un village et gagne le monde | Exagération contre crédibilité : propagation logistique avec oubli |

## Technique

- **HTML, CSS et JavaScript vanilla**, un seul fichier par jeu, aucune dépendance ni build.
- **Rendu** : Canvas 2D (bocal animé, carte de propagation, courbes de population) et DOM.
- **Sauvegarde** : `localStorage`, avec progression hors ligne (jusqu'à 8 h) recalculée au retour.
- **Simulation** :
  - Le Bocal intègre ses équations différentielles par petits pas (20 ms) pour rester stable.
  - La Rumeur utilise la **solution exacte** de l'équation logistique : une absence de 8 h se calcule en une seule opération, sans dérive numérique.
- **Interface** : mise à jour du DOM uniquement quand une valeur change, achats robustes au redessin des boutons (le jeu retient *quel* achat a été pressé, pas l'élément), clavier et `prefers-reduced-motion` respectés.

## Équilibrage

Le piège classique d'un jeu incrémental : si les sources de revenu, combinées, rapportent plus vite que les prix n'augmentent, le jeu s'emballe au lieu de ralentir.
Les premières versions du Puits et du Bocal tombaient dedans (fin du contenu en 10 minutes).

La correction a consisté à mesurer, pour chaque levier, le rapport entre ce qu'il rapporte et ce que coûte le suivant, puis à garder **la somme de ces exposants sous 1**.
Les rythmes ont été vérifiés par **simulation** (un joueur automatique qui achète l'option la plus rentable) avant publication. Pour La Rumeur, par exemple : Bourg vers 6 min, Pays vers 40 min, Monde vers 2 h, puis la progression ralentit.

## Lancer en local

Ouvrir `index.html` dans un navigateur suffit. Ou, avec un petit serveur :

```bash
python -m http.server 8000
# puis http://localhost:8000
```

## Méthode

Jeux conçus, testés et itérés avec l'aide d'une IA (Claude), de l'idée à l'équilibrage par simulation.

---

Martin Boudras · [martinboudras.fr](https://martinboudras.fr)
