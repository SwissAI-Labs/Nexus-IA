# SPÉCIFICATIONS DU PROJET : PLATEFORME DE CAPP GÉNÉRATIVE (MÉCANIQUE DE PRÉCISION)

## 1. OBJECTIF DU SYSTÈME
Développer une application web full-stack de **CAPP Générative (Computer-Aided Process Planning)** destinée aux bureaux des méthodes en mécanique de précision (tournage, fraisage, électroérosion, rectification, traitements thermiques/surface, contrôle métrologique).

Le système doit rivaliser avec les solutions industrielles avancées (type *aPriori*, *Paperless Parts*, *SecturaFAB*) en réalisant le flux suivant :
1. **Entrées :** L'utilisateur importe un fichier CAO 3D (`.step` / `.stp`) et un plan de définition 2D (`.pdf`).
2. **Analyse & Reconnaissance :** Le système extrait la géométrie, les entités d'usinage (AFR), les dimensions brutes, ainsi que les tolérances dimensionnelles/géométriques, états de surface ($R_a$), matière et traitements depuis le PDF.
3. **Génération Automatique de Gamme :** À partir d'une base de données complète du **Parc Machine** et de ses capabilités, le moteur de règles génère automatiquement la gamme opératoire optimale (`OP10`, `OP20`, `OP30`...), sélectionne les machines les plus pertinentes, calcule les temps de réglage ($T_r$) et unitaires ($T_u$), et intègre les opérations de sous-traitance/traitement au bon moment.
4. **Édition & Validation Interactive :** L'utilisateur visualise le modèle 3D, le plan PDF et le graphe de gamme côte à côte, et peut modifier manuellement chaque choix (drag-and-drop, changement de machine, scission/fusion de phases, ajout de contrôles) avec recalcul immédiat des temps et coûts.

---

## 2. STACK TECHNIQUE RECOMMANDÉE
- **Frontend :** React 18+, TypeScript, Vite, Tailwind CSS, Shadcn/UI.
  - Éditeur de gamme node-based : `@xyflow/react` (React Flow) + vue tableau synchronisée (`@tanstack/react-table` + `@dnd-kit/core`).
  - Visualisation 3D CAO : `three`, `@react-three/fiber`, `occt-import-js` (OpenCASCADE WebAssembly pour charger les `.step` et sélectionner des faces/arêtes).
  - Visualisation PDF : `react-pdf` / `pdfjs-dist` avec surlignage des zones extraites.
  - Chronogramme / Charge machine : composant Gantt interactif.
- **Backend :** Python 3.11+ (FastAPI) + Celery/Redis pour les tâches d'analyse géométrique lourdes.
  - Analyse CAO / AFR : `cadquery` ou `pythonocc-core` (OpenCASCADE).
  - Extraction PDF / OCR / Vision : `PyMuPDF` (`fitz`), `PaddleOCR` (pour textes inclinés sur plans), et appel API LLM Vision structuré (JSON Schema strict) pour l'extraction du cartouche et des tolérances GD&T.
- **Base de données :** PostgreSQL + Prisma ou SQLAlchemy.

---

## 3. MODÈLE DE DONNÉES (SCHÉMA MÉTIER)

Implémente les entités suivantes avec un typage strict :

### A. Parc Machine (`Machine` & `WorkCenter`)
Chaque machine enregistrée en base doit contenir :
- `id`, `name`, `code` (ex: `CU-5AX-01`), `sector` (`TURNING`, `MILLING`, `TURN_MILL`, `EDM_WIRE`, `EDM_SINK`, `GRINDING`, `HEAT_TREATMENT`, `SURFACE_TREATMENT`, `METROLOGY`, `SUBCONTRACTING`).
- `kinematics`: `2_AXIS`, `3_AXIS`, `3_PLUS_2_AXIS`, `5_AXIS_SIMULTANEOUS`, `MULTI_SPINDLE_Y_AXIS`.
- `work_envelope`: `max_x_mm`, `max_y_mm`, `max_z_mm`, `max_turning_diameter_mm`, `max_turning_length_mm`, `bar_feeder_capacity_mm`, `max_part_weight_kg`.
- `spindle_specs`: `max_rpm`, `power_kw`, `torque_nm`, `tool_magazine_capacity`.
- `capabilities`:
  - `min_linear_tolerance_mm` (ex: `0.01` pour fraisage standard, `0.002` pour rectification).
  - `min_surface_roughness_ra` (ex: `0.8` en usinage, `0.1` en rectification/rodage).
  - `supported_materials`: liste d'alliages (Acier, Inox, Titane, Aluminium, Inconel, Plastiques techniques) avec facteur d'usinabilité.
- `economics`: `hourly_rate_eur`, `setup_hourly_rate_eur`, `average_setup_time_min`.

### B. Entités Extraites (`PartAnalysis`)
- `bounding_box`: `x`, `y`, `z`, `is_cylindrical_dominant` (booléen + ratio de révolution).
- `volumes`: `raw_stock_volume_cm3`, `finished_part_volume_cm3`, `material_removal_ratio`.
- `features`: liste d'entités reconnues (`HOLE`, `THREADED_HOLE`, `POCKET`, `SLOT`, `PLANAR_FACE`, `UNDERCUT`, `THIN_WALL`, `CHAMFER`, `FILLET`) avec dimensions, profondeur, orientation des normales (pour déterminer le nombre d'axes nécessaires : 3 axes vs 3+2 vs 5 axes).
- `pdf_specs`:
  - `material` (nuance normalisée), `raw_form` (lopin, barre, tôle, fonderie).
  - `heat_treatment` (ex: `Trempe 58 HRC`, `Revenu`, `Cémentation`) et `surface_treatment` (ex: `Anodisation dure`, `Zingage`, `Passivation`).
  - `tight_tolerances`: liste des cotes serrées (ex: `Ø20 H7`, `±0.005 mm`) et tolérances géométriques GD&T (`⊥`, `//`, `◎`, `⌖`).
  - `critical_roughness`: valeurs $R_a \le 0.8\ \mu\text{m}$.

### C. Gamme Opératoire (`ProcessPlan` & `OperationNode`)
- `plan_id`, `part_number`, `revision`, `quantity_batch` (taille de lot).
- `operations`: liste ordonnée/graphe de nœuds (`OP10`, `OP20`, `OP30`...) :
  - `op_number`, `title`, `type` (`MACHINING`, `TREATMENT`, `SUBCONTRACT`, `INSPECTION`, `DEBURRING`).
  - `sector`, `selected_machine_id`, `alternative_machine_ids`.
  - `ai_justification`: explication claire du choix machine/procédé (ex: *"Tour bi-broche axe Y sélectionné : pièce de révolution avec perçages radiaux, évite une reprise sur centre d'usinage"*).
  - `confidence_score` (0 à 100%).
  - `setup_time_min` ($T_r$), `cycle_time_min` ($T_u$), `external_lead_time_days` (pour sous-traitance/traitements).
  - `workholding_suggestion` (ex: *Mors doux*, *Étau 5 axes*, *Mandrin à pinces*), `critical_checkpoints` (points de contrôle associés).

---

## 4. MOTEUR DE DÉCISION CAPP (RÈGLES MÉTIER HYBRIDES)

Implémente un pipeline modulaire dans `backend/app/capp_engine/` :
1. **Calcul du Brut :** Déterminer le brut optimal (barre ronde si pièce de révolution, bloc prismatique avec surépaisseur de +2 à +5 mm par face sinon). Ajouter `OP10 : Débit / Sciage` si nécessaire.
2. **Filtrage Capabilité Machine :** Éliminer toutes les machines du parc dont l'enveloppe (`work_envelope`) est inférieure au brut ou qui ne supportent pas la matière.
3. **Logique d'Enchaînement & Traitement Thermique :**
   - Si `heat_treatment` détecté (ex: dureté > 45 HRC) ET présence de cotes serrées (< $\pm 0.02\text{ mm}$) ou $R_a < 0.8$ :
     - Générer automatiquement : `Usinage d'ébauche/semi-finition (avec surépaisseur de rectification +0.3 mm)` $\rightarrow$ `Traitement thermique (Sous-traitance)` $\rightarrow$ `Rectification ou Usinage dur` $\rightarrow$ `Contrôle final MMT`.
4. **Logique Cinématique (Optimisation des phases) :**
   - Si pièce de révolution + fraisages hors axe $\rightarrow$ Prioriser `TURN_MILL` (Tour-Fraiseur axe Y/B) en 1 ou 2 phases au lieu de séparer Tournage + Fraisage.
   - Analyser les vecteurs normaux des faces/perçages :
     - 1 direction $\rightarrow$ `3_AXIS`
     - $\le 5$ directions orthogonales $\rightarrow$ `3_PLUS_2_AXIS` (ou 3 axes avec montages multiples si lot petit)
     - Surfaces gauches / angles quelconques $\rightarrow$ `5_AXIS_SIMULTANEOUS`.
5. **Traitement de Surface Final :** Insérer l'opération de traitement de surface (anodisation, passivation, etc.) *après* l'usinage de finition (et prévoir un masquage si des tolérances H7/filetages sont critiques).
6. **Contrôle Métrologique :** Ajouter automatiquement une phase `Contrôle MMT / Métrologie` dès que des tolérances GD&T complexes ou IT6/IT7 sont détectées dans le PDF.

---

## 5. EXIGENCES D'INTERFACE UTILISATEUR (UI/UX)

Construis une interface ergonomique en 3 panneaux synchronisés + chronogramme :
1. **Panneau Gauche (Bibliothèque & Parc Machine) :**
   - Briques d'opérations glissables (*Drag-and-Drop*) : Usinage, Traitement thermique, Traitement de surface, Sous-traitance, Contrôle, Assemblage/Reprise.
   - Liste des machines du parc avec statut, disponibilité, taux horaire et capabilités.
   - Formulaire modal complet pour **ajouter/éditer une machine** dans la base de données.
2. **Panneau Central (Éditeur de Gamme Intelligent) :**
   - **Double vue basculable :** Vue Graphe interactif (React Flow avec nœuds colorés par secteur, flèches de dépendance, badge de confiance IA) ET Vue Tableau Méthodes classique (éditable en ligne).
   - **Actions rapides sur chaque bloc :** Changer la machine parmi les alternatives compatibles, modifier $T_r$ / $T_u$, scinder une phase, ajouter une consigne de bridage, lire la justification IA.
3. **Panneau Droit (Inspecteur STEP + PDF & Validation) :**
   - **Onglet 3D (STEP) :** Rendu interactif Three.js/OpenCASCADE avec mise en surbrillance des entités détectées (perçages, poches, faces critiques).
   - **Onglet Plan 2D (PDF) :** Affichage du plan avec liste des cotes critiques, tolérances GD&T et traitements extraits.
   - **Résumé & Chiffrage :** Temps total série, délai global (incluant sous-traitance), coût de revient estimé, et bouton **"Valider et Exporter la Fiche de Gamme (PDF / JSON)"**.
4. **Bandeau Inférieur (Chronogramme / Gantt) :**
   - Visualisation temporelle des phases, temps de réglage vs temps cycle, et délais externes de sous-traitance.