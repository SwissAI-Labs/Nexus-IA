# Spécifications du projet : Coût Radar

> Document de cadrage pour un développement futur. La version actuelle est une maquette visuelle : les fonctions et choix ci-dessous sont proposés, pas encore implémentés.

## 1. Objectif

Créer un outil d’aide à la décision industrielle pour comparer plusieurs scénarios d’intervention selon les coûts directs, les impacts sur l’exploitation, les délais et les engagements contractuels. Chaque résultat doit être explicable, traçable et validé par l’utilisateur.

Parcours : contexte et données → coûts directs → options → exploitation et contrat → comparaison → validation et export.

## 2. Fonctions prévues

- Créer un dossier : site, équipement, description, dates, devise et responsable.
- Définir une situation de référence et plusieurs scénarios comparables, par exemple intervention immédiate, différée ou alternative.
- Saisir ressources, coûts, durées, arrêts, pertes et paramètres contractuels.
- Calculer chaque poste et son total, afficher les écarts à la référence, les hypothèses et les avertissements.
- Modifier, recalculer, sauvegarder et rouvrir les scénarios et leurs versions.
- Exporter une synthèse avec données, formules et provenance ; la décision finale appartient à l’utilisateur.

## 3. Briques techniques proposées

- **Moteur métier Python :** indépendant de l’interface, calculs reproductibles et détail explicable.
- **Validation :** Pydantic pour les modèles ; decimal.Decimal pour les montants avec arrondi explicite.
- **Stockage :** SQLite pour une première version locale ; PostgreSQL et SQLAlchemy si un usage partagé est nécessaire. Prévoir migrations et sauvegardes.
- **Interface :** application Python de bureau envisagée ; choix du framework à confirmer. Interface web React/FastAPI à étudier comme option.
- **Documents :** PyMuPDF pour les PDF ; PaddleOCR ou autre OCR pour les scans si nécessaire. Extraction par AI éventuellement, avec validation humaine et choix explicite du traitement local ou externe.
- **Exports :** PDF et tableur ; JSON pour les échanges structurés. Bibliothèques à choisir.
- **Tests :** pytest pour les calculs, la comparaison et les cas limites.
- **Optimisation future :** OR-Tools si la recherche d’une solution sous contraintes le justifie ; inutile pour comparer quelques scénarios saisis manuellement.

## 4. Modèle de données proposé

### Dossier
Identifiant, titre, description, site ou actif, responsable, devise, horizon temporel, dates, statut et documents. Devise et période sont explicites.

### Scénario
Identifiant, dossier, nom, description, statut, référence, dates et durée prévue, hypothèses, coûts et impacts. Conserver un instantané des données et de la version des règles.

### Poste de coût
Catégorie (main-d’œuvre, matériel, déplacement, sous-traitance, exploitation, pénalité ou autre), libellé, quantité, unité, prix unitaire, devise, période, source, justification et validation. Une donnée manquante reste inconnue et ne devient pas zéro automatiquement.

### Impact d’exploitation
Durée, unité, taux, périmètre, hypothèses et source. Calendriers et chevauchements à définir lorsque nécessaires.

### Clause contractuelle
Document et page, extrait, type, condition d’application, paramètres, période, plafond éventuel et validation. Les clauses ambiguës restent à confirmer.

### Résultat et traçabilité
Postes détaillés, total, écarts à la référence, avertissements, date, version du moteur, données utilisées et corrections manuelles. Distinguer données saisies, importées, estimées et proposées par AI.

## 5. Règles de calcul

1. Vérifier devise, période et unités ; refuser une conversion implicite. Toute conversion doit conserver taux, source et date.
2. Calculer chaque coût direct à partir des quantités et prix applicables, avec sa source.
3. Calculer les impacts d’exploitation selon les durées et taux définis. Éviter de compter deux fois une même perte.
4. Appliquer une pénalité uniquement lorsque la condition, la méthode et l’éventuel plafond sont fournis et validés. Ne supposer aucune règle contractuelle générale.
5. Total = coûts directs + impacts d’exploitation + pénalités applicables + autres postes explicitement inclus. Afficher les catégories et exclusions.
6. Écart = total du scénario − total de référence ; un écart négatif indique ici un coût inférieur. Les délais et autres critères restent séparés et ne sont pas automatiquement convertis en argent.
7. Définir le moment et le mode d’arrondi ; traiter valeurs nulles, inconnues, bornes et valeurs négatives autorisées ; conserver la précision pendant le calcul.
8. Signaler les hypothèses sensibles et permettre de les modifier pour observer leur effet.

### Exemple illustratif

Scénario A : 10 000 CHF de coûts directs + 4 h d’arrêt × 2 000 CHF/h + 0 CHF de pénalité validée = 18 000 CHF. Scénario B : 6 000 CHF + 8 h × 2 000 CHF/h + 3 000 CHF de pénalité validée = 25 000 CHF. Écart B − A : 7 000 CHF. Ces chiffres ne sont ni des tarifs réels ni une règle contractuelle.

## 6. Documents et assistance AI

L’import de devis, contrats ou rapports peut proposer des montants, dates et clauses avec leur source et, si possible, leur page. L’AI peut aider à classer ou résumer ; une personne vérifie et accepte chaque donnée avant le calcul. Afficher les champs incertains ou absents et ne jamais inventer de valeur. Définir si un traitement externe est autorisé avant d’envoyer des documents à un service tiers.

## 7. Interface envisagée

- **Contexte :** dossier, période, devise, périmètre et documents.
- **Coûts directs :** postes, quantités, tarifs, sources et commentaires.
- **Options :** création, duplication et édition des scénarios et de la référence.
- **Exploitation et contrat :** arrêts, pertes, clauses vérifiées et hypothèses.
- **Comparaison :** tableau et graphiques par catégorie, écarts, délais, incertitudes et accès au détail du calcul.
- **Validation et export :** vérification humaine, enregistrement de l’instantané et synthèse.

## 8. Qualité et confidentialité

Prévoir contrôles de saisie, historique des modifications, versions, sauvegarde et restauration. Définir les droits d’accès et le déploiement avec l’entreprise. Tester les imports, erreurs et cas limites. Les options de chiffrement et d’intégration sont à spécifier et vérifier pendant le développement.

## 9. Étapes proposées

1. Valider les besoins, types de coûts, règles contractuelles et exemples avec un utilisateur métier.
2. Construire le modèle et le moteur Python, avec des tests sur des cas calculés à la main.
3. Ajouter saisie, comparaison, traçabilité et enregistrement local.
4. Ajouter export et gestion des documents ; vérifier rendu et reproductibilité.
5. Expérimenter OCR/AI avec vérification humaine, puis envisager intégrations et optimisation selon les besoins.

## 10. Points à confirmer avant de coder

Devises, unités, horizon, catégories de coûts, formules et arrondis ; référence ; règles d’arrêt et de pénalité ; formats d’import/export ; usage local ou partagé ; confidentialité ; interface de bureau ou web ; critères de validation et jeux de tests métier.
