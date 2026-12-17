# Assurance qualité d'un site web — skill pour Claude

Un skill pour [Claude](https://claude.ai) (Claude.ai, Claude Code, Claude Desktop) qui applique une **démarche d'assurance qualité et de test logiciel** à n'importe quel site web en développement : exigences testables, plan de test, cas de test, sécurité, fiches d'anomalies et rapport final avec une décision **Validé / Validé avec réserves / Non validé**.

> Un site qui « marche » n'est pas forcément un site de qualité. Ce skill aide Claude à le démontrer, preuves à l'appui.

## Ce que fait le skill

Claude suit une méthode en 10 étapes, inspirée des normes et référentiels reconnus (ISO 9000, ISO/IEC 25010, CMMI, ISTQB, IEEE 730 / 829, ISO/IEC/IEEE 29119) :

1. **Cadrer la qualité** : erreur / défaut / défaillance, AQ vs CQ, vérification vs validation, grille ISO/IEC 25010.
2. **Plan qualité** (IEEE 730) quand le projet n'en a pas.
3. **Revues et outils** : revue de PR, inspection, métriques (DDP, couverture, complexité cyclomatique), CI.
4. **Exigences** : les rendre mesurables, critères d'acceptation en Gherkin, matrice de traçabilité.
5. **Principes du test** ISTQB.
6. **Niveaux et types de tests** : unitaire, intégration, système, acceptation, performance, accessibilité, sécurité (OWASP Top 10).
7. **Conception des cas de test** : partitions d'équivalence, valeurs limites, tables de décision, couverture de branches.
8. **Mise en œuvre** : test basé sur les risques, TDD / BDD, pyramide des tests, cycle de vie des anomalies.
9. **Rapport et décision** de mise en production.
10. **Au quotidien** : Jira / GitHub Issues, Definition of Done, usage responsable de l'IA.

Règle d'or : Claude ne déclare jamais un test réussi s'il ne l'a pas réellement exécuté.

## Installation

### Claude.ai ou Claude Desktop

Ce dépôt est un plugin Claude qui contient le skill.

1. Sur cette page GitHub, cliquez sur **Code → Download ZIP**.
2. Dans Claude, ouvrez **Plugins → Add → Upload plugin** et importez le zip tel quel, sans le décompresser.
3. Le skill est disponible dans vos conversations.

### Claude Code

Copiez le dossier du skill dans vos skills personnels :

```bash
# macOS / Linux
git clone https://github.com/Hodson-dev007/skill-assurance-qualite-web.git
mkdir -p ~/.claude/skills
cp -r skill-assurance-qualite-web/skills/assurance-qualite-site-web ~/.claude/skills/
```

```powershell
# Windows (PowerShell)
git clone https://github.com/Hodson-dev007/skill-assurance-qualite-web.git
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse skill-assurance-qualite-web\skills\assurance-qualite-site-web "$HOME\.claude\skills\"
```

Pour un seul projet, copiez-le plutôt dans `.claude/skills/` à la racine du projet.

## Exemples de demandes

- « Fais une évaluation qualité ISO 25010 de mon site avant la mise en production. »
- « Transforme ces exigences en critères d'acceptation Gherkin avec une matrice de traçabilité. »
- « Écris les cas de test du formulaire d'inscription (valeurs limites et partitions d'équivalence). »
- « Rédige une fiche d'anomalie pour ce bug, avec sévérité et priorité séparées. »
- « Prépare un plan de test IEEE 829 pour la fonctionnalité de paiement. »
- « Donne-moi un rapport de test avec une décision Validé / Validé avec réserves / Non validé. »

Le skill répond en français ; le code et les identifiants restent en anglais.

## Structure

```
.claude-plugin/plugin.json                   # la fiche du plugin
skills/assurance-qualite-site-web/SKILL.md   # le skill
```

## Données

Le plugin ne contient que des instructions en texte (Markdown et JSON). Il n'exécute aucun script, n'envoie aucune donnée à un service externe, ne se connecte à aucun serveur et ne stocke rien. Le skill rappelle aussi de ne jamais transmettre de données réelles ou de secrets à un outil externe pendant les tests.

## Crédits

Ce skill est un **résumé personnel** des notions vues dans le cours **INF1327 « Assurance qualité et test de logiciel »** enseigné par **Dario Donou**. Il ne reproduit pas le support de cours. Merci à lui pour cet enseignement.

Les normes citées (ISO, IEEE, ISTQB, OWASP) appartiennent à leurs organismes respectifs ; ce projet n'est affilié ni à eux ni à Anthropic.

## Contribuer

Les suggestions sont bienvenues : ouvrez une *issue* ou une *pull request*. Si le skill vous est utile, une ⭐ aide d'autres personnes à le trouver.

## Licence

[MIT](LICENSE)
