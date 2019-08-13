## Installer Lighthouse CLI

```
npm install -g lighthouse
```

## Créer un budget

Créer un fichier `json`.

```json
[
  {
    "resourceCounts": [
      {"resourceType": "third-party","budget": 10}
    ],
    "resourceSizes": [
      {"resourceType":"document","budget":20},
      {"resourceType":"stylesheet","budget":50},
      {"resourceType":"font","budget":50},
      {"resourceType":"image","budget":300},
      {"resourceType":"script","budget":100}
    ]
  }
]
```

## Lancer un audit

Un fichier HTML de synthèse est généré.

```
lighthouse https://www.babilou.fr/ --budget-path=budget.json
```