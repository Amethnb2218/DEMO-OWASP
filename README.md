# DEMO OWASP ZAP - Audit de Securite FlashRV

## Presentation

Demonstration complete d'un audit de securite web avec OWASP ZAP sur l'application FlashRV (React/Vite).

## Outils utilises

- **OWASP ZAP 2.17.0** - Scanner de vulnerabilites web
- **Firefox** - Navigateur configure en proxy
- **FFmpeg** - Enregistrement d'ecran
- **Java 17** - Runtime pour ZAP

## Resultats du scan

| Severite | Vulnerabilites trouvees |
|----------|------------------------|
| Moyen | Content Security Policy (CSP) Header Not Set |
| Moyen | Missing Anti-clickjacking Header |
| Moyen | Sub Resource Integrity Attribute Missing |
| Faible | X-Content-Type-Options Header Missing |
| Info | Modern Web Application |

## Contenu du repository

```
DEMO-OWASP/
├── README.md                  # Ce fichier
├── demo-owasp-zap.mp4        # Video de la demo (enregistrement d'ecran)
└── report/
    └── zap-report.html       # Rapport complet ZAP
```

## Comment reproduire

1. Lancer l'application cible : `npm run dev` (port 3000)
2. Lancer ZAP en mode commande :
   ```bash
   java -jar zap-2.17.0.jar -cmd -quickurl http://localhost:3000 -quickout report.html -quickprogress
   ```
3. Analyser le rapport genere

## Recommandations de securite

1. **Ajouter les headers CSP** - Configurer Content-Security-Policy
2. **Anti-clickjacking** - Ajouter X-Frame-Options: DENY
3. **SRI** - Ajouter integrity attributes aux ressources externes
4. **X-Content-Type-Options** - Ajouter nosniff header

## Date de l'audit

11 mai 2026

## Auteur

Mouhamed Sall / Khadjia
