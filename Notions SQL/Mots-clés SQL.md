## 1. **Mots-clés de manipulation de données (DML)**

- **SELECT** : lire des données.
    
- **INSERT** : insérer une ligne.
    
- **UPDATE** : modifier une ou plusieurs lignes.
    
- **DELETE** : supprimer des lignes.
    
- **MERGE** : fusionner (INSERT/UPDATE conditionnel).
    

---

## 2. **Mots-clés de définition de données (DDL)**

- **CREATE** : créer table, vue, index…
    
- **ALTER** : modifier un objet existant.
    
- **DROP** : supprimer un objet.
    
- **TRUNCATE** : vider une table (rapide, irréversible).
    
- **RENAME** : renommer un objet.
    

---

## 3. **Contrôle de transaction (TCL)**

- **BEGIN / START TRANSACTION** : commencer une transaction.
    
- **COMMIT** : valider.
    
- **ROLLBACK** : annuler.
    
- **SAVEPOINT** : point intermédiaire pour rollback partiel.
    
- **SET TRANSACTION** : configurer isolation/priorité.
    

---

## 4. **Contrôle d’accès (DCL)**

- **GRANT** : accorder droits.
    
- **REVOKE** : retirer droits.
    

---

## 5. **Clauses de requêtes**

- **FROM** : source des données.
    
- **WHERE** : filtres conditionnels.
    
- **GROUP BY** : regroupement.
    
- **HAVING** : filtre après GROUP BY.
    
- **ORDER BY** : tri.
    
- **LIMIT / OFFSET** : pagination (MySQL/PostgreSQL).
    
- **FETCH / OFFSET** : pagination SQL standard.
    
- **DISTINCT** : valeurs uniques.
    

---

## 6. **Opérateurs logiques**

- **AND** / **OR** / **NOT**
    
- **IN** : liste de valeurs.
    
- **BETWEEN** : intervalle.
    
- **LIKE** : correspondance texte.
    
- **IS NULL / IS NOT NULL**
    

---

## 7. **Jointures**

- **INNER JOIN**
    
- **LEFT JOIN**
    
- **RIGHT JOIN**
    
- **FULL JOIN**
    
- **CROSS JOIN**
    
- **UNION** / **UNION ALL**
    

---

## 8. **Structures de données**

- **PRIMARY KEY** : clé primaire.
    
- **FOREIGN KEY** : clé étrangère.
    
- **UNIQUE** : contrainte d’unicité.
    
- **CHECK** : contrainte logique.
    
- **DEFAULT** : valeur par défaut.
    
- **INDEX** : index.
    
- **VIEW** : vue.
    
- **MATERIALIZED VIEW** : vue matérialisée.
    

---

## 9. **Fonctions d’agrégation**

- **COUNT()** : nombre de lignes.
    
- **SUM()** : somme.
    
- **AVG()** : moyenne.
    
- **MIN() / MAX()**
    

---

## 10. **Fonctions scalaires courantes**

- **UPPER() / LOWER()** : texte.
    
- **LENGTH()** : longueur.
    
- **SUBSTRING()** : sous-chaîne.
    
- **ABS()**, **ROUND()**, **CEIL()**, **FLOOR()**
    
- **NOW()**, **CURRENT_DATE**, **CURRENT_TIMESTAMP**
    

---

## 11. **Contrôle logique (PL/pgSQL, T-SQL, PL/SQL)**

(non SQL standard mais très utilisés)

- **IF / ELSE**
    
- **CASE**
    
- **LOOP**, **WHILE**, **FOR**
    
- **RETURN**