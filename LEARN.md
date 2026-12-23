# 🎓 Aprende con Account / Learn with Account

> **ES:** Guía de estudio del repositorio: el reto, las decisiones y ejercicios para practicar.
> **EN:** A study guide to this repository: the challenge, the decisions and exercises to practice.

---

# 🇪🇸 Español

**Account** forma parte de **Nexus Battles VI**, un videojuego web construido por 18 estudiantes de la **Universidad Pontificia Bolivariana (UPB)** entre agosto y octubre de 2026. Esta guía explica qué se puede aprender de él, aunque no conozcas el resto del proyecto.

## 🎯 El reto

> ¿Cómo saber quién es alguien sin guardar su contraseña?

## Paso 1: Separar identidad y cuenta

Cognito comprueba quién es la persona. Account guarda lo que el juego necesita saber: apodo, rol, sanciones e idioma.

> **Aprendizaje clave:** lo que no guardas no te lo pueden robar.

## Paso 2: Fallar cerrado

Si Cognito no responde al cambiar un rol, no se guarda nada. Si una cuenta administrativa llega sin segundo factor, no entra.

> **Aprendizaje clave:** ante la duda, la opción segura es negar.

## Paso 3: No dar pistas

Un correo que no existe y una contraseña equivocada producen la misma respuesta. Así no se puede averiguar quién tiene cuenta.

> **Aprendizaje clave:** un mensaje de error también es información.

## 🧪 Ejercicios

1. Busca en `src/domain/policies` la regla del segundo factor y escribe un caso de prueba nuevo.
2. Añade una palabra a `docs/nickname-blacklist.txt` y comprueba con las pruebas qué apodos deja de aceptar.
3. Dibuja qué pasaría si el rol se guardara antes de reflejarlo en Cognito y este fallara.

## 📚 Para seguir

- El [README](README.md) cuenta qué hace el proyecto y cómo ejecutarlo.
- La [guía técnica](docs/guia-tecnica.md) entra en el detalle.
- Las decisiones de arquitectura de todo el juego están en [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure/tree/main/docs/adr).

---

---

# 🇺🇸 English

**Account** is part of **Nexus Battles VI**, a browser game built by 18 students at **Universidad Pontificia Bolivariana (UPB)**, Colombia, between August and October 2026. This guide covers what you can learn from it, even if you do not know the rest of the project.

## 🎯 The challenge

> How do you know who someone is without storing their password?

## Step 1: Split identity from account

Cognito proves who the person is. Account stores what the game needs to know: nickname, role, sanctions and language.

> **Key takeaway:** data you never store cannot be stolen from you.

## Step 2: Fail closed

If Cognito does not answer while changing a role, nothing is saved. If an admin account arrives without a second factor, it is refused.

> **Key takeaway:** when in doubt, the safe answer is no.

## Step 3: Give no hints

An unknown email and a wrong password produce the same answer, so nobody can find out who has an account.

> **Key takeaway:** an error message is information too.

## 🧪 Exercises

1. Find the second-factor rule in `src/domain/policies` and write a new test case for it.
2. Add a word to `docs/nickname-blacklist.txt` and use the tests to see which nicknames are now refused.
3. Draw what would happen if the role were saved before mirroring it to Cognito and Cognito failed.

## 📚 Keep going

- The [README](README.md) has an English summary and how to run the project.
- The game's architecture decisions, in Spanish, live in [Infrastructure](https://github.com/Dabji/Nexus-Battle-Infrastructure/tree/main/docs/adr).
