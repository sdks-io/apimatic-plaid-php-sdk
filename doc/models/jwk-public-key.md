
# Jwk Public Key

A JSON Web Key (JWK) that can be used in conjunction with [JWT libraries](https://jwt.io/#libraries-io) to verify Plaid webhooks

*This model accepts additional fields of type array.*

## Structure

`JwkPublicKey`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `alg` | `string` | Required | The alg member identifies the cryptographic algorithm family used with the key. | getAlg(): string | setAlg(string alg): void |
| `crv` | `string` | Required | The crv member identifies the cryptographic curve used with the key. | getCrv(): string | setCrv(string crv): void |
| `kid` | `string` | Required | The kid (Key ID) member can be used to match a specific key. This can be used, for instance, to choose among a set of keys within the JWK during key rollover. | getKid(): string | setKid(string kid): void |
| `kty` | `string` | Required | The kty (key type) parameter identifies the cryptographic algorithm family used with the key, such as RSA or EC. | getKty(): string | setKty(string kty): void |
| `use` | `string` | Required | The use (public key use) parameter identifies the intended use of the public key. | getUse(): string | setUse(string use): void |
| `x` | `string` | Required | The x member contains the x coordinate for the elliptic curve point. | getX(): string | setX(string x): void |
| `y` | `string` | Required | The y member contains the y coordinate for the elliptic curve point. | getY(): string | setY(string y): void |
| `createdAt` | `int` | Required | The timestamp when the key was created, in Unix time. | getCreatedAt(): int | setCreatedAt(int createdAt): void |
| `expiredAt` | `?int` | Required | The timestamp when the key expired, in Unix time. | getExpiredAt(): ?int | setExpiredAt(?int expiredAt): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "alg": "alg8",
  "crv": "crv0",
  "kid": "kid8",
  "kty": "kty0",
  "use": "use2",
  "x": "x8",
  "y": "y6",
  "created_at": 188,
  "expired_at": 142,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

