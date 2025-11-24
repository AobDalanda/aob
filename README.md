# Application d'envoi de colis

Ce dépôt décrit une application web (Symfony, Twig, HTMX, jQuery, MariaDB) permettant aux clients d'enregistrer un colis, de payer l'expédition, de planifier un ramassage et de suivre la livraison.

- Parcours expéditeur : création/connexion, saisie destinataire, saisie colis, choix du mode d'expédition et des options, planification du ramassage, paiement sécurisé, confirmation avec numéro de suivi.
- Suivi : timeline horodatée, notifications email/SMS, page publique de suivi pour le destinataire.
- Interfaces dédiées : expéditeur (tableau de bord), destinataire (suivi et reprogrammation), logistique (saisie des étapes), administrateur (paramétrage et KPI).

Consultez la [spécification fonctionnelle](docs/functional-spec.md) pour le détail des exigences, du modèle de données et des critères d'acceptation.
