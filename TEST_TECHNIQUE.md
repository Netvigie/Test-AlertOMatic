## 🎯 Objectif

Évaluer la capacité du candidat à :

- Concevoir une architecture propre et maintenable autour d’un flux **event-driven**
- Implémenter une logique métier de regroupement d’erreurs → anomalies → alertes
- Gérer la **persistance** avec PostgreSQL (Doctrine + migrations)
- Consommer et publier des événements RabbitMQ (Messenger)
- Exposer une **API REST** pour récupérer et clôturer des alertes
- Respecter les bonnes pratiques Symfony (structuration, services, clean code)

## ⏱️ Durée

1h30 maximum.

👉 Le test comprend un **noyau obligatoire** et un **bonus**.

## 📘 Énoncé

Implémenter un micro-service Symfony qui traite les erreurs de monitoring web en temps réel pour générer des alertes intelligentes selon la logique métier fournie.

**Architecture** : `RabbitMQ → Consumer → PostgreSQL → API REST`

### Flux attendu

1. Une **Erreur** brute arrive via RabbitMQ dans une queue `NewErrorMessage`.
2. Le système regroupe ces erreurs sous une **Anomalie** (par type + contexte).
3. Si une anomalie n’existe pas encore → elle est créée.
4. Les anomalies sont regroupées dans une **Alerte**.
    - Si une alerte ouverte correspondante existe déjà → l’anomalie est rattachée.
    - Une alerte n’est ouverte que si **l’anomalie contient au moins 2 erreurs** (seuil de déclenchement).
5. Lorsqu’une alerte est créée, un **message est publié** dans une queue `AlertCreatedMessage` dans RabbitMQ.
6. Une **API REST** doit exposer :
    - `GET /alerts/active` → toutes les alertes actives (avec anomalies et erreurs)
    - `PATCH /alerts/{id}/close` → clôturer une alerte (passage en `closed`)

## ⭐ Bonus

- **HttpClient** : enrichir une `Error` avec des données depuis un service externe (Wiremock)
- Gestion robuste des erreurs réseau / timeout

## ✅ Livrables attendus

- **Modèle Doctrine** (entités + relations + migrations)
- **Consumer RabbitMQ** pour traiter `NewErrorMessage`
- **Logique métier** : regroupement erreurs → anomalies → alertes
- **Publication RabbitMQ** d’un `AlertCreatedMessage` quand une alerte est créée
- **API REST** :
    - `GET /alerts/active`
    - `PATCH /alerts/{id}/close`

## 💡 Mappings Erreurs → Anomalies → Alertes

| Erreur | Anomalie | Alerte |
| --- | --- | --- |
| MISSING_TAG_CONTEXT, <br/>MISSING_TAG_PARAMETER | TAG.CONTEXT | TAGS.CONTEXT |
| COOKIE_WITHOUT_CONSENT, <br/>COOKIE_WITHOUT_COMPLIANT | COOKIES.CONSENT | COOKIES.CONSENT |
| COOKIE_WITH_EXTENDED_TTL | EXTENDED_COOKIE | COOKIES.EXPIRATION |
| SCENARIO_TIMEOUT | SCENARIO_PERF | SCENARIO |
| SCENARIO_STEP_NOT_FOUND | SCENARIO_EXECUTION | SCENARIO |

**Statuts possibles des alertes** : `active`, `partially_resolved`, `closed`

## 📨 Exemples JSON

### Message d’erreur entrant (`NewErrorMessage`)

```json
{
  "type": <string>,
  "message": <string>,
  "context": <string>,
  "occurred_at": <datetime>
}
```

### Message d’alerte sortant (`AlertCreatedMessage`)

```json
 {
    "id": <uuid>,
    "status": <string>,
    "anomalies": [
      {
        "id": <uuid>,
		"type": <string>,
		"context": <string>,
		"errors": [
		  {"id": <uuid>, "message": <string>}
		]
      }
    ]
 }
```

## API REST

### `GET /alerts/active`

**Retour** HTTP **200**

```json
[
  {
    "id": <uuid>,
    "status": <string>,
    "anomalies": [
      {
        "id": <uuid>,
        "type": <string>,
        "context": <string>,
        "errors": [
          {"id": <uuid>, "message": <string>}
        ]
      }
    ]
  }
]
```

### `PATCH /alerts/{id}/close`

**Retour** HTTP **204**

## 🛠️ Aides fournies

- **docker-compose** prêt (Symfony, Postgres, RabbitMQ)
