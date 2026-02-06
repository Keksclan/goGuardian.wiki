# Claims Management System

Das Paket `pkg/claims` bietet ein flexibles System zum Laden und Verwalten von JWT-Claims. Es ermöglicht die automatische Erkennung von Token-Typen (User vs. Client) und das Mapping auf eigene Go-Structs.

## Warum ein Claims-System?

In modernen Microservice-Architekturen gibt es oft verschiedene Arten von Tokens:
- **User Tokens**: Enthalten Informationen über eine Person (Name, Email, Rollen).
- **Client Tokens**: Werden für Service-to-Service Kommunikation genutzt.

Das `pkg/claims` System hilft dabei, diese sauber zu unterscheiden.

## Verwendung der Registry

Die `Registry` ist der zentrale Punkt für die automatische Typ-Erkennung.

```go
import "github.com/keksclan/goGuardian/pkg/claims"

// Standard-Registry nutzen
registry := claims.DefaultRegistry()

// Claims laden
result, err := registry.Load(rawClaims)
if err != nil {
    log.Fatal(err)
}

// Typ-Prüfung
switch c := result.Claims.(type) {
case *claims.UserClaims:
    fmt.Println("User Name:", c.GetDisplayName())
case *claims.ClientClaims:
    fmt.Println("Client ID:", c.GetClientID())
}
```

## Eigene Claims-Structs

Du kannst eigene Structs erstellen, indem du `BaseClaims` einbettest:

```go
type MyCustomClaims struct {
    claims.BaseClaims
    Department string `json:"department"`
    VIP        bool   `json:"is_vip"`
}
```

## Discriminators

Ein Discriminator ist eine Funktion, die entscheidet, ob ein Token zu einem bestimmten Typ gehört.

Beispiele für vordefinierte Discriminators:
- `claims.HasClaim("email")`
- `claims.HasClaimValue("token_type", "access")`
- `claims.IsUserToken()`

## Integration in goGuardian

Wenn du goGuardian nutzt, erhältst du nach der Validierung ein `Identity` Objekt. Du kannst die `Claims` (Map) daraus nehmen und in das Claims-System füttern.

```go
identity, _ := goguardian.FromContext(ctx)
result, _ := registry.Load(identity.Claims)
```
