# 04 — Orchestration d'appels d'urgence (fiche d'architecture)

| | |
|---|---|
| **Prototype d'origine** | Agent téléphonique de mise en relation d'urgence clients ↔ artisans (serrurerie, plomberie, électricité) — start-up de services artisanaux en Corse |
| **Secteur** | Services à domicile d'urgence |
| **Prestataire** | PRAGMA SAS (YourCall) |
| **Période** | Mars – avril 2026 |
| **Forme** | Fiche d'architecture, sans code : les composants développés restent la propriété du prestataire |
| **Licence** | [EUPL-1.2](LICENSE) |

Cette fiche fait partie du [canon de code public de l'EDIH Corsica.ai](https://github.com/EDIHCorsica-ai/canon) (livrable D3.5). Elle décrit l'architecture d'un prototype réalisé dans le cadre du service « Test before invest » (WP3), pour que d'autres organisations puissent reproduire l'approche avec leurs propres composants.

## Problème

Face à une urgence domestique, un client appelle des artisans un par un : les appels sont manuels, séquentiels, souvent sans réponse, et l'information transmise est incomplète. Question posée : peut-on comprendre une demande orale exprimée sous stress, puis orchestrer en temps réel plusieurs appels sortants pour trouver le premier artisan disponible et compétent, avec une qualité, une latence et un coût compatibles avec une industrialisation ?

## Chaîne de traitement

```mermaid
flowchart LR
    A[Voix du client] --> B[ASR<br/>transcription]
    B --> C[NLU<br/>intention + entités]
    C --> D[Qualification<br/>brief normalisé]
    D --> E[Matching<br/>classement des artisans]
    E --> F[Orchestration<br/>appels parallèles / cascade]
    F --> G[Bridge<br/>mise en relation]
    B & C & D & E & F & G --> H[(Journaux<br/>et métriques)]
```

Chaque module produit un **contrat de sortie JSON versionné** et peut être remplacé sans impact sur les autres.

## Modules et interfaces

| Module | Entrée | Sortie | Repli en cas d'échec |
|---|---|---|---|
| **ASR** (reconnaissance vocale) | Audio du client | Transcription horodatée, confiance par segment | Demande de reformulation, bascule en mode texte |
| **NLU** (compréhension) | Transcription | Intention + entités : type d'urgence, localisation, gravité, contexte ; confiance par entité | Question de clarification courte (2 à 3 au maximum) |
| **Qualification** | Résultat NLU | Brief normalisé anti-ambiguïté ; entités sous le seuil → confirmation par le client | Confirmation explicite |
| **Matching** | Brief + annuaire d'artisans | Score de pertinence par artisan (compétence, proximité, disponibilité, historique de réponse) ; sélection des N premiers | Élargissement de la zone ou du métier |
| **Orchestration** | Liste classée | Mode parallèle contrôlé (X appels simultanés, arrêt à la première confirmation) ou cascade (délai configurable) ; respect des horaires et statuts | Nouvelle vague, alternatives, message d'échec |
| **Bridge** | Artisan confirmé | Mise en relation téléphonique immédiate ; notification des artisans non retenus | — |

## Contrat de sortie (par épisode)

Un épisode = une demande de bout en bout. Structure indicative :

```json
{
  "contract_version": "1.0",
  "episode_id": "pseudonymised-id",
  "request": {"urgency_type": "plumbing", "location": "commune", "severity": "high",
              "context": "…", "slot_confidence": {"urgency_type": 0.94, "location": 0.81}},
  "brief": "texte normalisé transmis à l'artisan",
  "matching": [{"artisan_id": "pseudonymised", "score": 0.87, "rank": 1}],
  "orchestration": {"mode": "parallel", "calls": [{"artisan_id": "…", "outcome": "confirmed", "duration_s": 34}]},
  "result": {"status": "connected", "time_to_confirmation_s": 118},
  "versions": {"asr": "…", "nlu": "…", "matching": "…"}
}
```

## Indicateurs suivis

| Indicateur | Cible du prototype | Résultat mesuré sur scénarios contrôlés |
|---|---|---|
| Temps médian demande → artisan confirmé | ≤ 10 min | ≈ 2 min |
| Taux de mise en relation réussie | ≥ 80 % | > 80 % |
| F1 de la NLU (intention + entités) | ≥ 0,85 | > 0,85 |
| Latence ASR | < 2 s | < 2 s |
| Complétude du contrat de sortie | ≥ 95 % | ≥ 95 % |

Références de comparaison : appels manuels (≈ 15 à 20 min, 60 à 70 % de réussite) et heuristiques par mots-clés (≈ 8 à 10 min, 65 à 75 %).

## Protection des données

Hachage des numéros de téléphone, suppression des noms et e-mails, localisation agrégée à la commune, masquage automatique des entités identifiantes dans les transcriptions, pseudonymisation des identifiants techniques, séparation des secrets.

## Ce que ce dépôt ne contient pas

- Aucun code : modules ASR, NLU, matching, orchestration et bridge du prestataire.
- Aucune donnée du bénéficiaire : enregistrements, transcriptions, annuaire d'artisans, journaux d'appels.
- Aucun prompt, seuil, pondération ni règle métier propre au bénéficiaire.
- Aucun identifiant ni configuration d'infrastructure téléphonique.

## Pour reproduire l'approche

Le [dépôt 03](https://github.com/EDIHCorsica-ai/2026-analyse-appels-commerciaux), du même prestataire, publie un code exécutable pour les briques communes : interfaces d'étapes, masquage des données personnelles, contrat de sortie JSON, garde-fous et méthode d'évaluation face à des références.

## Financement

This project has received funding from the European Union's Digital Europe Programme under grant agreement No. 101083367. It is also co-financed by the European Union through the European Regional Development Fund (ERDF) and the Collectivité de Corse.

*Funded by the European Union. Views and opinions expressed are however those of the author(s) only and do not necessarily reflect those of the European Union. Neither the European Union nor the granting authority can be held responsible for them.*

---

## English summary

Architecture sheet of an AI phone agent that qualifies spoken emergency requests (locksmith, plumbing, electrical) and orchestrates parallel or cascading outbound calls to find the first available tradesperson, then bridges the call. Pipeline: ASR → NLU → qualification → matching → call orchestration → bridge, each module emitting a versioned JSON contract. Measured on controlled scenarios: median time to confirmed tradesperson ≈ 2 min (vs 15–20 min manually), connection rate > 80 %, NLU F1 > 0.85. No code or beneficiary data is published: the components remain the property of the provider, PRAGMA SAS (YourCall).
