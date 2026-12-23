<div align="center">

<img src="docs/media/logo.webp" alt="The Nexus Battles VI" width="420" />

# 🔐 Nexus Battles VI — Account

**La puerta de entrada: registro, sesión, segundo factor, roles, sanciones y privacidad.**

<img src="https://img.shields.io/badge/NestJS-11-E0234E?style=for-the-badge&logo=nestjs&logoColor=white" alt="NestJS 11" />
<img src="https://img.shields.io/badge/TypeScript-5.9-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript 5.9" />
<img src="https://img.shields.io/badge/PostgreSQL-datos-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL datos" />
<img src="https://img.shields.io/badge/Pruebas-80%20archivos-C21325?style=for-the-badge&logo=jest&logoColor=white" alt="Pruebas 80 archivos" />
<img src="https://img.shields.io/badge/Licencia-MIT-F2C14E?style=for-the-badge" alt="Licencia MIT" />

<img src="docs/media/demo.gif" alt="Ana Rivera inicia sesión, crea su cuenta y revisa su perfil, estadísticas y logros" width="800" />

[🎯 Qué hace](#-qué-hace) · [🧱 Arquitectura](#-arquitectura) · [🔑 Sesión](#-el-inicio-de-sesión) · [🔧 Cómo se hizo](#-cómo-se-hizo) · [🚀 Pruébalo](#-pruébalo-en-tu-equipo) · [🇺🇸 English](#-english)

</div>

---

## 🎯 Qué hace

Account sabe **quién es cada jugador y qué puede hacer**. No guarda contraseñas: de eso se encarga Amazon Cognito. Aquí viven el perfil, los roles y las reglas que un proveedor de identidad no conoce.

|                       |                                                                                                                                 |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| 📝 **Registro**       | Apodo de 3 a 32 caracteres con lista de palabras vetadas, avatar, país opcional e idioma (español, inglés, francés o portugués) |
| 🔑 **Sesión**         | Con correo o apodo, renovación automática y cierre que revoca el acceso                                                         |
| 📱 **Segundo factor** | Aplicación de autenticación. Es la única opción válida para quien administra                                                    |
| 👑 **Roles**          | Jugador, Moderador, Administrador y Súper administrador; solo este último los cambia                                            |
| 🚫 **Sanciones**      | Advertencia, suspensión temporal o expulsión, con apelación durante 30 días y respuesta en 15 días hábiles                      |
| 🔒 **Privacidad**     | Exportar los datos propios y pedir el borrado de la cuenta                                                                      |

<table>
<tr>
<td align="center" width="50%"><img src="docs/media/inicio-sesion.webp" alt="Pantalla de inicio de sesión" /><br /><sub>Inicio de sesión</sub></td>
<td align="center" width="50%"><img src="docs/media/perfil.webp" alt="Perfil del jugador con apodo y país" /><br /><sub>Perfil</sub></td>
</tr>
</table>

<sub>Las pantallas son de [Nexus-Battle-Web](https://github.com/Dabji/Nexus-Battle-Web), grabadas con datos de prueba.</sub>

## 🧱 Arquitectura

Clean + Hexagonal: el dominio no conoce NestJS ni la base de datos, y ESLint lo comprueba en cada PR.

```mermaid
flowchart LR
  web["🎮 Web"] -->|"HTTP + token"| entrada
  otros["⚔️ Combat · 🏆 Tournament<br/>📚 Catalog"] -->|"HTTP firmado (HMAC)"| entrada
  subgraph srv["🔐 Account"]
    direction LR
    entrada["Adaptadores<br/>de entrada"] --> casos["Casos de uso"] --> dominio["Dominio<br/>cuenta, roles, sanciones"]
    casos --> salida["Adaptadores<br/>de salida"]
  end
  salida --> base[("PostgreSQL")]
  salida -->|"identidad y grupos"| cognito["🔑 Amazon Cognito"]
  salida -->|"correos"| notif["🔔 Notifications"]
```

- **La identidad existe antes que la cuenta.** El usuario se toma del token verificado, nunca de lo que diga el cuerpo de la petición.
- **Account decide el rol y Cognito lo refleja.** Los demás servicios leen el rol en el token firmado, sin preguntar.
- Si el reflejo en Cognito falla, el cambio **no se guarda**: es preferible un error a dos versiones de la verdad.
- Correo inexistente y contraseña incorrecta dan **la misma respuesta**, para que nadie averigüe qué cuentas existen.

## 🔑 El inicio de sesión

```mermaid
sequenceDiagram
  actor J as Jugador
  participant A as Account
  participant C as Cognito
  J->>A: correo o apodo + contraseña
  A->>C: comprueba las credenciales
  C-->>A: pide el segundo factor
  A-->>J: «escribe tu código»
  J->>A: código de la aplicación
  A->>C: verifica el código
  C-->>A: tokens
  A-->>J: token de acceso + cookie de renovación
```

El token de renovación viaja en una cookie `HttpOnly`, así que ningún script de la página puede leerlo. Una cuenta administrativa **no entra solo con contraseña**: si Cognito no pide el segundo factor, Account rechaza la sesión.

El segundo factor por correo o SMS quedó programado, pero solo se activó la aplicación de autenticación.

## 🔧 Cómo se hizo

Fue el primer servicio, a cargo de **Team Alfa** desde el primer sprint. Empezó con un proveedor de identidad simulado y terminó conectado a Amazon Cognito.

**Lo que se complicó**

- **Sesiones que se perdían al recargar.** Activamos la rotación del token de renovación por seguridad y, sin saberlo, rompimos la renovación para todos: nuestra forma de renovar no era compatible. Se desactivó, y el motivo quedó escrito junto al código.
- **Una migración con la fecha equivocada.** Le pusimos la fecha en que se escribió, no la de su despliegue. Quedó antes que otra ya aplicada, el migrador la rechazó y el servicio no arrancó en producción.
- **Avatares que desaparecieron.** Vivían en el disco del servidor. Al cambiar de máquina se perdieron 19 de 37, sin copia. Un archivo de usuario necesita un almacenamiento que sobreviva al servidor.

## 🚀 Pruébalo en tu equipo

Necesitas **Node.js 24**. Por defecto guarda en memoria, así que no hace falta Docker ni base de datos:

```bash
git clone https://github.com/Dabji/Nexus-Battle-Account.git
cd Nexus-Battle-Account
npm ci
npm run build
npm start
```

|                         |                                          |
| ----------------------- | ---------------------------------------- |
| Documentación de la API | <http://localhost:3000/api/docs>         |
| Estado del servicio     | <http://localhost:3000/api/health/ready> |

Arranca sin autenticación real y sin cuentas. Para iniciar sesión de verdad necesita un grupo de usuarios de Cognito: las variables están en `.env.example`.

<details>
<summary><b>🧪 Pruebas</b></summary>

```bash
npm run test:unit
npm run test:integration
npm run test:coverage   # falla por debajo del 80 %
npm run test:db         # PostgreSQL real con Testcontainers; requiere Docker
```

</details>

<details>
<summary><b>📁 Estructura</b></summary>

```text
src/
├── domain/          Cuenta, roles, sanciones y privacidad, sin dependencias
├── application/     Casos de uso y puertos
├── adapters/        HTTP, PostgreSQL, Cognito, reportes y avatares
└── infrastructure/  Configuración, migraciones, salud y arranque
```

</details>

## 📖 Documentación

- [Guía técnica](docs/guia-tecnica.md): contratos, configuración y detalle de cada historia
- [Arquitectura](docs/architecture.md) · [Lista de apodos vetados](docs/nickname-blacklist.md) · [Idioma preferido](docs/preferred-language.md)
- [Elegibilidad para torneos](docs/hu-77-tournament-eligibility.md) · [País del perfil](docs/profile-country.md)
- [🎓 Aprende con este repositorio](LEARN.md) · [Cómo contribuir](CONTRIBUTING.md) · [Seguridad](SECURITY.md) · [Cambios](CHANGELOG.md)

## 🧩 Parte de Nexus Battles VI

|     | Repositorio                                                                | Qué hace                                   | Datos / tecnología |
| --- | -------------------------------------------------------------------------- | ------------------------------------------ | ------------------ |
| 🎮  | [Web](https://github.com/Dabji/Nexus-Battle-Web)                           | La aplicación: todo lo que ve el jugador   | React              |
| 🔐  | **Account** ← estás aquí                                                   | Registro, sesión, roles y sanciones        | PostgreSQL         |
| 🎒  | [Player-Inventory](https://github.com/Dabji/Nexus-Battle-Player-Inventory) | Héroes, equipamiento, cofres e inventario  | MongoDB            |
| 📚  | [Catalog](https://github.com/Dabji/Nexus-Battle-Catalog)                   | Productos, habilidades y su administración | MongoDB            |
| 🛒  | [Commerce](https://github.com/Dabji/Nexus-Battle-Commerce)                 | Carrito, pedidos y pago simulado           | PostgreSQL         |
| ⚔️  | [Combat](https://github.com/Dabji/Nexus-Battle-Combat)                     | Batallas por turnos, chat e IA de combate  | MongoDB            |
| 🗺️  | [Missions](https://github.com/Dabji/Nexus-Battle-Missions)                 | Misiones, dificultades y recompensas       | PostgreSQL         |
| 🏆  | [Tournament](https://github.com/Dabji/Nexus-Battle-Tournament)             | Torneos de doble eliminación               | PostgreSQL         |
| 🔨  | [Auction](https://github.com/Dabji/Nexus-Battle-Auction)                   | Subastas, pujas y puja automática          | PostgreSQL         |
| 💰  | [Wallet](https://github.com/Dabji/Nexus-Battle-Wallet)                     | Créditos, reservas y apuestas              | PostgreSQL         |
| 💬  | [Community](https://github.com/Dabji/Nexus-Battle-Community)               | Comentarios, reseñas y moderación          | PostgreSQL         |
| 🔔  | [Notifications](https://github.com/Dabji/Nexus-Battle-Notifications)       | Avisos en la campana y correos             | MongoDB            |
| 🤖  | [Chatbot](https://github.com/Dabji/Nexus-Battle-Chatbot)                   | Asistente propio en Python, sin LLM        | PostgreSQL         |
| ☁️  | [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure)     | AWS con Terraform, ADR y despliegue        | Terraform          |
| 📋  | [Management](https://github.com/Dabji/Nexus-Battle-Management)             | Backlog, historias de usuario y Scrum      | GitHub Projects    |

## 👥 Quiénes lo construyeron

<table>
<tr>
<td align="center" width="140"><a href="https://github.com/Dabji"><img src="https://github.com/Dabji.png?size=120" width="64" alt="Dabji" /><br /><sub><b>Dabji</b></sub></a><br /><sub>Team Alfa</sub></td>
<td align="center" width="140"><a href="https://github.com/josemora090525"><img src="https://github.com/josemora090525.png?size=120" width="64" alt="josemora090525" /><br /><sub><b>josemora090525</b></sub></a><br /><sub>Team Alfa</sub></td>
<td align="center" width="140"><a href="https://github.com/Santiagovi2006"><img src="https://github.com/Santiagovi2006.png?size=120" width="64" alt="Santiagovi2006" /><br /><sub><b>Santiagovi2006</b></sub></a><br /><sub>Team Gama</sub></td>
<td align="center" width="140"><a href="https://github.com/guishe2207"><img src="https://github.com/guishe2207.png?size=120" width="64" alt="guishe2207" /><br /><sub><b>guishe2207</b></sub></a><br /><sub>Team Gama</sub></td>
<td align="center" width="140"><a href="https://github.com/Richard117297"><img src="https://github.com/Richard117297.png?size=120" width="64" alt="Richard117297" /><br /><sub><b>Richard117297</b></sub></a><br /><sub>Team Alfa</sub></td>
<td align="center" width="140"><a href="https://github.com/mateo181230-cmyk"><img src="https://github.com/mateo181230-cmyk.png?size=120" width="64" alt="mateo181230-cmyk" /><br /><sub><b>mateo181230-cmyk</b></sub></a><br /><sub>Team Beta</sub></td>
</tr>
<tr>
<td align="center" width="140"><a href="https://github.com/STICHWAR"><img src="https://github.com/STICHWAR.png?size=120" width="64" alt="STICHWAR" /><br /><sub><b>STICHWAR</b></sub></a><br /><sub>Team Gama</sub></td>
</tr>
</table>

<sub>Según el historial de este repositorio. El equipo completo, de 18 personas, está en [Nexus-Battle-Web](https://github.com/Dabji/Nexus-Battle-Web#-equipo).</sub>

## 📄 Licencia

Código bajo [licencia MIT](LICENSE). Proyecto académico de la Universidad Pontificia Bolivariana (UPB). El arte y la marca que aparecen en las capturas se rigen por el [inventario de recursos de Web](https://github.com/Dabji/Nexus-Battle-Web/blob/main/docs/assets/inventario-activos.md).

---

<div align="center">

## 🇺🇸 English

</div>

**Account** is the front door of Nexus Battles VI, a browser RPG built by students at Universidad Pontificia Bolivariana, Colombia. It owns profiles, roles, sanctions and privacy requests, and never stores a password: Amazon Cognito does.

- **Identity comes first:** the subject is taken from a verified token, never from the request body.
- **One source of truth for roles:** Account decides and Cognito mirrors them, so the other services read them from a signed token.
- **Administrators need a second factor.** If Cognito does not ask for one, the login is refused.
- **Privacy built in:** data export and account deletion requests.
- **Clean + Hexagonal**, 80 test files and an 80% coverage floor.

**Run it:** `npm ci && npm run build && npm start` with Node.js 24. It stores data in memory by default; API docs at <http://localhost:3000/api/docs>.

<details>
<summary><b>All 15 repositories</b></summary>

|     | Repository                                                                 | What it does                            | Data / tech     |
| --- | -------------------------------------------------------------------------- | --------------------------------------- | --------------- |
| 🎮  | [Web](https://github.com/Dabji/Nexus-Battle-Web)                           | The app: everything the player sees     | React           |
| 🔐  | **Account** ← you are here                                                 | Sign-up, sessions, roles and sanctions  | PostgreSQL      |
| 🎒  | [Player-Inventory](https://github.com/Dabji/Nexus-Battle-Player-Inventory) | Heroes, gear, chests and inventory      | MongoDB         |
| 📚  | [Catalog](https://github.com/Dabji/Nexus-Battle-Catalog)                   | Products, skills and their back office  | MongoDB         |
| 🛒  | [Commerce](https://github.com/Dabji/Nexus-Battle-Commerce)                 | Cart, orders and simulated checkout     | PostgreSQL      |
| ⚔️  | [Combat](https://github.com/Dabji/Nexus-Battle-Combat)                     | Turn-based battles, chat and combat AI  | MongoDB         |
| 🗺️  | [Missions](https://github.com/Dabji/Nexus-Battle-Missions)                 | Missions, difficulties and rewards      | PostgreSQL      |
| 🏆  | [Tournament](https://github.com/Dabji/Nexus-Battle-Tournament)             | Double-elimination tournaments          | PostgreSQL      |
| 🔨  | [Auction](https://github.com/Dabji/Nexus-Battle-Auction)                   | Auctions, bids and auto-bid             | PostgreSQL      |
| 💰  | [Wallet](https://github.com/Dabji/Nexus-Battle-Wallet)                     | Credits, holds and stakes               | PostgreSQL      |
| 💬  | [Community](https://github.com/Dabji/Nexus-Battle-Community)               | Comments, reviews and moderation        | PostgreSQL      |
| 🔔  | [Notifications](https://github.com/Dabji/Nexus-Battle-Notifications)       | In-app alerts and emails                | MongoDB         |
| 🤖  | [Chatbot](https://github.com/Dabji/Nexus-Battle-Chatbot)                   | In-house Python assistant, no LLM       | PostgreSQL      |
| ☁️  | [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure)     | AWS with Terraform, ADRs and deployment | Terraform       |
| 📋  | [Management](https://github.com/Dabji/Nexus-Battle-Management)             | Backlog, user stories and Scrum         | GitHub Projects |

</details>

Code under the [MIT License](LICENSE). Academic project of the Universidad Pontificia Bolivariana (UPB).
