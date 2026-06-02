## Diseño - jose-decryptor

- Entrada: POST con JSON { "jwe": "..." }
- Flujo:
  1. Validar que `jwe` tenga 5 partes separadas por '.'
  2. Desencriptar JWE con clave privada (RSA-OAEP-256)
  3. Verificar JWT (RS256) con clave pública
  4. Devolver { "jwt": "..", "claims": {...} }
