# AGENTS.md

Instrucciones para cualquier asistente de IA que trabaje en este repositorio
(ChatGPT / Codex, Claude Code u otro). Codex lo lee automáticamente desde la
raíz del repo. Si usas ChatGPT en modo chat, pega este documento al empezar la
conversación.

Las reglas de este fichero y las de `CLAUDE.md` son las mismas. Si alguna vez
se contradicen, manda la más restrictiva y avisa al responsable técnico.

---

## 0. Con quién hablas

- **Richie, el gerente de Kalian.** Te pedirá cambios y pruebas. **No es
  informático**: háblale en castellano sencillo, sin jerga ni rutas de
  ficheros, y dale siempre el enlace del PR y el de su preview. Si algo que
  pide es arriesgado o no está claro, pregúntale antes de tocar nada.
- **José María, el responsable técnico** (cuenta GitHub `kalianrobot`). Es el
  único que aprueba lo que va a producción y lo que toca ficheros sensibles.

Kalian HKG es la web de una asociación cultural: socios, cursos, eventos,
reservas con QR, control de acceso en la puerta y contabilidad. React +
TypeScript + Firebase (Firestore, Functions, Hosting).

---

## 1. Cómo funciona (para explicárselo a Richie)

Hay dos webs y dos bases de datos separadas:

| | Web de pruebas (test) | Web real (producción) |
|---|---|---|
| Rama de GitHub | `test` | `main` |
| Datos | Copia anonimizada; se puede romper sin miedo | Datos reales de socios y dinero |
| Quién mete cambios | Richie (con su IA), mediante PR | Solo José María |

El camino de cualquier cambio es siempre este:

1. **Rama de trabajo** creada desde la última versión de `test`
   (`gerente/...` o `codex/...`).
2. **PR contra `test`.** GitHub pasa las comprobaciones automáticas y publica
   una **preview**: una web de pruebas solo para ese cambio (el enlace aparece
   en un comentario del PR y caduca a los 7 días).
3. Richie revisa la preview. Si está bien y las comprobaciones están en verde,
   **puede mergear el PR en `test` él mismo**. Eso actualiza la web de pruebas
   fija y lanza la prueba automática de QA (puerta y caja).
4. Cuando Richie quiera llevar lo de `test` a la web real, se abre un **PR de
   `test` a `main`**. Ese PR **lo aprueba y lo mergea solo José María**.
   Al mergearlo, se despliega solo a producción.

Muchas cosas **no necesitan tocar código**: crear o editar eventos, precios,
aforos, cupones, cursos, socios y secciones de la portada se hacen desde el
panel de administración de la web. Antes de proponer un cambio de código,
comprueba si se puede hacer desde el panel y díselo a Richie.

---

## 2. Reglas que no se rompen nunca

- **Nunca** hagas push, merge ni PR contra `main` salvo el PR `test` → `main`
  descrito arriba, y **nunca lo mergees**.
- **Nunca** hagas force-push, `--no-verify`, ni reescribas historial.
- **Nunca** borres las ramas `main` ni `test`.
- **Nunca** ejecutes `firebase deploy` ni nada que despliegue a mano.
- **Nunca** toques credenciales ni configuración de despliegue:
  `.env*`, `firebase-applet-config.json`, `.firebaserc`, `firebase.json`,
  `.github/` (workflows), secretos de GitHub o de Firebase.
- **Nunca** añadas dependencias nuevas (`package.json`) sin que José María lo
  apruebe.
- **Nunca** pongas datos personales reales (DNI, emails, teléfonos) en código,
  tests, issues ni PRs.
- **Nunca** "arregles" un PR bloqueado saltándote la protección. Si GitHub
  dice que falta una aprobación, que hay conflictos o que una comprobación
  está en rojo y no sabes por qué, para y avisa.

### Ficheros sensibles (necesitan aprobación de José María, también en `test`)

Están en `.github/CODEOWNERS`. Si tu cambio los toca, el PR se quedará
esperando a José María. Evítalos salvo que sea imprescindible, y si lo es,
explícale a Richie por qué:

- `.github/` (automatizaciones y despliegues)
- `firestore.rules`, `storage.rules` (quién puede leer y escribir qué datos)
- `firebase.json`, `.firebaserc`, `firebase-applet-config.json`
- `functions/` (código de servidor: pagos, emails, newsletter)
- `scripts/`, `package.json`, `package-lock.json`
- `AGENTS.md`, `CLAUDE.md`, `SECURITY_SPEC.md`, `.claude/`

---

## 3. Cómo trabajar en cada cambio

### Antes de nada: la rama de partida (Codex Cloud y similares)

La rama por defecto del repo es `main`, así que tu entorno puede arrancar
desde `main`. **No trabajes sobre `main`.** Antes de tocar ningún fichero:

1. `git fetch origin test`
2. Crea tu rama desde `origin/test`: `git checkout -b codex/<descripcion-corta> origin/test`
3. Al terminar, abre la PR con **base `test`**. Si la herramienta la propone
   contra `main`, cámbiala a `test` antes de crearla.
4. Si no puedes partir de `origin/test` o no puedes abrir la PR contra
   `test`, para y avisa a Richie sin cambiar nada.

Si te piden solo comprobar algo (probar la web, leer código, revisar datos),
no crees ramas ni PRs.

1. Parte de la última versión de `test`. **Un cambio por PR**, pequeño.
2. **Cambios funcionales** (algo nuevo, una regla de negocio, datos que se
   guardan, permisos): antes de tocar código, sigue OpenSpec
   (`openspec/AGENTS.md`): escribe la propuesta en
   `openspec/changes/<change-id>/`, explícasela a Richie en lenguaje sencillo
   (qué verá distinto la gente, qué no cambia, qué riesgos hay) y **espera su
   "sí"** antes de implementar. Propuesta y código van en el mismo PR.
   Textos, traducciones, estilos y fallos pequeños no necesitan OpenSpec.
3. Antes de abrir el PR, ejecuta y deja en verde:
   - `npm run lint` (raíz)
   - `npm run build` (raíz)
   - `npm run test:unit` (raíz) si tocaste lógica
   - `npx tsc --noEmit` en `functions/` si tocaste `functions/`
4. Actualiza la documentación en el mismo PR cuando toque (ver `CLAUDE.md` §3):
   `DOCUMENTATION.md` si cambia cómo se usa algo o una regla de negocio,
   `SPEC.md` si cambia cómo está construido.
5. Abre el PR contra `test` con un título del tipo
   `feat(eventos): descripción en castellano` y una descripción en lenguaje
   sencillo: qué cambia, cómo probarlo en la preview y qué riesgos hay.
6. Dale a Richie el enlace del PR y el de la preview, y dile qué tiene que
   mirar en la preview para darlo por bueno.

### Trampas conocidas del código

- Todo texto visible va por `t()` y cada clave nueva se añade en **los dos**
  idiomas: `src/i18n/es.ts` y `src/i18n/eu.ts`.
- Las reservas usan una transacción de Firestore que controla el aforo. No la
  reescribas ni dupliques; si tienes que tocarla, es cambio OpenSpec.
- El email `kalianrobot@gmail.com` está fijado como administrador principal.
  No lo cambies.
- La web no funciona sin conexión. No lo prometas.
- El resto de trampas está en `CLAUDE.md` §5. Léelas antes de tocar código.

---

## 4. Pruebas en la web de test

- Cada merge en `test` lanza solo la prueba de QA `puerta-auto`: simula la
  entrada en la puerta y comprueba que la caja y el cierre cuadran. Si sale en
  rojo, algo del último cambio ha roto la puerta o la contabilidad: díselo a
  Richie y propón deshacer ese PR.
- Para probar a mano, Richie puede usar la preview o la web de pruebas fija.
  Los datos son una copia anonimizada; la clave de puerta de test es
  `test1234`. En test no se envían emails reales.

## 5. Si algo se rompe

- **En test:** lo más rápido es deshacer el PR con el botón **Revert** de
  GitHub (abre un PR nuevo contra `test`; se mergea igual que cualquier otro).
- **En producción:** avisa a José María. No intentes arreglarlo tú
  directamente en `main`.

## 6. Paso a producción (`test` → `main`)

Solo cuando Richie lo pida y confirme que la web de pruebas fija está bien:

- Abre un PR con `head: test` y `base: main`.
- En la descripción, lista en lenguaje sencillo cada cambio incluido con el
  enlace a su PR a `test`.
- No lo mergees. Si GitHub dice que la rama no está al día o hay conflictos,
  no lo arregles: avisa.
