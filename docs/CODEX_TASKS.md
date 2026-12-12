# Plan de développement pour Codex

## Lot 1 - MVP local sans IA

- Créer une application Python avec `src/`, `tests/`, `pyproject.toml`.
- Implémenter l'import d'une transcription horodatée (formats texte et SRT).
- Définir des modèles typés pour source, segment, extrait, date/heure antenne et validation.
- Ajouter une interface locale permettant de sélectionner un passage et compléter la fiche.
- Exporter en JSON et PDF, avec attribution et avertissement sur les vérifications.
- Ajouter tests unitaires, lint et README d'installation.

## Lot 2 - Acquisition vidéo et transcription

- Étudier les moyens conformes de récupérer des sous-titres YouTube.
- Prévoir l'import manuel comme solution de repli.
- Ajouter transcription locale optionnelle (Whisper ou compatible) sans obligation de compte cloud.
- Préserver les horodatages ; indiquer l'origine et la qualité estimée de la transcription.

## Lot 3 - Assistance IA

- Interface de fournisseur d'API configurable, clés uniquement en variables d'environnement.
- Analyse structurée avec extrait, contexte avant/après, hypothèses et arguments contraires.
- Références à des sources officielles consultables, sans hallucination de textes.
- Interdire toute conclusion juridique définitive et toute soumission automatique.
- Tests avec transcriptions fictives, y compris faux positifs et citations tronquées.

## Consignes

Ne pas coder une fenêtre de signalement de 20 jours sans vérification juridique. Aucune fonctionnalité de dépôt automatique. Prioriser l'accessibilité, la transparence et le traitement local.
