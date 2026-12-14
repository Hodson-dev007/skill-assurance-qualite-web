---
name: "assurance-qualite-site-web"
description: "Use to plan, check or validate the quality of any website in development: QA plan, requirements, test design, security, bug reports and go/no-go test report (based on the INF1327 QA course)."
---

# Assurance qualité d'un site web en développement

Inspiré du cours INF1327 « Assurance qualité et test de logiciel » (ISO 9000, ISO/IEC 25010, CMMI, ISTQB, IEEE 730/829, ISO 29119). Répondre en français ; code et identifiants en anglais.

But : démontrer, preuves à l'appui, que le site est conforme aux exigences explicites, aux attentes implicites et aux normes. Un site qui « marche » n'est pas forcément un site de qualité.

## Quand l'utiliser
- Avant de coder une fonctionnalité (exigences, critères d'acceptation).
- Pendant le développement (revues, tests unitaires, intégration).
- Avant une mise en production (tests système, recette, rapport, décision).

## Méthode (suivre dans l'ordre)

### 1. Cadrer la qualité (ch. 1-3)
- Vocabulaire : erreur (humaine) → défaut (dans le code) → défaillance (observée).
- AQ = processus (prévenir) ; CQ = produit (détecter) ; test = partie du CQ.
- Vérification : « construit-on le produit correctement ? » (conforme à la spec). Validation : « construit-on le bon produit ? » (conforme au besoin).
- Grille ISO/IEC 25010 à passer pour chaque site : adéquation fonctionnelle, performance, compatibilité, utilisabilité/accessibilité, fiabilité, sécurité, maintenabilité, portabilité, sûreté.
- Adapter le niveau d'AQ à la criticité (paiements, données personnelles = critique).
- Amélioration continue PDCA : Planifier, Réaliser, Vérifier, Agir.

### 2. Plan qualité (PAQL, IEEE 730)
Si le projet n'en a pas, proposer un plan court : objet, références, responsabilités, normes de code, revues prévues, stratégie de test, gestion des anomalies, outils, gestion de configuration (Git, branches, versions testées = versions livrées), enregistrements.

### 3. Outils et revues (ch. 4)
- Revues sans exécuter : revue de PR, walkthrough, revue technique, inspection (checklist), audit.
- Métriques : densité de défauts, DDP (défauts trouvés avant livraison / total), couverture de branches, complexité cyclomatique V(G) = E − N + 2, MTBF.
- Outillage web type : Git + CI (GitHub Actions), analyse statique (ESLint, tsc, SonarQube), tests (Jest/Vitest, Playwright/Cypress, Postman, k6/JMeter), suivi (Jira / GitHub Issues).
- Gestion des changements : demande → analyse d'impact → approbation.

### 4. Exigences (ch. 5, shift-left)
- Chaque exigence : claire, complète, cohérente, testable, traçable, réalisable.
- Réécrire les exigences floues en mesurables (« rapide » → « réponse < 2 s dans 95 % des cas »).
- Écrire les critères d'acceptation en Gherkin (Étant donné / Quand / Alors).
- Tenir une matrice de traçabilité : Exigence | Description | Module | Cas de test | Statut. Signaler toute exigence non couverte.

### 5. Principes du test (ch. 6, ISTQB)
1. Le test montre la présence de défauts, pas leur absence.
2. Le test exhaustif est impossible : prioriser par risque.
3. Tester tôt coûte moins cher.
4. Les défauts se regroupent : cibler les modules fragiles.
5. Paradoxe des pesticides : renouveler les tests.
6. Le test dépend du contexte.
7. Absence de bugs ≠ site utile.
Processus : planification, analyse, conception, implémentation, exécution, clôture. Tester ≠ déboguer ; après correction : re-test puis régression.
Test statique (revue, lint) et dynamique (exécution) : faire les deux.

### 6. Niveaux et types de tests (ch. 7, cycle en V)
- Unitaire : fonctions isolées, cas limites, mocks/stubs, objectif ≈ 80 % des branches, lancé à chaque commit.
- Intégration : API, base de données, services tiers (paiement simulé par bouchon).
- Système (end-to-end) : parcours complets dans un environnement proche de la prod.
- Acceptation : UAT par les utilisateurs, recette opérationnelle (sauvegarde, reprise), alpha/bêta ; procès-verbal de recette.
- Non fonctionnel : performance (charge, stress, endurance, pic, volume), compatibilité navigateurs et mobiles, accessibilité, utilisabilité.
- Sécurité : SAST, analyse des dépendances (SCA), DAST (OWASP ZAP), OWASP Top 10 (contrôle d'accès, configuration, chaîne d'approvisionnement, crypto, injection…). Pentest seulement avec autorisation écrite.
- Liés aux changements : re-test, régression, smoke test après chaque déploiement.

### 7. Concevoir les cas de test (ch. 8-9)
- Format d'un cas : ID, exigence couverte, préconditions, données, étapes, résultat attendu, résultat obtenu, statut (réussi / échoué / bloqué).
- Boîte noire : partitions d'équivalence, valeurs limites (min−1, min, max, max+1), tables de décision, transitions d'états, cas d'utilisation.
- Boîte blanche : couverture instructions < branches < conditions / MC/DC < chemins ; au moins V(G) tests par fonction complexe. La couverture ne prouve pas l'absence de défauts.
- Utiliser les deux : la boîte noire trouve les fonctions manquantes, la boîte blanche le code mort.

### 8. Mettre en œuvre (ch. 10)
- Plan de test (IEEE 829 / 29119) : périmètre, approche, environnements, critères d'entrée et de sortie, risques, calendrier.
- Test basé sur les risques : Risque = Probabilité × Impact ; tester d'abord le critique.
- TDD (Rouge → Vert → Refactoriser), BDD (Gherkin), ATDD.
- Pyramide : beaucoup d'unitaires, des tests API, peu de tests UI. Automatiser le répétitif et la régression ; garder manuel l'exploratoire et l'utilisabilité.
- Anomalies : cycle Nouvelle → Assignée → Corrigée → Vérifiée → Fermée (ou Rejetée / Réouverte). Fiche : titre, étapes pour reproduire, attendu vs obtenu, environnement, preuve, sévérité (impact technique) et priorité (urgence métier) séparées.

### 9. Valider et rapporter (ch. 11)
- Indicateurs : cas exécutés / réussis / échoués / bloqués, anomalies ouvertes par sévérité, couverture des exigences.
- Décision : Validé (critères de sortie atteints) / Validé avec réserves (anomalies mineures, plan de correction) / Non validé (anomalie bloquante ou critique ouverte, exigence majeure non couverte).
- Le testeur informe ; le client ou le propriétaire décide de la mise en production.
- Rapport de synthèse : périmètre, versions testées, résultats, anomalies restantes, risques, recommandation.

### 10. Au quotidien (ch. 12-14)
- Suivi dans Jira ou GitHub Issues : une user story = critères d'acceptation + cas de test liés + anomalies liées ; « Definition of Done » inclut tests passés et revue.
- L'IA peut générer des idées de cas de test, des données et des scripts, mais tout résultat est revu par un humain ; ne jamais envoyer de données réelles ou secrets à un outil externe.

## Livrable attendu
Selon la demande, produire un ou plusieurs de : grille ISO 25010 remplie, matrice de traçabilité, plan de test, cas de test, fiches d'anomalies, rapport de synthèse avec décision Validé / Validé avec réserves / Non validé. Ne jamais déclarer un test réussi s'il n'a pas été réellement exécuté.