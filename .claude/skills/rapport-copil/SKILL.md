---
name: rapport-copil
description: Rédige un rapport de COPIL (comité de pilotage) projet au format standard - météo RAG, faits marquants, jalons, budget, risques, décisions attendues. À utiliser quand l'utilisateur demande de préparer un COPIL, un comité de pilotage, un steering committee, un rapport d'avancement projet, un reporting hebdo/mensuel ou une synthèse pour la direction, à partir de comptes rendus, RAID log, planning, exports SR/Jira ou notes. Also triggers on English requests such as "steering committee report", "SteerCo deck" or "project status report".
---

# Rapport COPIL

Produire un rapport de comité de pilotage clair, factuel et orienté décision, au format défini dans [template.md](template.md).

## 1. Collecter les sources
Rechercher et lire les éléments fournis (fichiers du dossier connecté, pièces jointes, texte collé) :
- comptes rendus de réunions et COPIL précédent
- RAID log (Risques, Actions, Issues, Décisions)
- planning / jalons
- suivi budgétaire (budget, consommé, reste à faire)
- indicateurs de run (exports SR, Jira : volumes, backlog, SLA)

Si une source essentielle manque (planning ou RAID), le signaler en tête de rapport plutôt que d'inventer. Ne jamais fabriquer de chiffres : toute valeur absente s'écrit `À compléter`.

## 2. Analyser
- **Météo** par axe (Global, Planning, Budget, Périmètre, Ressources, Qualité) :
  - 🟢 Vert : conforme au plan
  - 🟠 Orange : écart maîtrisé, plan d'action en cours
  - 🔴 Rouge : écart critique, arbitrage nécessaire
- Justifier chaque Orange/Rouge en une phrase.
- Comparer au COPIL précédent si disponible (tendance ↗ → ↘).
- Ne retenir que les 3 à 5 risques/issues les plus critiques (criticité = probabilité × impact).
- Identifier explicitement les **décisions attendues du COPIL** : c'est la section la plus importante.

## 3. Rédiger
- Suivre la structure de [template.md](template.md), dans l'ordre.
- Langue : français par défaut ; anglais si les sources ou le demandeur sont en anglais.
- Style : phrases courtes, factuelles, orientées solution. Pas de jargon inutile.
- Synthèse exécutive lisible en 30 secondes (5 lignes max).
- Format de sortie : Markdown par défaut ; .docx ou .pptx si l'utilisateur le demande (utiliser alors le skill de format correspondant).

## 4. Contrôler avant de livrer
- [ ] Chaque Orange/Rouge a une justification et une action
- [ ] Chaque action a un porteur et une échéance
- [ ] Les décisions attendues sont formulées comme des questions fermées (Go/No-Go, option A/B)
- [ ] Aucun chiffre inventé ; les manques sont marqués `À compléter`
- [ ] Aucune donnée confidentielle hors du périmètre demandé
