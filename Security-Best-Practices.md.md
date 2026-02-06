# Security Best Practices

Diese Best Practices helfen dir, goGuardian sicher in Produktion zu betreiben. Sie ergänzen die technischen Details in `SECURITY.md` und geben praxisnahe Empfehlungen für Betrieb, Konfiguration und Monitoring.

## Grundprinzipien

- Erzwinge HTTPS für alle externen Endpunkte (JWKS, Introspection).
- Keine Tokens oder Secrets loggen. DevMode niemals in Produktion aktivieren.
- Secrets nur über sichere Konfigurationsquellen bereitstellen (ENV/Secret-Store), niemals im Code oder in Git.
- Fail closed: Bei Fehlern (Key-Download, Introspection, Validierung) standardmäßig Zugriff verweigern.
- Minimalprinzip: Nur benötigte Algorithmen, Claims und Audiences zulassen.

## Konfiguration (empfohlen)

```go
cfg := goguardian.DefaultConfig()

// JWT
cfg.JWT.JWKSURL = "https://idp.example.com/.well-known/jwks.json"
cfg.JWT.Issuer = "https://idp.example.com/"
cfg.JWT.Audiences = []string{"your-api"}
cfg.JWT.AllowedAlgs = []string{"RS256"}           // nur, was euer IdP tatsächlich nutzt
cfg.JWT.RequiredClaims = []string{"sub", "exp"} // kritische Claims erzwingen
// Hinweis: Tokens ohne exp werden per Default abgelehnt (RequireExpiresAt: true)

// Opaque
cfg.Opaque.IntrospectionURL = "https://idp.example.com/oauth/introspect"
cfg.Opaque.AuthMethod = "client_secret_basic" // oder client_secret_post

// Timeouts (DoS-Schutz)
cfg.Timeouts.JWKSFetch = 10 * time.Second
cfg.Timeouts.Introspection = 5 * time.Second

// Cache
cfg.Cache.Enabled = true
cfg.Cache.TTL = 5 * time.Minute
cfg.Cache.MaxSize = 10_000

// Logging
cfg.Logger = log.Noop()   // Produktion: kein DevMode
cfg.DevMode = false
```

```yaml
# config.yml (Auszug)
jwt:
  jwks_url: https://idp.example.com/.well-known/jwks.json
  issuer: https://idp.example.com/
  audiences: ["your-api"]
  allowed_algs: ["RS256"]
  required_claims: ["sub", "exp"]
  refresh_ttl: 15m
  require_expires_at: true   # Sicherheit: exp ist Pflicht

opaque:
  introspection_url: https://idp.example.com/oauth/introspect
  client_id: your-client-id
  client_secret: ${GOGUARDIAN_OPAQUE_CLIENT_SECRET}
  auth_method: client_secret_basic

timeouts:
  jwks_fetch: 10s
  introspection: 5s

cache:
  enabled: true
  ttl: 5m
  max_size: 10000
```

## JWT-Best Practices

- AllowedAlgs gezielt einschränken (z. B. nur `RS256`). Keine ungenutzten Algorithmen erlauben.
- `exp` Pflicht: Tokens ohne Ablaufdatum ablehnen (`RequireExpiresAt: true`).
- `iss` und `aud` strikt prüfen. Werte müssen 1:1 zur Umgebung passen (Staging ≠ Produktion).
- JWKS-Fetch über HTTPS mit Timeouts; große Responses sind bereits limitiert (1MB).
- RSA-Schlüssel < 2048 Bits ablehnen (bereits durchgesetzt). Für EC nur unterstützte Kurven nutzen.
- Key-Rotation: `JWKSRefreshTTL` nicht zu hoch wählen (Standard: 15m). Bei Key-Rollover frühzeitig neue KIDs akzeptieren.
- Clock Skew moderat halten (z. B. 1m) und Server-Zeitsynchronisation sicherstellen (NTP).
- Keine Roh-Tokens loggen. Bei Fehlersuche nur Masken/Previews verwenden (Bibliothek maskiert bereits).

## Opaque-Token-Best Practices

- Immer TLS/HTTPS für Introspection verwenden; Basic- oder POST-Auth nur über sichere Kanäle.
- Introspection-Timeout streng halten (z. B. 5s) und Backoff/Retry auf Infrastrukturebene sicherstellen.
- Introspection-Responses sind auf 64KB limitiert (DoS-Schutz) – nicht erhöhen.
- Ergebnisse cachen, TTL am kürzesten verbleibenden `exp` orientieren (Bibliothek macht das bereits) oder `fallback_ttl` nutzen.
- Client-Credentials sicher verteilen (ENV/Secret-Manager). Rotationen planen und automatisieren.

## Transport & Resilienz

- Globale HTTP-Timeouts setzen und weiterreichen (`context.Context`).
- Retries mit Backoff nur für idempotente/lesende Pfade und begrenzt einsetzen.
- Netzwerkausfälle als 401/403 nicht verschleiern – Monitoring auf technische Fehler aufsetzen.

## Caching & Speicher

- Token nie im Klartext im Cache speichern. goGuardian hasht Cache-Keys mit SHA‑256.
- Cache-Größe und TTL so wählen, dass Speicherverbrauch begrenzt bleibt; regelmäßiges Monitoring der Hit/Miss-Raten.
- Sensible Daten nie in Caches anderer Komponenten persistieren (Reverse-Proxies, CDN), `Authorization` Header nicht cachen.

## Fehlerbehandlung & Antworten

- Einheitliche Fehlercodes: 401 (nicht authentifiziert), 403 (authentifiziert, aber unzureichende Rechte).
- Keine Details zu Validierungsfehlern an den Client leaken (z. B. konkrete Claims). Interne Logs nutzen.
- Rate Limiting/Throttling vorsehen, um Credential-Stuffing und Missbrauch zu begrenzen.

## Observability & Betrieb

- `/metrics` nur intern exponieren (IP-Allowlist, Basic-Auth, Sidecar) und sensible Metadaten prüfen.
- Warnungen aus der Konfigvalidierung ernst nehmen (HTTP-URLs → HTTPS). Build-/Deploy-Pipeline auf Warnungen prüfen.
- Dashboards/Alerts: 
  - Anstieg `auth_fail_total` nach Grund
  - Latenz-Spitzen `auth_validate_latency_seconds`
  - JWKS- und Introspection-Fehlerquoten

## Secure Software Supply Chain

- CI: `go vet`, `gosec`, `staticcheck` ausführen; Abhängigkeiten regelmäßig aktualisieren.
- SBOM/Dependency-Scanning im CI (z. B. Dependabot/Snyk); Releases signieren.
- Keine echten Domains/Secrets in Doku/Beispielen – nur `example.com`/Platzhalter nutzen.

## Team- & Prozess-Empfehlungen

- Secrets-Rotation quartalsweise oder bei Vorfall.
- Zugriff auf CI/CD, Secrets und Produktionsumgebungen mit MFA und Least-Privilege.
- Regelmäßige Penetrationstests, insbesondere auf Auth-Zwischenlagen (API-Gateway, Proxies).

## Produktions-Checkliste

- [ ] Alle externen Endpunkte über HTTPS konfiguriert
- [ ] `iss` und `aud` korrekt gesetzt und geprüft
- [ ] `AllowedAlgs` auf notwendige Algorithmen reduziert
- [ ] `RequireExpiresAt: true` (oder nicht überschrieben)
- [ ] Timeouts gesetzt, DevMode in Produktion deaktiviert
- [ ] Token-Längenlimit aktiv (Standard: 16KB)
- [ ] JWKS/Introspection-Response-Size-Limits aktiv (1MB/64KB)
- [ ] Cache aktiviert, TTL/Größe geprüft, keine Klartext-Tokens
- [ ] `/metrics` geschützt oder intern
- [ ] Secrets aus ENV/Secret-Store, Rotation geplant
- [ ] Alerts für Fehlerquoten/Latenz eingerichtet

---

Weitere Details und Hintergründe findest du in:
- `SECURITY.md` (Sicherheitsfeatures, Disclosure Policy)
- `docs/JWT-Validation.md` und `docs/Opaque-Tokens.md` (technische Umsetzung)
- `docs/Observability.md` (Metriken/Logging)
