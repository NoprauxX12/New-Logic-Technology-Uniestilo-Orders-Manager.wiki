# Calidad del Software

Estándares de nombramiento, herramientas de análisis estático, estrategia de ramas y pipeline de integración continua del proyecto **Uniestilo Orders Manager**.

La fuente de verdad dentro del repositorio son `CLAUDE.md` (convenciones de código), `CONTRIBUTING.md` (flujo de ramas y pull requests) y `docs/adr/` (decisiones de arquitectura). Esta página es su versión publicada, con la justificación de cada decisión y sus referencias.

## Resumen de herramientas

| Herramienta | Rol | Versión | Configuración |
| --- | --- | --- | --- |
| **ESLint 9** (flat config) | Analizador estático principal: errores probables, malas prácticas de React/Next.js y reglas de TypeScript | `^9` | `eslint.config.mjs` |
| **TypeScript** en modo `strict` | Verificación de tipos en todo el proyecto | `^5` | `tsconfig.json` |
| **Prettier 3** | Formateador: corrige automáticamente los errores estéticos | `3.9.6` | `prettier.config.mjs` |
| **commitlint** | Analiza el mensaje de commit contra Conventional Commits | `21.2.2` | `commitlint.config.mjs` |
| **Husky + lint-staged** | Ejecutan las anteriores antes de cada commit | `9.1.7` / `17.5.0` | `.husky/`, campo `lint-staged` de `package.json` |
| **EditorConfig** | Codificación, fin de línea e indentación, independiente del editor | — | `.editorconfig` |
| **GitHub Actions** | Pipeline de integración continua que bloquea el merge | — | `.github/workflows/ci.yml` |
| **GitHub Rulesets** | Protección de `main` y `develop`, versionada en el repositorio | — | `scripts/github/rulesets/*.json` |

---

# 1. Estándares de nombramiento

## Principio general

El proyecto **no inventa un estándar propio**: adopta el estándar oficial o de comunidad de cada tecnología que usa, y solo agrega reglas donde esos estándares no dicen nada (concretamente, el idioma de los identificadores).

La razón es práctica. El equipo son cinco personas con sprints cortos y una demo al cierre de cada uno; no podemos gastar revisiones de pull request discutiendo si un archivo va en `camelCase` o en `kebab-case`. Al adoptar convenciones que ya conocen React, TypeScript y PostgreSQL, cualquier integrante —y cualquiera que entre al proyecto después— llega sabiendo las reglas, y las herramientas del ecosistema (ESLint, Prettier, el generador de tipos de Supabase) funcionan sin configuración a la medida.

## Código TypeScript / React

| Elemento | Convención | Ejemplo |
| --- | --- | --- |
| Componente React y su archivo | `PascalCase` | `OrdenCard.tsx`, `TableroAvance.tsx` |
| Función, variable, constante local | `camelCase` | `getOrdenes()`, `fechaEntrega` |
| Hook personalizado y su archivo | `camelCase` con prefijo `use` | `useOrden.ts` |
| Archivo que no exporta un componente | `camelCase` | `formatFecha.ts`, `queries.ts` |
| Tipo, interfaz y enum | `PascalCase` | `Orden`, `RolUsuario` |
| Carpeta | `kebab-case` | `src/features/lote-taller/` |
| Variable de entorno | `UPPER_SNAKE_CASE` | `NEXT_PUBLIC_SUPABASE_URL` |
| Archivo de prueba | igual que el archivo probado + `.test` | `transitions.test.ts` |

**Justificación.** La documentación oficial de React exige que los componentes empiecen en mayúscula: no es preferencia estética, es un requisito del compilador de JSX, que trata las etiquetas en minúscula como elementos HTML nativos. Nombrar el archivo igual que el componente que exporta hace que el nombre del archivo y el del símbolo importado coincidan, lo que simplifica la búsqueda y evita imports renombrados. Para todo lo demás, `camelCase` es la convención del *TypeScript Handbook* y de la Google TypeScript Style Guide.

Las carpetas van en `kebab-case` porque los segmentos de carpeta del App Router se convierten en segmentos de URL, y las URL en minúscula con guiones son la práctica estándar de la web. Además evita los problemas de mayúsculas entre macOS, que no distingue mayúsculas en el sistema de archivos, y el Linux de CI y de Vercel, que sí: un import que funciona en el portátil y falla en el despliegue es de los errores más caros de diagnosticar.

## Rutas del App Router

Los nombres de archivo dentro de `src/app/` **no** los elige el equipo: los define Next.js. `page.tsx`, `layout.tsx`, `loading.tsx`, `error.tsx`, `route.ts`, los grupos de rutas entre paréntesis `(app)` y los segmentos dinámicos entre corchetes `[ordenId]` son convenciones del framework y se usan tal cual.

Los segmentos dinámicos sí los nombra el equipo y siguen la regla de `camelCase`: `[ordenId]`, no `[orden_id]` ni `[id]`. Un nombre específico dice de qué entidad es el identificador cuando se lee el `params` en el componente.

## Base de datos (PostgreSQL / Supabase)

| Elemento | Convención | Ejemplo |
| --- | --- | --- |
| Tabla | `snake_case`, singular | `orden`, `avance_seccion`, `lote_taller` |
| Columna | `snake_case` | `fecha_entrega`, `usuario_id` |
| Llave foránea | `<tabla>_id` | `orden_id` |
| Enum | `snake_case` | `rol`, `checkpoint` |
| Archivo de migración | `snake_case` descriptivo | `crear_orden_e_items`, `rls_avance_seccion` |
| Política RLS | frase que describe quién puede qué | `admin_lee_todas_las_ordenes` |

**Justificación.** PostgreSQL convierte a minúsculas cualquier identificador que no venga entre comillas dobles. Un `fechaEntrega` sin comillas se almacena como `fechaentrega`, y a partir de ahí toda consulta necesita comillas para funcionar. `snake_case` es la única convención que sobrevive a esa regla sin fricción, y es la que usan la documentación de PostgreSQL y la de Supabase. El nombre de tabla va en singular porque una fila es *una* orden, y porque el generador de tipos de Supabase deriva el nombre del tipo directamente del nombre de la tabla.

## Idioma de los identificadores

El dominio se escribe **en español, sin tildes ni eñes**: `ordenId`, `fechaEntrega`, `avance_seccion`, `disenoFicha`.

**Justificación.** El cliente es una empresa colombiana y el vocabulario del taller es español: *orden*, *ficha técnica*, *taller satélite*, *marcación*, *bordado*. Traducir esos términos al inglés obliga a un salto mental en cada conversación con la Product Owner y abre la puerta a traducciones inconsistentes del mismo concepto (¿*batch*, *shipment* o *lot* para un lote a taller?). Al conservar el término del negocio, el nombre en el código es literalmente el nombre que usa quien va a usar el sistema.

Se eliminan tildes y eñes porque los identificadores viajan por herramientas que no siempre las tratan bien: nombres de archivo entre sistemas operativos, ramas de Git, URLs, nombres de columna en SQL. `diseno` en lugar de `diseño` es el único costo de esa decisión, y se paga una sola vez.

La excepción es todo lo que ya define una tecnología: `page.tsx`, `layout.tsx`, `useState`, `createClient`. Ahí manda el framework.

## Git: ramas, commits y pull requests

| Elemento | Convención | Ejemplo |
| --- | --- | --- |
| Rama de HU | `feature/HU-XX-descripcion` en kebab-case | `feature/HU-01-registrar-orden` |
| Rama de corrección | `fix/HU-XX-descripcion` | `fix/HU-08-doble-marcado` |
| Rama sin HU | `chore/…`, `docs/…`, `ci/…` | `chore/ci-cache` |
| Commit | Conventional Commits, en español, imperativo | `feat(HU-01): registrar orden con sus ítems` |
| Título de pull request | idéntico al formato de commit | `feat(HU-10): despachar lote a taller` |

**Justificación.** Conventional Commits es un estándar público y ampliamente adoptado, con herramientas listas para validarlo. Usar el identificador de la historia de usuario como *scope* enlaza cada commit con el backlog sin depender de que alguien recuerde escribir el número: al leer `git log` se ve qué HU tocó cada cambio, y al leer un HU se puede rastrear su código.

> El identificador canónico es el **HU-XX** del backlog. El número de issue de GitHub es distinto y **no coincide**: HU-13 no es el issue #13.

## Cómo se hacen cumplir

El estándar no depende de la memoria de nadie. Lo sostienen cinco capas, cuatro de ellas automáticas:

| Capa | Qué verifica | Cuándo corre |
| --- | --- | --- |
| **EditorConfig** | Codificación, fin de línea, indentación de 2 espacios, sin espacios sobrantes | Al escribir, en el editor |
| **Prettier** | Formato de todo el repositorio y orden de las clases de Tailwind | Al guardar, en `pre-commit` y en CI |
| **ESLint** | 470 reglas del preset de Next.js y de TypeScript, con `no-explicit-any` y `ban-ts-comment` en nivel *error* | En `pre-commit` sobre lo *staged* y en CI |
| **commitlint** | Formato del mensaje de commit | En el hook `commit-msg`, antes de que el commit exista |
| **Revisión de pares** | Nombres del dominio: que el término sea el que usa el taller y sea el mismo en toda la base de código | En cada pull request |

Los hooks de Git los instala Husky solos con `npm install`, y no se saltan con `--no-verify`. Un pull request cuyo formato o *lint* falle deja el CI en rojo y no se puede mezclar.

---

# 2. Análisis estático de código

## ESLint

```js
// eslint.config.mjs
import { defineConfig, globalIgnores } from "eslint/config";
import nextVitals from "eslint-config-next/core-web-vitals";
import nextTs from "eslint-config-next/typescript";
import prettier from "eslint-config-prettier/flat";

export default defineConfig([
  ...nextVitals,
  ...nextTs,
  // Desactiva las reglas de estilo que chocan con Prettier. Va de último.
  prettier,
  globalIgnores([
    ".next/**",
    "out/**",
    "build/**",
    "coverage/**",
    "next-env.d.ts",
    // Generado por `npm run db:types`
    "src/types/database.types.ts",
  ]),
]);
```

La configuración resultante activa **470 reglas**. Entre ellas, dos que el equipo considera innegociables y que están en nivel *error* (no *warning*):

- `@typescript-eslint/no-explicit-any` — prohíbe el tipo `any`. Si un tipo es difícil, se usa `unknown` y se estrecha.
- `@typescript-eslint/ban-ts-comment` — prohíbe silenciar al compilador con `@ts-ignore`.

Ambas convierten en error de build lo que de otro modo sería una fuga silenciosa del sistema de tipos, que es justamente lo que sostiene las reglas del dominio (estado derivado, motor de workflow, auditoría inmutable).

### Justificación de la elección

**Por qué ESLint.** Es el analizador estático estándar del ecosistema JavaScript/TypeScript: es la herramienta que Next.js integra de fábrica, la que soportan todos los editores del equipo y la que tiene reglas específicas para React y para el App Router. Usar otra cosa significaría renunciar a las reglas que conocen el framework.

**Por qué estos presets y no una lista de reglas propia.** El equipo parte de dos configuraciones recomendadas por la comunidad en lugar de armar la suya:

- `eslint-config-next/core-web-vitals` es el preset **recomendado por Vercel**, más estricto que el básico: además de los errores clásicos de React (dependencias de hooks, `key` en listas), incluye las reglas que afectan las Core Web Vitals — por ejemplo, obligar a `next/image` en lugar de `<img>` y a `next/link` en lugar de `<a>` para navegación interna. Eso importa aquí: la aplicación la van a usar operarios desde el celular en el taller, y el rendimiento percibido es un requisito no funcional del proyecto, no un lujo.
- `eslint-config-next/typescript` agrega el conjunto recomendado de `typescript-eslint`, que es lo que trae las reglas de tipos citadas arriba.

Empezar por el modo recomendado y endurecer después es deliberado: una configuración demasiado agresiva desde el día uno produce cientos de avisos que el equipo aprende a ignorar, y un aviso ignorado no sirve de nada.

**Por qué `eslint-config-prettier` de último.** ESLint históricamente traía reglas de estilo (comillas, punto y coma, longitud de línea) que hoy hace mejor un formateador. Si ambas herramientas opinan sobre lo mismo, se pelean: ESLint marca error donde Prettier acaba de formatear. `eslint-config-prettier` apaga exactamente esas reglas, y por eso va en la última posición del arreglo, donde puede sobrescribir a las anteriores. El resultado es una división limpia: **Prettier decide cómo se ve el código, ESLint decide si el código está bien.**

**Qué se ignora y por qué.** `src/types/database.types.ts` lo genera Supabase con `npm run db:types` y no se edita a mano: analizarlo produciría errores sobre código que el equipo no escribe ni puede arreglar. El resto de rutas ignoradas son artefactos de build.

## TypeScript en modo estricto

`tsconfig.json` tiene `"strict": true`, que activa el conjunto completo de comprobaciones estrictas del compilador — entre ellas `strictNullChecks`, que obliga a manejar explícitamente los valores `null` y `undefined`.

Es la comprobación estática más valiosa del proyecto, y la razón es el dominio: casi todos los datos vienen de Supabase, donde cualquier columna anulable llega como `T | null`. Sin `strictNullChecks`, una ficha técnica que aún no se ha adjuntado o un lote que todavía no volvió del taller producen un error en tiempo de ejecución, en producción, delante del cliente. Con él, ese caso es un error de compilación que no pasa del pipeline.

Se ejecuta con `npm run typecheck`, que corre `next typegen` (genera los tipos de las rutas del App Router) y después `tsc --noEmit`.

## Prettier: corrección automática de errores estéticos

Prettier es un formateador determinista: reescribe el archivo, no solo señala el problema.

```js
// prettier.config.mjs
const config = {
  // Valores por defecto de Prettier (comillas dobles, punto y coma, 80 columnas).
  // El único agregado es el plugin que ordena las clases de Tailwind.
  plugins: ["prettier-plugin-tailwindcss"],
};
```

**Justificación.** Se usan los valores por defecto **a propósito**: la configuración de Prettier no es una decisión técnica sino una convención arbitraria, y discutirla cuesta más de lo que rinde. Al no configurar nada, el proyecto se ve como cualquier otro proyecto del ecosistema y nadie tiene que aprender un dialecto local.

El único agregado es `prettier-plugin-tailwindcss`, que ordena las clases de utilidad de Tailwind siempre en el mismo orden. Sin él, dos personas escriben las mismas clases en distinto orden y el `diff` del pull request muestra un cambio donde no hubo ninguno.

## Dónde se ejecuta cada cosa

La misma comprobación corre en tres momentos, cada vez más difícil de saltar.

### 1. En el editor, al escribir

`.vscode/settings.json` está versionado y configura el editor para todo el equipo:

```json
{
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.formatOnSave": true,
  "editor.codeActionsOnSave": { "source.fixAll.eslint": "explicit" },
  "eslint.useFlatConfig": true
}
```

Al guardar, Prettier formatea y ESLint aplica sus correcciones automáticas. `.vscode/extensions.json` recomienda las extensiones necesarias, así que el editor las ofrece solo al abrir el proyecto.

### 2. Antes del commit (Husky + lint-staged)

```
.husky/pre-commit   → npx lint-staged
.husky/commit-msg   → npx --no -- commitlint --edit "$1"
```

`lint-staged` corre las herramientas **solo sobre los archivos en el *stage***, lo que mantiene el hook en un par de segundos:

```json
"lint-staged": {
  "*.{ts,tsx,js,jsx,mjs,cjs}": ["eslint --fix", "prettier --write"],
  "*.{json,md,css,yml,yaml}": ["prettier --write"]
}
```

Husky se instala solo al correr `npm install` (script `prepare`). Los hooks **no se saltan con `--no-verify`**: es un acuerdo del equipo, no una sugerencia.

### 3. En el pipeline (última barrera)

`npm run check` encadena las cuatro verificaciones y es lo que corre el CI en cada pull request.

## Comandos

| Comando | Qué hace |
| --- | --- |
| `npm run lint` | ESLint sobre todo el repositorio |
| `npm run lint:fix` | ESLint aplicando las correcciones automáticas |
| `npm run format` | Prettier reescribiendo todo el repositorio |
| `npm run format:check` | Prettier verificando sin modificar (lo que corre el CI) |
| `npm run typecheck` | `next typegen` + `tsc --noEmit` |
| `npm run check` | Las cuatro anteriores más los tests. **Correrlo antes de abrir un pull request** |

---

# 3. Estrategia de ramas

## Git Flow simplificado

Dos ramas de larga vida y una rama efímera por historia de usuario:

| Rama | Para qué | Quién escribe |
| --- | --- | --- |
| `main` | Producción (Vercel). Solo recibe un pull request de *release* por sprint desde `develop` | Nadie directo |
| `develop` | Integración del sprint (preview de Vercel). Rama base de todos los pull requests | Nadie directo |
| `feature/HU-XX-descripcion` | Trabajo de una historia de usuario | Su responsable |
| `fix/HU-XX-descripcion` | Corrección de un bug de una historia de usuario | Quien lo arregla |
| `chore/…`, `docs/…`, `ci/…` | Cambios sin HU: tooling, documentación, CI | Cualquiera |
| `hotfix/descripcion` | Arreglo urgente en producción. Sale de `main`; se mezcla a `main` y a `develop` | Quien lo arregla |

Las ramas de HU entran a `develop` con **squash**, de modo que `develop` tiene un commit por historia de usuario. El *release* de `develop` a `main` entra con **merge commit**, para que las dos ramas no diverjan.

## Justificación

**Por qué no *trunk-based development* (una sola rama).** La demo de cierre de sprint necesita una rama estable que no se mueva mientras el equipo sigue integrando trabajo. Con una sola rama, cualquier merge del lunes siguiente afecta lo que se le mostró al cliente el viernes, y no queda un punto fijo al cual volver. `main` cumple ese papel: siempre refleja la última demo entregada.

**Por qué no Git Flow completo** (con ramas `release/*` y `hotfix/*` obligatorias). Para un proyecto de tres sprints y cinco personas, esa ceremonia cuesta más de lo que rinde: cada release adicional es una rama más que sincronizar, y el equipo aún está aprendiendo el flujo. `hotfix/*` queda documentada como excepción para el caso real de un error en producción, sin volverla parte del ritual de cada sprint.

**Por qué una rama por historia de usuario.** El identificador de la HU aparece en el nombre de la rama, en el *scope* del commit y en el título del pull request, lo que hace la trazabilidad backlog ↔ código automática: dado un HU se encuentra su código, y dado un commit se encuentra su HU. Además, cinco personas trabajando en historias distintas necesitan aislamiento; una rama por HU es la unidad natural, y coincide con la unidad de revisión.

**Por qué `develop` como base de los pull requests.** Evita el error más común del equipo: abrir por descuido un pull request contra `main` y mezclar a producción trabajo a medio terminar.

Decisión completa, con contexto y consecuencias, en el ADR `docs/adr/0002-flujo-de-ramas-main-develop.md`.

## Flujo de trabajo de una historia de usuario

```bash
git checkout develop && git pull
git checkout -b feature/HU-01-registrar-orden
# trabajo en commits pequeños
npm run check
git push -u origin feature/HU-01-registrar-orden
gh pr create --base develop --fill   # o desde la web
```

1. Se abre el pull request contra `develop` usando la plantilla del repositorio. Título con el mismo formato del commit: `feat(HU-01): registrar orden con sus ítems`.
2. Se pide revisión a un compañero, idealmente a quien toca código vecino. **Nadie aprueba su propio pull request.**
3. Los comentarios se atienden con commits nuevos, sin *amend* ni *force push*, para que el revisor vea qué cambió.
4. Con la aprobación y el CI en verde: **Squash and merge**. La rama se borra sola.
5. `develop` se despliega al preview de Vercel, donde se verifica la historia.

Si `develop` avanzó mucho durante el trabajo, se integra con `git merge develop` en la rama propia, no con *rebase*, para no reescribir commits que ya fueron revisados.

---

# 4. Integración continua

## Pipeline

`.github/workflows/ci.yml` corre en cada pull request hacia `develop` o `main`, y en cada push a esas ramas:

```yaml
name: CI

on:
  pull_request:
    branches: [develop, main]
  push:
    branches: [develop, main]

concurrency:
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  ci:
    # Este nombre es el "status check" que exigen los rulesets de main y develop.
    name: CI
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version-file: .nvmrc
          cache: npm
      - run: npm ci
      - run: npm run format:check
      - run: npm run lint
      - run: npm run typecheck
      - run: npm run test:run
      - run: npm run build
```

Seis pasos, en orden de más barato a más caro, para que el pipeline falle rápido:

| Paso | Qué verifica |
| --- | --- |
| `npm ci` | Instalación reproducible desde `package-lock.json` |
| `format:check` | Prettier: el código está formateado |
| `lint` | ESLint: 470 reglas de Next.js y TypeScript |
| `typecheck` | `tsc --noEmit` en modo estricto |
| `test:run` | Vitest: los tests de las reglas del dominio |
| `build` | El build de producción de Next.js — el mismo que corre Vercel |

Notas de configuración:

- **`node-version-file: .nvmrc`** — la versión de Node del CI sale del mismo archivo que usan las máquinas del equipo. No hay una versión en el pipeline y otra en los portátiles.
- **`cache: npm`** — cachea las dependencias entre ejecuciones; sin esto cada pull request pagaría la instalación completa.
- **`concurrency` con `cancel-in-progress`** — al empujar dos veces seguidas a la misma rama, la ejecución anterior se cancela. Ahorra minutos de Actions y evita revisar un resultado ya obsoleto.
- **`HUSKY: 0`** — desactiva los hooks de Git dentro del CI, donde no aplican.
- Las variables de Supabase se pasan con **valores ficticios**: el build no llama a la base de datos, pero el código las lee al cargar. Ninguna credencial real vive en el pipeline.

## Cómo se bloquea el merge

La protección de `main` y `develop` está definida como **rulesets de GitHub versionados en el repositorio** (`scripts/github/rulesets/main.json` y `develop.json`) y se aplica con `scripts/github/protect-branches.sh`. Que sea un archivo en el repositorio y no una casilla en la interfaz significa que la configuración se revisa en un pull request como cualquier otro cambio, y que se puede reconstruir si alguien la desactiva.

Reglas activas en ambas ramas:

| Regla | Efecto |
| --- | --- |
| `pull_request` con `required_approving_review_count: 1` | No se puede mezclar sin la aprobación de otra persona |
| `required_review_thread_resolution` | Todos los hilos de la revisión deben quedar resueltos |
| `dismiss_stale_reviews_on_push` | Un push nuevo invalida las aprobaciones anteriores: nadie mezcla código que nadie revisó |
| `required_status_checks: [{ "context": "CI" }]` | **El pull request no se puede mezclar si el pipeline no está en verde** |
| `non_fast_forward` | Sin *force push*: la historia no se reescribe |
| `deletion` | Las ramas no se pueden borrar |
| `bypass_actors: []` | **Sin excepciones: la regla aplica también al dueño del repositorio** |

En `main`, además, `strict_required_status_checks_policy: true` exige que la rama esté actualizada con su base antes de mezclar: el CI tiene que haber corrido sobre el resultado real del merge, no sobre una versión vieja.

El efecto combinado es que un cambio llega a producción únicamente si pasó por un pull request, otra persona lo aprobó, todos los comentarios se resolvieron y las seis verificaciones del pipeline pasaron. Si hay que apagar la protección por una emergencia, se apaga en *Settings → Rules* y se vuelve a encender el mismo día.

## Cierre de sprint (release)

1. Congelar `develop` el día anterior a la demo: solo entran `fix`.
2. Pull request `develop` → `main` con título `release: sprint N`. Lo revisan el Scrum Master y una persona más. Aquí se usa **Merge commit**, no squash.
3. Etiqueta en `main`: `git tag -a v0.N.0 -m "Sprint N" && git push origin v0.N.0`.
4. Vercel despliega producción desde `main`.

## Entornos

| Entorno | Rama | Dónde |
| --- | --- | --- |
| Producción | `main` | Dominio de producción configurado en Vercel |
| Preview | `develop` | URL fija de preview que genera Vercel |
| Preview por pull request | cada PR | Vercel la comenta en el pull request |

Cada pull request obtiene su propio despliegue de preview, así que la revisión no es solo de código: quien revisa abre la URL y prueba la historia de usuario antes de aprobar. `.env.example` documenta las variables necesarias; cada persona tiene su `.env.local`, que no se sube al repositorio.

---

# Próximos pasos

El equipo tiene identificadas dos mejoras sobre esta base:

1. **Hacer que ESLint valide los nombres.** Hoy los estándares de nombramiento los sostienen Prettier, commitlint y la revisión de pares, pero ninguna regla verifica el *casing* de identificadores y archivos. La regla `@typescript-eslint/naming-convention` y el plugin `eslint-plugin-check-file` cubrirían ese hueco y convertirían la convención en algo verificable automáticamente.
2. **Análisis de vulnerabilidades de dependencias.** Añadir Dependabot y CodeQL —ambos gratuitos en repositorios públicos— para cubrir la seguridad de la cadena de dependencias, que hoy ninguna herramienta revisa.

# Referencias

**Nombramiento**

- React — *Your First Component*: los componentes deben empezar en mayúscula. https://react.dev/learn/your-first-component
- Next.js — *File Conventions* del App Router. https://nextjs.org/docs/app/api-reference/file-conventions
- Google TypeScript Style Guide — identificadores y *casing*. https://google.github.io/styleguide/tsguide.html
- PostgreSQL — *Lexical Structure*: los identificadores sin comillas se convierten a minúsculas. https://www.postgresql.org/docs/current/sql-syntax-lexical.html
- Supabase — convenciones en las guías de base de datos. https://supabase.com/docs/guides/database/tables
- Conventional Commits 1.0.0 (español). https://www.conventionalcommits.org/es/v1.0.0/
- EditorConfig. https://editorconfig.org/

**Análisis estático**

- ESLint — *Configuration Files* (flat config). https://eslint.org/docs/latest/use/configure/configuration-files
- Next.js — configuración de ESLint y el preset `core-web-vitals`. https://nextjs.org/docs/app/api-reference/config/eslint
- typescript-eslint — configuraciones recomendadas. https://typescript-eslint.io/users/configs/
- TypeScript — la opción `strict` del compilador. https://www.typescriptlang.org/tsconfig/#strict
- Prettier — filosofía de opciones y por qué son pocas. https://prettier.io/docs/en/option-philosophy
- `eslint-config-prettier` — por qué apagar las reglas de estilo de ESLint. https://github.com/prettier/eslint-config-prettier
- Husky. https://typicode.github.io/husky/ · lint-staged. https://github.com/lint-staged/lint-staged

**Ramas e integración continua**

- Atlassian — comparación de estrategias de ramificación (Git Flow, GitHub Flow, trunk-based). https://www.atlassian.com/git/tutorials/comparing-workflows
- GitHub — *Rulesets* para proteger ramas. https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets
- GitHub Actions — `concurrency`. https://docs.github.com/en/actions/using-jobs/using-concurrency
