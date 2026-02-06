# Konfiguration

goGuardian bietet drei Wege zur Konfiguration: Programmatisch über Go-Structs, über eine YAML-Datei oder mittels Umgebungsvariablen.

## Priorität der Konfiguration

1. Umgebungsvariablen (höchste Priorität)
2. YAML-Konfigurationsdatei
3. Standardwerte (Defaults)

## Konfigurations-Struktur

Die Hauptkonfiguration `goguardian.Config` besteht aus mehreren Unterbereichen:

### Globale Optionen

| Feld | Typ | Beschreibung | Standard |
|------|------|-------------|----------|
| `Mode` | `TokenMode` | `jwt_only`, `opaque_only` oder `jwt_or_opaque` | `jwt_only` |
| `Kind` | `TokenKind` | `user_token`, `client_token` oder `user_or_client` | `user_or_client` |
| `DevMode` | `bool` | Aktiviert detailliertes Debug-Logging für jeden Validierungsschritt | `false` |

### JWT Optionen (`cfg.JWT`)

| Feld | Typ | Beschreibung | Standard |
|------|------|-------------|----------|
| `JWKSURL` | `string` | URL zum JWKS Endpunkt deines IDP | - |
| `Issuer` | `string` | Erwarteter Issuer (`iss` claim) | - |
| `Audiences` | `[]string` | Liste der erlaubten Audiences (`aud` claim) | - |
| `AllowedAlgs` | `[]string` | Liste der erlaubten Signatur-Algorithmen | `RS256`, `ES256`, etc. |
| `ClockSkew` | `Duration` | Erlaubte Zeitabweichung für `exp` und `nbf` | `1m` |
| `RequiredClaims` | `[]string` | Liste von Claims, die im Token vorhanden sein müssen | - |
| `RequireExpiresAt`| `bool` | Lehnt Tokens ohne `exp` Claim ab (Security) | `true` |

### Opaque Token Optionen (`cfg.Opaque`)

| Feld | Typ | Beschreibung | Standard |
|------|------|-------------|----------|
| `IntrospectionURL`| `string` | RFC 7662 Introspektions-Endpunkt | - |
| `ClientID` | `string` | Client ID für die Authentifizierung am IDP | - |
| `ClientSecret` | `string` | Client Secret für die Authentifizierung | - |
| `AuthMethod` | `string` | `client_secret_basic` oder `client_secret_post` | `client_secret_basic` |
| `FallbackTTL` | `Duration` | TTL für den Cache, falls der IDP kein `exp` liefert | `5m` |

## YAML Konfiguration

Du kannst goGuardian einfach über eine YAML-Datei konfigurieren. Siehe `config.yml.example` im Root-Verzeichnis.

```yaml
mode: jwt_or_opaque
jwt:
  jwks_url: https://idp.example.com/.well-known/jwks.json
  issuer: https://idp.example.com/
  audiences: ["mein-service"]
cache:
  enabled: true
  ttl: 10m
```

Laden der Konfiguration:

```go
import "github.com/keksclan/goGuardian/pkg/config"

// Lädt von config.yml und überschreibt mit ENV vars
schema, err := config.Load("config.yml")
```

## Umgebungsvariablen

Alle Felder können über ENV Variablen gesteuert werden (Präfix `GOGUARDIAN_`).

Beispiele:
- `GOGUARDIAN_MODE=jwt_only`
- `GOGUARDIAN_JWT_JWKS_URL=https://...`
- `GOGUARDIAN_OPAQUE_CLIENT_SECRET=geheim`
