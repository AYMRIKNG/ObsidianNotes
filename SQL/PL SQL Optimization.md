Explain plan : voir comment Oracle exécute la requête ( temps, bytes, ligne, cout CPU)
Jointure : utiliser le bon type de jointure
Index : utiliser intéligement les jointure pour pouvoir pointer rapidement ou ne pas ralentir les requette

Favoriser les jointure plutot que les multi requete

**BULK COLLECT** et **FORALL** permet d'éviter les multi select

- **Identifier** la requête lente (via AWR, ASH, SQL Trace).
- **Analyser** avec `EXPLAIN PLAN`.
- **Vérifier les statistiques** (DBMS_STATS).
- **Optimiser** (index, jointures, réécriture de requête).
- **Valider** les gains de performance (temps d’exécution, ressources CPU/IO)

**: Comment optimiser une requête SQL lente ?**  
👉 Plusieurs leviers possibles :
1. Vérifier les **index** sur les colonnes utilisées dans les filtres (`WHERE`, `JOIN`, `GROUP BY`).
2. Réécrire la requête pour limiter les sous-requêtes imbriquées → privilégier les **CTE (WITH)**.
3. Supprimer les `SELECT *` → ne récupérer que les colonnes nécessaires
4. Vérifier les **statistiques** de la base et, si besoin, les mettre à jour.
5. Limiter l’usage d’opérations coûteuses (`DISTINCT`, `ORDER BY`) si elles ne sont pas indispensables.
6. Décomposer une requête complexe en étapes intermédiaires


une table entité id nom   table risque id nom risk type id_entité score du risque 