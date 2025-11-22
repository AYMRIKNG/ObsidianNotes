## Biais vs Variance : comprendre l’équilibre essentiel

En apprentissage automatique, l’erreur totale peut être décomposée en deux grandes sources :

$$
  
\text{Erreur} = \text{Biais}^2 + \text{Variance} + \text{Bruit}  

$$

(Le terme _bruit_ représente la part irréductible liée à l’aléa du monde réel ou aux erreurs de mesure.)

---

## Biais : quand le modèle est trop simple

Le **biais** représente l’erreur due au fait que le modèle est _trop rigide_ et n’arrive pas à capturer les vraies relations dans les données.

- Un modèle très simple → **biais élevé**
    
- Il “sous-apprend” (_underfitting_)
    
- Il généralise mal car il ne sait pas représenter la complexité du phénomène réel
    

**Ex:** utiliser toujours la même recette pour tous les plats, même si certains demandent plus d’épices

---

## Variance : quand le modèle est trop sensible aux données

La **variance** correspond à l’instabilité du modèle : il change trop selon l’échantillon de données utilisé.

- Un modèle très complexe → **variance élevée**
    
- Il "sur-apprend" (_overfitting_)
    
- Il colle trop au bruit ou aux anomalies du jeu de données
    

**Ex:** apprendre par cœur chaque exemple au lieu de comprendre la règle 

---

## L’objectif : trouver l’équilibre

L’apprentissage automatique consiste à **trouver un compromis optimal entre biais et variance**.

- Trop de biais → modèle trop simple
    
- Trop de variance → modèle trop complexe
    
- Le bon compromis → erreur de généralisation minimale
    

C’est ce point d’équilibre qui permet d’obtenir un modèle **précis et robuste** sur de nouvelles données.

---

## Cas idéal (théorique)

La prédiction optimale est :


$$
q(D) = p  

$$

C’est-à-dire que le modèle produit exactement la distribution vraie →  
**biais = variance = 0**, mais cela n’arrive jamais en pratique.
