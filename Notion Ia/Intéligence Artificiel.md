# **Fondement de l’IA**

- [Modèle d’Ising (physique statistique) ](obsidian://open?vault=PlanetFinance&file=Mod%C3%A8le%20d%E2%80%99Ising%20(physique%20statistique)): base conceptuelle des systèmes à énergie minimale.
    
- Réseau de Hopfield (1986) : réseau énergétique + mémoire associative, inspiré d’Ising.
    
- Perceptron (Rosenblatt, 1957) : premier neurone artificiel fonctionnel.
    
- Backpropagation (Hinton, Rumelhart, Williams, 1986) : fondement du deep learning moderne.
    
- Principe fondamental : représentation, optimisation, généralisation.
    

---

# **Les Math et l’IA**

- Algèbre linéaire : matrices, vecteurs, multiplications, espaces latents.
    
- Statistiques & probabilités : distributions, variance, gaussienne, entropie, KL divergence.
    
- Calcul différentiel : gradient, optimisation, descentes.
    
- Théorie de l’information : cross-entropy, log-loss.
    
- Concepts essentiels : biais/variance, loi normale, régularisation mathématique.
    

---

# **Réseaux de neuronne**

- Neurone moderne : somme pondérée + biais + activation (ReLU, GELU, Sigmoid, Softmax).
    
- Forward pass + backpropagation.
    
- Architectures :
    
    - MLP (fully connected).
        
    - CNN (vision).
        
    - RNN/LSTM/GRU (séquence).
        
    - Transformers (standard actuel en NLP et vision).
        
- Réseaux Hopfield : cas particulier (mémoire associative) issu du modèle d’Ising.
    

---

# **ML (Machine Learning)**

- Pipeline : définir → collecter → nettoyer → diviser (train/val/test) → entraîner → évaluer → déployer.
    
- Concepts clés :
    
    - Surapprentissage (overfitting) / sous-apprentissage.
        
    - Validation croisée (k-fold).
        
    - Feature engineering.
        
    - Imbalance des classes.
        
- Algorithmes : régression, SVM, kNN, arbres, Random Forest, Gradient Boosting.
    
- Métriques :
    
    - Classification : accuracy, F1, ROC-AUC.
        
    - Régression : MSE, MAE.
        

---

# **DL (Deep Learning)**

- Hyperparamètres : learning rate, nombre de couches, taille des couches, batch size.
    
- Optimizers : SGD, Adam, RMSProp.
    
- Normalisation : BatchNorm, LayerNorm.
    
- Initialisation des poids.
    
- Concepts clés :
    
    - Universal Approximation Theorem.
        
    - Dropout, régularisation L2.
        
    - Learning rate schedule (warmup, cosine decay).
        
- Importance des représentations (embeddings, contextes).
    

---

# **Importance de la Data**

/!\ Importance des donnée ! 

- Qualité des données > qualité du modèle.
    
- Nettoyage : outliers, doublons, incohérences.
    
- Prétraitement texte : tokenisation, normalisation, stopwords, lemmatisation.
    
- Représentations : TF-IDF, Word2Vec, GloVe, BERT embeddings.
    
- Extraction depuis Word/Excel → pipeline NLP → classification.
    
- Attention au **data leakage** (erreur critique en ML).
    
- Importance du labeling et de l’équilibrage des classes.
    

---

# **Algorithmie**

- Hyperparamètres :
    
    - Réseaux : lr, activations, couches.
        
    - Arbres : profondeur, nombre d’arbres, critère de split.
        
- Optimisation hyperparamètres : grid search, random search, bayesian optimization.
    
- Pipelines ML : preprocessing → vectorisation → modèle.
    
- MLOps : déploiement, monitoring, drift, réentraînement.
    
- Éthique : biais, confidentialité, robustesse.

# **Limites et Biais de l’IA**

**Limites techniques :**

- **Dépendance massive aux données** : bruit, manque de diversité = modèle défaillant.
    
- **Manque de généralisation** : modèles performants sur un domaine, fragiles ailleurs.
    
- **Boîte noire** : manque d’interprétabilité (surtout deep learning).
    
- **Calcul intensif** : coûts énergétiques, matériel spécialisé (GPU/TPU).
    
- **Sensibilité aux perturbations** : adversarial attacks, bruit léger => erreurs graves.
    
- **Data drift** : performance qui se dégrade avec le temps si les données changent.


**Biais et problèmes éthiques :**

- **Biais dans les données** → biais dans le modèle (genre, ethnie, socio-économie).
    
- **[[Surreprésentation - sous-représentation]]** → prédictions injustes. 
    
- **[[Corrélations non causales]]** : le modèle n’apprend pas la causalité.
    
- **[[Biais algorithmique]]** : certaines architectures amplifient les déséquilibres.
    
- **Transparence limitée** : difficile d’expliquer les décisions en environnement critique.
    
- **Risques de confidentialité** : memorisation d’informations sensibles.
  
- Discrimination
    

**Conséquence clé :**  
Une IA reflète **statistiquement** les données qu’elle voit, pas la réalité complète → nécessité d’audits, de tests et de mécanismes d’équilibrage.

Les limite tande à disparaitre