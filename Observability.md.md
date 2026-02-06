# Observability

goGuardian legt großen Wert darauf, dass du jederzeit siehst, was in deiner Authentifizierungs-Schicht passiert.

## Metriken (Prometheus)

Die Bibliothek verfügt über integrierte Prometheus-Metriken.

```go
import (
    "github.com/keksclan/goGuardian/pkg/metrics"
    "github.com/prometheus/client_golang/prometheus/promhttp"
)

// Metriken initialisieren und registrieren
m := metrics.New(metrics.DefaultConfig())
m.MustRegister()

// Endpunkt in HTTP Server einbinden
http.Handle("/metrics", promhttp.Handler())
```

### Verfügbare Metriken

- `goguardian_auth_requests_total`: Gesamtzahl der Auth-Anfragen.
- `goguardian_auth_success_total`: Erfolgreiche Authentifizierungen.
- `goguardian_auth_fail_total`: Fehlgeschlagene Authentifizierungen (gelabelt nach Grund).
- `goguardian_auth_validate_latency_seconds`: Latenz der Validierung.
- `goguardian_auth_cache_hits_total`: Cache-Treffer.

## Logging

goGuardian nutzt strukturiertes Logging. Standardmäßig ist ein `Noop`-Logger aktiv (keine Ausgabe).

### Slog-Adapter

Du kannst den Go 1.21 `slog` Logger einfach einbinden:

```go
import (
    "log/slog"
    "github.com/keksclan/goGuardian/pkg/log"
)

cfg := goguardian.DefaultConfig()
cfg.Logger = log.NewSlog(slog.Default())
```

## DevMode (Detail-Analyse)

Der `DevMode` ist eines der mächtigsten Features von goGuardian für Entwickler. Wenn er aktiviert ist, loggt goGuardian jeden einzelnen Schritt der Validierung auf `DEBUG` Level.

```go
cfg.DevMode = true
```

### Was wird im DevMode geloggt?

- Extrahierter Token (maskiert)
- Decodierter Payload (vor der Validierung)
- Ergebnis des Algorithmus-Checks
- Status der Signatur-Prüfung
- Vergleich von Issuer und Audience
- Exakte Zeitstempel bei Ablauf-Fehlern

**Wichtig**: Nutze den `DevMode` niemals in der Produktion, da er sehr gesprächig ist und Performance kosten kann.
