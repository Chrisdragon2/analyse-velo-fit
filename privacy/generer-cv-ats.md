# Politique de confidentialité — Générer CV ATS

**Dernière mise à jour : 25 décembre 2026 · Version 4.1.1**

## Finalité de l’extension

L’extension aide l’utilisateur à préparer ses CV à partir d’une offre d’emploi sélectionnée dans Chrome, à archiver ses candidatures et à suivre les réponses reçues. Les données sont utilisées uniquement pour ces fonctions. L’éditeur n’exploite aucun serveur qui reçoit les CV, les offres, les mails ou le suivi.

## Données traitées

- **Offres :** texte sélectionné, adresse et titre de la page, ainsi que le contexte utile pour proposer l’entreprise et le poste.
- **Compte Google :** adresse e-mail, affichée dans l’extension, et identifiant technique du compte.
- **Authentification :** jetons d’accès Google, gérés par Chrome. L’extension ne voit jamais le mot de passe.
- **Documents :** CV choisis par l’utilisateur, PDF générés et fiches de poste.
- **Suivi :** entreprises, postes, dates, statuts, notes, entretiens et relances.
- **Messages Gmail, facultatif :** messages liés aux candidatures, seulement si l’utilisateur l’autorise.

## Lecture des pages

L’extension lit une page uniquement après une action de l’utilisateur. Elle ne collecte pas les pages en arrière-plan. La détection de l’entreprise et du poste se fait dans Chrome. Le modèle d’IA intégré à Chrome peut aider à repérer les mots-clés de l’offre s’il est déjà installé. Il fonctionne sur l’ordinateur de l’utilisateur.

## Contenu des PDF générés

Le PDF généré contient l’intitulé du poste et des mots-clés de l’offre en texte invisible, lisible par des logiciels et par toute personne qui extrait le texte. Certains termes peuvent être absents du CV d’origine. Le CV d’origine n’est pas modifié.

## Google Drive et Docs

L’extension utilise l’accès `drive.file` : elle voit seulement les fichiers qu’elle a créés ou que l’utilisateur lui a autorisés. Elle y enregistre les candidatures, le suivi (`Suivi ATS.json`) et la mémoire des réponses écartées (`Refus ecartes.json`), qui contient seulement des empreintes techniques. Google Docs sert à créer la fiche de poste.

L’utilisateur peut choisir un dossier de son ordinateur à la place de Drive.

Le sélecteur de fichiers Google est une page hébergée sur Firebase Hosting, un service de Google. Comme tout hébergeur, Google peut y enregistrer des données techniques de connexion, telles que l’adresse IP.

## Gmail, facultatif

La détection des refus demande une autorisation séparée, en lecture seule (`gmail.readonly`). L’extension recherche les messages liés aux candidatures et lit leur contenu dans Chrome pour reconnaître les réponses. Elle peut alors mettre à jour le statut d’une candidature. L’utilisateur peut corriger ce statut.

L’extension conserve dans Chrome les identifiants techniques des réponses et des candidatures associées, les dates, le résultat du rapprochement et un repère de synchronisation. Elle ne conserve pas le texte, l’objet ni l’expéditeur des messages. Elle n’envoie, ne modifie et ne supprime aucun mail.

## Module Windows, facultatif

Un module installé séparément permet de lire le dossier de candidatures présent sur l’ordinateur, d’afficher ses documents et de l’ouvrir dans l’Explorateur Windows. Il est utilisé seulement après l’accord de l’utilisateur.

## Partage et vente de données

Les données ne sont ni vendues, ni utilisées pour la publicité, ni partagées avec des courtiers en données. Elles sont transmises uniquement aux services Google nécessaires aux fonctions choisies par l’utilisateur. Les échanges avec ces services utilisent HTTPS.

L’extension n’exécute aucun code distant et n’intègre aucun outil publicitaire ou analytique tiers.

## Conservation et suppression

- Les choix, les identifiants techniques et une copie du suivi sont conservés dans le profil Chrome. Désinstaller l’extension les supprime.
- Les fichiers enregistrés dans Google Drive ou sur l’ordinateur restent en place après la désinstallation. L’utilisateur peut les supprimer lui-même.
- L’accès au compte peut être retiré à tout moment depuis les [connexions du compte Google](https://myaccount.google.com/connections).

## Utilisation limitée des données Google

L’utilisation des informations reçues des API Google respecte la [politique relative aux données utilisateur des services d’API Google](https://developers.google.com/terms/api-services-user-data-policy), y compris les exigences d’utilisation limitée.

The use of information received from Google APIs will adhere to the Chrome Web Store User Data Policy and the Google API Services User Data Policy, including the Limited Use requirements.

## Version 1.0.0

Les utilisateurs de l’ancienne version 1.0.0 envoient, lorsqu’ils cliquent sur « Générer et archiver », le texte de l’offre, l’adresse et le titre de la page, l’entreprise, le poste, la langue, la date, l’identifiant de demande et un jeton au service Google Apps Script qu’ils ont eux-mêmes configuré. L’adresse du service et le jeton sont conservés dans Chrome. La version 4.1.1 n’utilise plus ce service et efface cette configuration.

## Contact

Le contact développeur indiqué sur la fiche Chrome Web Store peut être utilisé pour toute question relative à cette politique.
