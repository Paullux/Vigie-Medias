# Vigie Médias

Outil open source pour documenter des extraits audiovisuels et préparer un dossier de relecture avant signalement.

**Statut : cadrage initial, aucun diagnostic juridique automatisé.** Projet indépendant, sans affiliation à l'Arcom.

## Objectif

Aider une personne à documenter une séquence audiovisuelle : URL source, transcription horodatée, vérification de l'extrait et de son contexte, identification de règles potentiellement pertinentes, puis génération d'un dossier factuel relu par un humain.

## Parcours envisagé

1. Importer une URL YouTube ou une vidéo locale, dans le respect des droits et conditions applicables.
2. Récupérer une transcription disponible ou proposer une transcription locale facultative.
3. Conserver les horodatages et distinguer **temps dans la vidéo**, **heure affichée à l'antenne** et **date de diffusion vérifiée**.
4. Repérer des extraits à examiner avec une IA optionnelle. Ne jamais qualifier automatiquement un propos d'infraction.
5. Vérifier les citations sur la vidéo et documenter le contexte, y compris les éléments contradictoires.
6. Préparer une fiche exportable en PDF, avec liens et références juridiques vérifiables.
7. Laisser l'utilisateur décider de toute démarche auprès de l'autorité compétente.

## Principes

- Aucun signalement automatique ni campagne de signalements.
- Ne pas présenter une classification IA comme une conclusion juridique.
- Ne jamais inventer une source, une date de diffusion ou une règle de délai.
- Minimiser les données personnelles, privilégier le traitement local.
- L'application doit être utilisable pour tous les médias, sans ciblage prédéfini.
- Vérifier les conditions d'utilisation des plateformes et les droits relatifs aux extraits.

Voir [le cahier des charges](docs/CAHIER_DES_CHARGES.md) et [les tâches Codex](docs/CODEX_TASKS.md).
