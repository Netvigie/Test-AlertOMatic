## 🎯 Objectif

Évaluer la capacité du candidat à :

- Concevoir une architecture propre et maintenable autour d'un flux **event-driven**
- Implémenter une logique métier de regroupement d'erreurs → alertes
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
2. Le système regroupe ces erreurs sous une **Alerte** (par type + contexte).
3. Si une alerte n'existe pas encore → elle est créée.
4. Une alerte n'est ouverte que si elle **contient au moins 2 erreurs** (seuil de déclenchement).
5. Lorsqu'une alerte est créée, un **message est publié** dans une queue `AlertCreatedMessage` dans RabbitMQ.
6. Une **API REST** doit exposer :
    - `GET /alerts/active` → toutes les alertes actives (avec erreurs)
    - `PATCH /alerts/{id}/close` → clôturer une alerte (passage en `closed`)

## ⭐ Bonus

- **HttpClient** : enrichir une `Error` avec des données depuis un service externe (Wiremock)
- Gestion robuste des erreurs réseau / timeout

## ✅ Livrables attendus

- **Modèle Doctrine** (entités + relations + migrations)
- **Consumer RabbitMQ** pour traiter `NewErrorMessage`
- **Logique métier** : regroupement erreurs → alertes
- **Publication RabbitMQ** d'un `AlertCreatedMessage` quand une alerte est créée
- **API REST** :
    - `GET /alerts/active`
    - `PATCH /alerts/{id}/close`

## 💡 Mappings Erreurs → Alertes

| Type d'erreur | Type d'alerte |
| --- | --- |
| MISSING_TAG_CONTEXT, MISSING_TAG_PARAMETER | TAGS.CONTEXT |
| COOKIE_WITHOUT_CONSENT, COOKIE_WITHOUT_COMPLIANT | COOKIES.CONSENT |
| COOKIE_WITH_EXTENDED_TTL | COOKIES.EXPIRATION |
| SCENARIO_TIMEOUT | SCENARIO |
| SCENARIO_STEP_NOT_FOUND | SCENARIO |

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

### Message d'alerte sortant (`AlertCreatedMessage`)

```json
 {
    "id": <uuid>,
    "status": <string>,
    "type": <string>,
    "context": <string>,
    "errors": [
      {"id": <uuid>, "message": <string>}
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
    "type": <string>,
    "context": <string>,
    "errors": [
      {"id": <uuid>, "message": <string>}
    ]
  }
]
```

### `PATCH /alerts/{id}/close`

**Retour** HTTP **204**

## 🛠️ Aides fournies

- **docker-compose** prêt (Symfony, Postgres, RabbitMQ)
