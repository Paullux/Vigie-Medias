# Cahier des charges initial

## Origine

Projet inspiré d'un tutoriel TikTok décrit par l'utilisateur : transcription YouTube horodatée, repérage de passages, retour à la vidéo, relevé de l'heure à l'antenne, puis préparation d'un signalement factuel. Cette méthode est un **point de départ à vérifier**, pas une référence réglementaire.

## MVP

- Interface locale simple (Python, interface web à choisir).
- Import manuel d'une transcription texte horodatée ; URL YouTube facultative au départ.
- Segments de transcription structurés : début, fin, texte, source.
- Fiche d'extrait : citation, timecode vidéo, URL, capture éventuelle, heure antenne (si vérifiée), date de diffusion (si vérifiée), contexte, observations.
- Analyse IA facultative par API, avec indication claire de l'incertitude et recherche de contre-éléments.
- Sources juridiques officielles vérifiables et références explicites ; absence de référence = « à vérifier ».
- Export PDF et JSON pour archivage local.
- Validation humaine explicite avant export final.

## Points à vérifier

- Le tutoriel mentionne un délai de 20 jours : **ne pas le coder comme une règle** sans source officielle confirmée.
- L'heure incrustée à l'écran ne suffit pas à établir la date de diffusion.
- Les sous-titres automatiques peuvent déformer les propos ; imposer une vérification de la vidéo.
- Les catégories et libellés du formulaire Arcom peuvent évoluer.
- Distinguer obligations audiovisuelles, droit pénal et propos licites.

## Hors périmètre initial

- Dépôt automatique d'alertes auprès de l'Arcom.
- Surveillance massive de chaînes ou personnes.
- Accusations automatisées, scores de culpabilité ou publication automatique.
- Contournement des restrictions de YouTube/TikTok.

## Critères d'acceptation

- Un utilisateur peut créer une fiche à partir d'une transcription fournie manuellement.
- Les trois types d'horodatage/date restent distincts et optionnels.
- Chaque citation est liée à sa source et signalée comme non vérifiée jusqu'à validation.
- Le PDF indique clairement « dossier préparatoire, vérification humaine requise ».
- Les tests couvrent parsing, sérialisation et champs obligatoires.
