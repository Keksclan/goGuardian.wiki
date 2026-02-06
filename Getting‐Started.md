# Erste Schritte

Diese Seite hilft dir bei der schnellen Installation und Integration von goGuardian in dein Projekt.

## Installation

Verwende `go get` um die Bibliothek zu deiner Modul-Datei hinzuzufügen:

```bash
go get github.com/keksclan/goGuardian
```

## Voraussetzungen

- Go 1.21 oder höher
- Ein Identity Provider (IDP) der JWKS oder RFC 7662 Introspektion unterstützt (z.B. Keycloak, Auth0, Azure AD, Ory)

## Minimales Beispiel (JWT)

Hier ist ein einfaches Beispiel, wie du goGuardian mit JWT-Validierung initialisierst:

```go
package main

import (
    "github.com/keksclan/goGuardian"
)

func main() {
    // Standard-Konfiguration laden
    cfg := goguardian.DefaultConfig()
    
    // JWT-spezifische Einstellungen
    cfg.Mode = goguardian.ModeJWTOnly
    cfg.JWT.JWKSURL = "https://idp.example.com/.well-known/jwks.json"
    cfg.JWT.Issuer = "https://idp.example.com/"
    cfg.JWT.Audiences = []string{"meine-api"}

    // Guardian Instanz erstellen
    guardian, err := goguardian.New(cfg)
    if err != nil {
        panic(err)
    }

    // Jetzt kannst du den 'guardian' in deiner Middleware verwenden
    _ = guardian
}
```

## Was kommt als nächstes?

- Schau dir die [Konfigurations-Optionen](Configuration.md) an.
- Integriere goGuardian in dein Framework: [Framework-Adapter](Framework-Adapters.md).
- Lerne mehr über das [Claims Management](Claims-Management.md) für feingranulare Berechtigungen.
