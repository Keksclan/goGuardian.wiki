# Willkommen im goGuardian Wiki

goGuardian ist eine schlanke, hochgradig anpassbare Authentifizierungs-Bibliothek für Go. Sie unterstützt sowohl **JWT-Validierung** (basierend auf JWKS) als auch **Opaque-Token-Introspektion** (RFC 7662).

## Inhaltsverzeichnis

- [Erste Schritte](Getting-Started.md)
- [Konfiguration](Configuration.md)
- [JWT-Validierung](JWT-Validation.md)
- [Opaque Tokens & Introspektion](Opaque-Tokens.md)
- [Framework-Adapter (Fiber, http, gRPC)](Framework-Adapters.md)
- [Claims Management System](Claims-Management.md)
- [Observability (Metriken & Logging)](Observability.md)
- [Security Best Practices](Security-Best-Practices.md)

## Warum goGuardian?

- **Flexibilität**: Unterstützt JWT, Opaque Tokens oder beides gleichzeitig mit automatischer Erkennung.
- **Performance**: Integriertes Caching (LRU), Connection-Pooling und minimaler Overhead.
- **Sicherheit**: Entwickelt mit "Security First" Prinzipien (keine Tokens in Logs, SHA-256 Hashing für Cache-Keys, DoS-Schutz).
- **Einfachheit**: Klare API und fertige Adapter für die gängigsten Frameworks.

## Repo-Beschreibung (für GitHub)

> 🛡️ Minimal, ultra-fine-grained authentication library for Go. Supports JWT (JWKS), Opaque Tokens (RFC 7662), and features built-in adapters for Fiber, net/http, and gRPC. Optimized for performance and security.

