# Changelog

## [v17] – 2026-12-30
- Questions incertaines retirées (réponse non confirmée ou sources contradictoires), 14 au total :
  - Fichier CIS-DF : 95, 110, 148, 214, 230, 233, 405.
  - Annales de la vidéo : 34, 38, 50, 77, 92, 191, 199.
- Total : 5 thèmes, 45 notions, 478 questions (fichier CIS-DF : 247 ; annales vidéo : 96).
- CACHE_VERSION → 17.

## [v16] – 2026-12-30
- Fichier CIS-DF : les bonnes réponses suivent les choix surlignés du PDF (questions 1 à 200), pas le champ « Answer ». 4 changements : 55 (Discovery + Service Mapping), 101 (Home → Important actions), 144 (data_manager_admin / data_manager_user), 186 (CMDB Workspace). Exception signalée : 95 (Stale + Duplicate retenus).
- Questions 201 à 416 : pas de surlignage dans le PDF, réponses vérifiées une à une (le champ « Answer » n'est qu'une indication).
- CACHE_VERSION → 16.

## [v15] – 2026-12-30
- Fichier d'annales CIS-DF (ExamHeist, 416 questions) intégré : 254 questions uniques (ids q-cis-N), en anglais reformulé, explication en français. Non repris : 17 questions glisser-déposer ou zone à cliquer sans texte exploitable, et ~145 doublons (le fichier répète ses questions à partir de la n° 251, souvent avec une réponse tronquée).
- Réponses du fichier corrigées et signalées : 1, 56, 79, 88, 94, 95, 97, 197, 201, 210, 370, 375, 416 ; à confirmer : 110, 148, 214, 230, 233, 405.
- Quiz : choix « Fichier CIS-DF, 416 questions sans doublons » ; l'ancien choix devient « Annales CIS-DF de la vidéo ».
- Total : 5 thèmes, 45 notions, 492 questions.
- CACHE_VERSION → 15.

## [v14] – 2026-12-30
- Correctif : les données (questions, fiches) sont revalidées à chaque ouverture (fetch « no-cache »), pour ne plus afficher d'anciennes questions en français restées dans le cache du navigateur.
- Quiz : nouveau choix « Annales CIS-DF, toutes les questions d'examen (103) », qui regroupe toutes les questions d'annales, quel que soit leur thème.
- CACHE_VERSION → 14.

## [v13] – 2026-12-30
- Les 135 questions d'origine passent aussi en anglais (énoncé et choix, format examen : « Choose two/three… » quand plusieurs réponses). Ordre des réponses inchangé. Explications, fiches et interface restent en français.
- Les 238 questions du quiz sont désormais en anglais.
- CACHE_VERSION → 13.

## [v12] – 2026-12-28
- Questions d'annales (q-exam-*, 103) en anglais comme à l'examen : énoncés et choix reformulés en anglais, ordre des réponses inchangé. Explications, fiches et interface restent en français.
- CACHE_VERSION → 12.

## [v11] – 2026-12-28
- 30 questions d'annales de plus (Q1 à Q39) : Data Foundations, life_cycle_stage_status, règle Apache avec Version, IH-ETL, Compliance, Runs on::Runs, rôles, Principal Classes, onglet Added, synchronisation actif/CI, skipped change SGC, règles dynamiques (8192), Health Inclusion Rules, Attestation vs Certification, cardinalités, réconciliation sans CMDB 360.
- Signalés : Q2 (surlignage contradictoire, retenu « un à plusieurs »), Q6 et Q34 à confirmer. Doublons non repris (Q7, Q24, Q28, Q30). Infographies vidéo non reprises comme source (« staleness 30 jours » non vérifié).
- Total : 5 thèmes, 45 notions, 238 questions.
- CACHE_VERSION → 11.

## [v10] – 2026-12-28
- 16 questions d'annales de plus (Unified Map, archive, CI Class Models, onBefore, Asset-CI Field Mapping, priorités de réconciliation, Attestation, identification, CMDB 360, Information Objects, ACC, Correctness…).
- Signalés : réponse Q50 non visible (déduite de la règle) ; Q45 (domaine CSDM pour l'industrie) non reprise, énoncé trop vague.
- Total : 5 thèmes, 45 notions, 208 questions.
- CACHE_VERSION → 10.

## [v9] – 2026-12-28
- Version examen : analogies retirées de l'affichage (fiches, flashcards, quiz) ; la validation ne les exige plus. Les pièges d'examen s'affichent aussi au dos des flashcards.
- 57 questions d'annales CIS-DF (captures de la vidéo ServiceNow-xFactor), reformulées en français et rattachées aux notions existantes.
- 2 nouvelles notions (thème « Gouverner et exploiter ») : CMDB/CSDM Data Foundations Dashboards, CMDB Workspace.
- Réponses d'annales corrigées : Health Inclusion Rules (périmètre de CMDB Health, pas de l'identification) ; champs recommandés = Completeness (pas Correctness) ; option « CI orphelins » retirée (explication contradictoire). Énoncé partiel (règles dynamiques / CMDB 360) et réponse déduite (Most Reported → 75) signalés.
- Total : 5 thèmes, 45 notions, 192 questions.
- CACHE_VERSION → 9.

## [v8] – 2026-12-28
- Nouveau thème « Gouverner et exploiter au quotidien (fiche CIS-DF) », analogie : le restaurant ouvert qui tourne tous les jours.
- 9 notions, 26 questions : CMDB Health (complétude, exactitude, conformité), étapes Crawl / Walk / Run / Fly du CSDM, Business Service vs Technology Management Service, quatre méthodes pour remplir un Application Service, synchronisation des groupes des Dynamic CI Groups (Managed by, Support, Change), politiques du CMDB Data Manager, cycle de vie normalisé (life_cycle_stage / status), rôles CMDB, relations cmdb_rel_ci.
- Source : Fiche de révision CIS-DF (28/12/2026), rédigée d'après la documentation ServiceNow, et non des captures de cours : chaque notion porte la mention « à vérifier ». Les questions sont originales ; aucune question du fichier d'annales n'est reprise.
- Total : 5 thèmes, 43 notions, 135 questions.
- CACHE_VERSION → 8.

## [v7] – 2026-11-20
- Thème « Configurer la CMDB » (leçon 4/8) : processus et règles de réconciliation. 1 notion, 4 questions.
- Total : 4 thèmes, 34 notions, 109 questions.
- CACHE_VERSION → 7.

## [v6] – 2026-11-20
- Thème « Configurer la CMDB » (leçons 2 et 3/8) : APIs et flux d'intégration de l'IRE, processus et règles d'identification, bénéfices des règles d'identification, règles Hardware (indépendante) et Application (dépendante). 4 notions, 15 questions.
- Total : 4 thèmes, 33 notions, 105 questions.
- CACHE_VERSION → 6.

## [v5] – 2026-11-20
- Thème « Configurer la CMDB » (leçon 2/8) : IRE (rôle et 3 cas d'usage) et alimentation de la CMDB via l'IRE (quelle source pour quels CI). 2 notions, 7 questions.
- Total : 4 thèmes, 29 notions, 90 questions.
- CACHE_VERSION → 5.

## [v4] – 2026-11-20
- Nouveau thème « Configurer la CMDB » (module Configure the CMDB, leçon 1/8) : CI Class Manager et création / extension de classes. 2 notions, 8 questions.
- Notion « Classes et hiérarchie » complétée : l'application qui ajoute des classes est CMDB CI Class Models.
- Total : 4 thèmes, 27 notions, 83 questions.
- CACHE_VERSION → 4.

## [v3] – 2026-11-20
- Nouveau thème « Construire et exploiter la CMDB » (leçons 5 à 7), analogie : le restaurant qu'on ouvre puis qu'on fait tourner.
- 14 notions, 41 questions : cas d'usage hors IT, 4 étapes vers une CMDB fiable, fixer la direction, CCB et rôles, conception du modèle de données, trois piliers Ingest / Govern / Insight, Service Graph Connectors, IntegrationHub ETL, Import Sets / Transform Maps, CMDB Health Dashboard, CMDB Data Manager, dédoublonnage, outils Insight, licences et accès.
- Total : 3 thèmes, 25 notions, 75 questions.
- CACHE_VERSION → 3.

## [v2] – 2026-11-20
- Nouveaux thèmes : « Plateforme ServiceNow » (analogie : la maison) et « Introduction à la CMDB et au CSDM » (analogie : le restaurant).
- 11 notions, 34 questions, tirées des photos de cours du 20/11 :
  - Welcome to ServiceNow : interface configurable / schéma de données flexible (partiel).
  - Leçon 2/9 : CSDM (Foundation vs Infrastructure Data, references vs relationships), domaines du CSDM 5.
  - Leçon 3/9 : Business Application vs Application Service vs Application, hiérarchie de classes, références de cmdb_ci, relations des Foundation Data, attributs critiques.
  - Leçon 4/9 : Asset vs CI, Asset vs Configuration Management, cycle de vie Asset/CI.
- Infos manquantes signalées dans les sources : cartes de la plateforme, glossaire de la leçon 3 (tuiles non retournées), 5 onglets de « Differentiating applications », tuiles de cas d'usage de la leçon 5.
- CACHE_VERSION → 2.

## [v1] – 2026-11-19
- Initialisation du projet : structure PWA (accueil, Fiches, Quiz, Flashcards, Progression).
- Fichiers de données vides : `themes.json`, `notions.json`, `questions.json`.
- Contenu : 0 notion, 0 question.
