# Opaque Tokens & Introspektion

Für Szenarien, in denen keine JWTs verwendet werden sollen oder können, unterstützt goGuardian Opaque-Tokens mittels RFC 7662 (Token Introspection).

## Funktionsweise

Im Gegensatz zu JWTs, die lokal validiert werden können, muss bei Opaque-Tokens der IDP gefragt werden, ob ein Token noch gültig ist.

1. **Request**: goGuardian sendet einen POST-Request an die `IntrospectionURL`.
2. **Authentifizierung**: Der Request wird mittels `ClientID` und `ClientSecret` authentifiziert (Standard: `client_secret_basic`).
3. **Response**: Der IDP antwortet mit einem JSON-Dokument, das den Status (`active: true/false`) und weitere Claims enthält.

## Performance & Caching

Da jeder Token-Check einen Netzwerk-Request zum IDP bedeuten würde, verfügt goGuardian über einen hochperformanten LRU-Cache.

- **Sicherheit**: Die Tokens werden **niemals** im Klartext im Cache gespeichert. Stattdessen wird ein SHA-256 Hash des Tokens als Schlüssel verwendet.
- **TTL**: Die Gültigkeitsdauer im Cache richtet sich nach dem `exp` Claim aus der Introspektions-Antwort. Falls dieser fehlt, wird die `FallbackTTL` verwendet.

## Konfiguration

```go
cfg.Opaque = goguardian.OpaqueConfig{
    IntrospectionURL: "https://idp.example.com/oauth/introspect",
    ClientID:         "mein-service-id",
    ClientSecret:     "mein-geheimnis",
    AuthMethod:       "client_secret_basic",
    FallbackTTL:      10 * time.Minute,
}

cfg.Cache = goguardian.CacheConfig{
    Enabled: true,
    MaxSize: 5000, // Anzahl der Tokens im Cache
    TTL:     15 * time.Minute, // Maximale TTL
}
```

## Hybrid-Modus (`jwt_or_opaque`)

In diesem Modus versucht goGuardian automatisch zu erkennen, ob es sich um ein JWT oder einen Opaque-Token handelt. JWTs werden lokal validiert, Opaque-Tokens über Introspektion. Dies ist ideal für Migrationsphasen oder APIs, die verschiedene Clients unterstützen.
