# Spécification fonctionnelle – Application d'envoi de colis

## Contexte et objectifs
Cette application web permet à un client d'enregistrer un colis, de payer l'expédition et de programmer un ramassage. Elle fournit aussi le suivi en temps réel jusqu'à la réception. Les rôles principaux sont :

- **Expéditeur (client)** : crée un compte, enregistre le colis, planifie et paie l'expédition.
- **Destinataire** : consulte l'état du colis et confirme la réception.
- **Acteurs logistiques** : assurent le transport et la remise, avec des interfaces de déclaration d'étapes.
- **Administrateur** : pilote l'activité, configure les options et supervise les incidents.

L'application est construite avec Symfony, Twig, HTMX, jQuery et MariaDB.

## Parcours expéditeur
1. **Création ou connexion au compte** (email + mot de passe, double confirmation du mot de passe à la création). Réinitialisation de mot de passe par email.
2. **Saisie du destinataire** :
   - Nom et prénom
   - Adresse (numéro et nom de rue), ville, pays
   - Téléphone (format international) et email
3. **Saisie du colis** :
   - Poids (kg) et dimensions (L × l × h en cm)
   - Mode d'expédition (standard, express, option verte…)
   - Options d'envoi (assurance, signature, livraison samedi, remise en point relais…)
4. **Planification du ramassage** :
   - Sélection dans un calendrier de la date/heure de ramassage
   - Adresse de ramassage (par défaut l'adresse de l'expéditeur, modifiable)
5. **Paiement** :
   - Calcul dynamique du tarif selon poids, dimensions, mode et options
   - Paiement sécurisé (ex. Stripe) avec facture PDF
6. **Confirmation** : récapitulatif envoyé par email avec étiquette/QR pour le ramassage.

## Suivi et notifications
- Génération d'un numéro de suivi unique par colis.
- Ligne de vie du colis (horodatée) : créé, payé, ramassé, en transit, en cours de livraison, livré, incident.
- Notifications email/SMS pour l'expéditeur et le destinataire aux étapes clés.
- Page publique de suivi (sans connexion) avec statut et carte (si tracking GPS disponible).

## Interfaces par rôle
- **Expéditeur** : tableau de bord des colis, filtres par statut, duplicata d'envoi, factures.
- **Destinataire** : page de suivi, possibilité de programmer une nouvelle livraison en cas d'absence, confirmation de réception/signature.
- **Logistique** : back-office pour enregistrer les scans/étapes, importer des scans en lot, gérer les tournées de ramassage/livraison.
- **Administrateur** : paramétrage des grilles tarifaires, modes d'expédition et options; visualisation des KPI (volumes, retards, incidents); gestion des droits utilisateurs.

## Modèle de données principal (MariaDB)
- `users` (expéditeurs, destinataires, administrateurs) : rôle, identité, coordonnées, hachage de mot de passe, préférences de notification.
- `shipments` : expéditeur_id, destinataire_id, poids, dimensions, mode, options sélectionnées, prix, statut, date/heure de ramassage, adresse de ramassage, numéro de suivi.
- `shipment_events` : shipment_id, type d'événement, horodatage, acteur, commentaire.
- `payments` : shipment_id, montant, devise, statut, moyen de paiement, reçu.
- `addresses` : liaison normalisée pour expéditeur/destinataire/ramassage si nécessaire.
- `delivery_attempts` : tentative, motif d'échec, reprogrammation.

## Exigences non fonctionnelles
- **Sécurité** : RGPD (consentement, suppression de compte), validation serveur des entrées, prévention CSRF/XSS, rate limiting sur authentification.
- **Performance** : réponse < 500 ms pour les interactions principales, pagination/filtrage côté serveur, cache des tarifs.
- **Disponibilité** : tolérance aux erreurs via journalisation structurée et alerting; sauvegardes planifiées de la base.
- **Accessibilité** : conformité WCAG AA, formulaires accessibles, feedbacks d'erreur clairs.

## API internes/externes
- API interne REST/JSON pour les frontends HTMX/jQuery (création de colis, calcul tarif, suivi).
- Webhooks sortants pour notifier un TMS ou partenaire transport.
- Webhooks entrants depuis les partenaires pour mettre à jour les événements de suivi.

## Évolutivité et roadmap
- Ajouter un module de devis multi-colis.
- Intégration de points relais et lockers.
- Support de scans mobiles via PWA.
- Facturation mensuelle pour clients professionnels.

## Critères d'acceptation clés
- Un expéditeur peut créer un compte, enregistrer un colis complet, choisir une date de ramassage, payer et obtenir un numéro de suivi unique.
- Le destinataire peut suivre le colis sans compte et reçoit des notifications d'étapes majeures.
- Les acteurs logistiques peuvent enregistrer chaque étape du colis et ces événements sont visibles dans la timeline de suivi.
- L'administrateur peut configurer les modes d'expédition et visualiser des métriques de volume et d'incidents.
