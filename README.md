# plateforme-livraison
Plateforme d'intermédiation pour la livraison de repas — code source privé.
# Plateforme d'intermédiation — livraison de repas

> Projet full-stack : applications mobiles, back-office, paiements et moteur de dispatch.
> **Code source privé** — démonstration possible en entretien.

## Le projet

Plateforme d'intermédiation qui met en relation restaurants, clients et coursiers :
commande, paiement, préparation, livraison et suivi en temps réel.
Conçue et développée de bout en bout, de la base de données à l'interface.

## Fonctionnalités

- **Client** : recherche de restaurants, menus, panier, paiement, suivi de livraison en temps réel.
- **Restaurant** : réception des commandes, gestion des menus, tickets de préparation.
- **Coursier** : courses proposées, itinéraire, statuts de livraison, revenus.
- **Back-office** : supervision des commandes, restaurants, coursiers, finance et conformité.
- **Paiements** : encaissement, commission, remboursements, virements aux partenaires.
- **Dispatch** : affectation des courses par optimisation (solveur) avec repli automatique.
- **International** : interface en 5 langues.

## Architecture

```mermaid
flowchart LR
  M[Applications mobiles<br/>client · restaurant · coursier] --> A[API REST<br/>+ temps réel]
  W[Back-office web] --> A
  A --> DB[(PostgreSQL)]
  A --> P[Paiements]
  A --> D[Moteur de dispatch]
  A --> N[Notifications]
