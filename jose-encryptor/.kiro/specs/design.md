## Diseño - jose-encryptor

- Entrada: POST con JSON { "payload": {...} }
- Flujo:
  1. Validar input
  2. Firmar payload como JWT usando clave privada PKCS8 (RS256)
  3. Encriptar JWT con clave pública (RSA-OAEP-256 / A256GCM)
  4. Devolver { "jwe": "<token>" }
