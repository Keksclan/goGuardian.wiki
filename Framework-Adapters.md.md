# Framework-Adapter

goGuardian bietet native Unterstützung für die gängigsten Go-Web-Frameworks und gRPC.

## Fiber

Das Fiber-Middleware-Paket ermöglicht eine einfache Integration in Fiber-Anwendungen.

```go
import (
    "github.com/gofiber/fiber/v2"
    "github.com/keksclan/goGuardian"
    fiberadapter "github.com/keksclan/goGuardian/adapters/fiber"
)

app := fiber.New()

// Globale Middleware
app.Use(fiberadapter.Middleware(guardian))

// Route mit spezifischen Scopes
app.Get("/admin", 
    fiberadapter.RequireScopes("admin:write"), 
    func(c *fiber.Ctx) error {
        return c.SendString("Admin Bereich")
    },
)
```

### Optionen für Fiber

- `WithSkipPaths(paths ...string)`: Pfade, die keine Authentifizierung benötigen.
- `WithErrorHandler(handler func(*fiber.Ctx, error) error)`: Eigener Error-Handler.
- `WithSuccessHook(hook func(*fiber.Ctx))`: Callback nach erfolgreicher Auth.

## net/http (Standardbibliothek)

Für Projekte, die keine großen Frameworks nutzen, gibt es den Standard-HTTP-Adapter.

```go
import (
    "github.com/keksclan/goGuardian/adapters/http"
)

mux := http.NewServeMux()
handler := http.HandlerFunc(myHandler)

// Middleware anwenden
mux.Handle("/api", httpadapter.Middleware(guardian)(handler))
```

## gRPC

goGuardian bietet Interceptoren für Unary und Streaming RPCs.

```go
import (
    "google.golang.org/grpc"
    grpcadapter "github.com/keksclan/goGuardian/adapters/grpc"
)

server := grpc.NewServer(
    grpc.UnaryInterceptor(grpcadapter.UnaryServerInterceptor(guardian)),
    grpc.StreamInterceptor(grpcadapter.StreamServerInterceptor(guardian)),
)
```

### gRPC Metadaten

Der gRPC Adapter erwartet den Token im `authorization` Feld der Metadaten mit dem `Bearer ` Präfix.
