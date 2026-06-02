# jose-decryptor - Requerimientos

- Recibir un `jwe` en formato compacto vía POST y devolver el `payload` desencriptado.
- Validar formato del JWE.
- Desencriptar con clave privada PKCS8 y verificar firma JWT con clave pública SPKI.
- Manejar errores de token inválido, llave incorrecta y expiración.
