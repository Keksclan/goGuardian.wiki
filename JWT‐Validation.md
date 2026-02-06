# JWT-Validierung

goGuardian implementiert eine robuste JWT-Validierung basierend auf dem JSON Web Key Set (JWKS) Standard.

## Funktionsweise

1. **JWKS Fetch**: Beim Start oder beim ersten Request lädt goGuardian die öffentlichen Schlüssel deines IDPs von der konfigurierten `JWKSURL`.
2. **Caching**: Die Schlüssel werden im Speicher zwischengespeichert. goGuardian unterstützt Key-Rotation automatisch durch regelmäßiges Aktualisieren des JWKS (einstellbar über `JWKSRefreshTTL`).
3. **Validierungsschritte**:
    - Signaturprüfung gegen den passenden Schlüssel aus dem JWKS (identifiziert via `kid`).
    - Prüfung der erlaubten Algorithmen (`AllowedAlgs`).
    - Prüfung des Issuers (`iss`).
    - Prüfung der Audiences (`aud`).
    - Prüfung der zeitlichen Gültigkeit (`exp`, `nbf`, `iat`) unter Berücksichtigung von `ClockSkew`.
    - Prüfung auf Vorhandensein erforderlicher Claims (`RequiredClaims`).

## Beispiel Konfiguration

```go
cfg.JWT = goguardian.JWTConfig{
    JWKSURL:     "https://idp.example.com/.well-known/jwks.json",
    Issuer:      "https://idp.example.com/",
    Audiences:   []string{"my-api-audience"},
    AllowedAlgs: []string{"RS256", "ES256"}, // Sicherheit: Nur starke Algs erlauben
}
```

## Sicherheitseinstellungen

- **Minimum RSA Key Size**: goGuardian lehnt RSA-Schlüssel ab, die kleiner als 2048 Bit sind.
- **RequireExpiresAt**: Standardmäßig werden Tokens ohne `exp` Claim abgelehnt. Dies kann deaktiviert werden, wird aber aus Sicherheitsgründen nicht empfohlen.
- **HTTPS Pflicht**: goGuardian gibt eine Warnung aus, wenn die `JWKSURL` nicht über HTTPS erreichbar ist.

## Key Rotation

goGuardian verwaltet die Schlüssel-Rotation vollautomatisch. Wenn ein Token eine `kid` (Key ID) enthält, die noch nicht im Cache ist, wird ein sofortiger Refresh des JWKS ausgelöst, um den neuen Schlüssel zu finden.
