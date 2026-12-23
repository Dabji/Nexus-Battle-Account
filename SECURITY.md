# 🔒 Política de seguridad / Security Policy

---

# 🇪🇸 Español

## Versiones

| Versión              | Estado                                    |
| -------------------- | ----------------------------------------- |
| `main`               | Recibe correcciones, según disponibilidad |
| Versiones anteriores | Sin soporte                               |

**Account** es parte de un proyecto académico terminado. No hay un tiempo de respuesta garantizado.

## Reportar una vulnerabilidad

**No abras un issue público.** Usa el [reporte privado de GitHub](https://github.com/Dabji/Nexus-Battle-Account/security/advisories/new) e incluye:

- Qué parte está afectada y en qué commit.
- Los pasos para reproducirlo.
- El impacto que tendría.

No adjuntes contraseñas, tokens ni datos de otras personas.

## Particularidades de este repositorio

- **Este servicio no almacena contraseñas ni secretos de autenticación.** El registro y la verificación de credenciales pertenecen al proveedor de identidad externo, detrás de `AuthenticationProviderPort` (verificación de contraseña y segundo factor, HU-02). **El alta tampoco es de este servicio**: ocurre en la pantalla del proveedor, y `POST /api/accounts` exige un sujeto ya verificado. Esa separación es deliberada y no debe romperse añadiendo un campo de contraseña al agregado.
- **El cambio de contraseña (HU-05) se delega en el proveedor.** `POST /api/accounts/me/password` actúa sobre el testimonio de acceso de quien llama a través de `PasswordChangePort` (`ChangePassword` de Cognito), sin credenciales de AWS ni permiso IAM. La contraseña no se persiste, no se registra en la observabilidad y no aparece en ninguna respuesta; la política de complejidad la aplica el proveedor. `Account` y PostgreSQL siguen sin columnas, hashes ni campos de contraseña.
- **El login (HU-02) no distingue "correo inexistente" de "contraseña incorrecta" en su respuesta.** Ambos casos, y una cuenta pendiente de verificación o suspendida, producen exactamente el mismo resultado (`invalidCredentials`, HTTP 401 con el mismo mensaje), para no permitir enumerar cuentas por su existencia o su estado.
- **El rol nunca se acepta desde la petición de login.** El contrato HTTP no declara un campo `role`; el `ValidationPipe` global lo rechaza con 400 si llega. El rol se lee siempre de la cuenta ya persistida.
- **Una cuenta `ADMINISTRATOR` o `SUPER_ADMINISTRATOR` no obtiene sesión solo con la contraseña.** El caso de uso exige completar un segundo factor y falla cerrado (no concede la sesión) si el proveedor no emite un reto para una cuenta de ese nivel, en lugar de asumir que la ausencia de reto significa que no hace falta.
- El servicio trata correos electrónicos, nombres visibles y el país opcional declarado (`countryCode`), que son datos personales. La observabilidad registra el dominio del correo, nunca la dirección completa ni el país. El país se incluye en la proyección/exportación administrativa con sus controles de acceso existentes; se puede borrar con `PATCH /api/accounts/me` y `countryCode: null`. Ver [contrato del perfil](docs/profile-country.md).
- La validación de entrada descarta propiedades no declaradas y rechaza la petición si llegan campos desconocidos, de modo que un cliente no puede inyectar atributos que el contrato no contempla.
- Los roles no se aceptan desde la petición de registro: toda cuenta nace con el rol base y solo un administrador puede elevarla.
- La documentación interactiva OpenAPI permanece deshabilitada en producción salvo decisión explícita.

## Identidad y secretos

- En desarrollo el servicio puede arrancar sin autenticación (`AUTH_MODE=disabled`) para que sea fácil probarlo. **En producción se niega a arrancar así**: exige verificar cada token contra Amazon Cognito.
- La configuración sensible llega por variables de entorno. `.env` está ignorado por Git y los archivos de ejemplo no contienen valores reales.
- Ninguna evidencia, registro o captura debe incluir contraseñas ni tokens.

---

---

# 🇺🇸 English

Only `main` receives fixes, on a best-effort basis: this is a finished academic project.

**Please do not open a public issue for a vulnerability.** Use GitHub's [private report](https://github.com/Dabji/Nexus-Battle-Account/security/advisories/new) with the affected component and commit, the steps to reproduce it and its impact. Do not attach passwords, tokens or other people's data.
