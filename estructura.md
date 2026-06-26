# Estructura y workflow — Torneo de Vibecoding PUCP

Basado en: bases oficiales del torneo + patrones de tus proyectos anteriores + lo que ya tienen scaffoldeado y configurado en `Hackathon-provisional/`.

---

## 0. Lo que de verdad están calificando

| Criterio | Peso | Qué lo sustenta |
|---|---|---|
| Arquitectura e Ingeniería | **40%** | README completo, `/docs` con diagrama, ADRs, historial de commits coherente |
| Funcionalidad y Despliegue | 30% | URL pública funcionando al momento de la evaluación |
| UX/UI | 15% | Que se vea y se use bien |
| Pitch | 15% | Los 5 min + Q&A técnico |

---

## 1. Stack recomendado

- **Frontend + Backend**: Next.js App Router (un repo, un deploy a Vercel)
- **Estilos**: Tailwind
- **IA**: Claude API, llamada server-side desde route handlers (`app/api/*/route.ts`)
- **Diseño UI**: Stitch (generación) → Antigravity (implementación) — sección 8
- **DB**: Supabase si el reto requiere persistencia real; si no, JSON en memoria
- **Deploy**: Vercel

---

## 2. Flujo del día — desde la idea hasta el demo

| Hora | Qué pasa | Output concreto |
|---|---|---|
| 09:30–10:00 | Kickoff + revelación del reto. Brainstorm de 3 ideas máx. Criterio: ¿se puede demo-ear en vivo? | 1 idea elegida |
| 10:00–10:45 | Taller SDD. Atentos — el método se aplica en el siguiente bloque | Notas del método |
| 10:45–11:30 | **Sprint 0 = aterrizar la idea.** Se completan los docs ya creados | `mvp-scope.md` lleno, `architecture.md` con módulos reales, README completo |
| 11:30 | Release Hito 1 | Tag + GitHub Release |
| 11:30–13:00 | Sprint 1: frontend modular (con Stitch si lo usan) | UI funcional |
| 13:00–14:15 | Almuerzo — laptops cerradas |
| 14:15–17:30 | Sprint 2: backend, lógica, **deploy obligatorio** | URL pública + tests Jest |
| 17:30–18:00 | Tech Talk + freeze + ensayo (correr `ponytail-review`) | — |
| 18:00 | Release Hito 2 + Demo Day | Tag final + presentación |

---

## 3. Estructura real del repo (`Hackathon-provisional/`)

```
.
├── AGENTS.md                      ✅ — redirige a CLAUDE.md
├── CLAUDE.md                      ✅ completo
├── CONTEXT.md                     ✅ primera entrada lista
├── README.md                      🟡 parcial — falta nombre/descripción/roles
├── LICENSE
├── .env.example
├── .gitignore
├── estructura.md                  ← esta guía, vive también en el repo
│
├── docs/
│   ├── architecture.md            ✅ diagrama genérico — falta módulos del MVP
│   ├── mvp-scope.md                ⏳ solo headers, depende 100% del reto
│   └── adr/
│       └── 001-stack-elegido.md   ✅ completo
│
├── prompts/
│   └── sprint0v00.md              ⏳ instrucciones, se llena en Sprint 0
│
├── skills/
│   ├── frontend-design.md
│   ├── ui-ux-pro-max.md
│   ├── web-design-guidelines.md
│   ├── ponytail/
│   │   ├── ponytail/SKILL.md            ← activo siempre
│   │   └── ponytail-review/SKILL.md     ← correr antes del freeze (17:30)
│   └── stitch/
│       ├── stitch-design/               ← generar pantallas nuevas
│       │   ├── code-to-design/
│       │   ├── extract-design-md/
│       │   ├── extract-static-html/
│       │   ├── generate-design/
│       │   ├── manage-design-system/
│       │   └── upload-to-stitch/
│       ├── stitch-react-components/     ← Stitch → Next.js + Tailwind
│       └── stitch-utilities/             ← tokens de diseño → DESIGN.md
│           ├── design-md/
│           ├── enhance-prompt/
│           ├── stitch-loop/
│           └── taste-design/
│
├── app/
│   ├── layout.tsx
│   ├── page.tsx
│   ├── globals.css
│   ├── favicon.ico
│   ├── api/                       ⏳ aún no existe — dominio Backend (P2)
│   └── (rutas)/                   ⏳ aún no existe — dominio Frontend (P1)
├── components/                    ⏳ aún no existe — P1
├── lib/                           ⏳ aún no existe — clientes (claude.ts, supabase.ts) — P2
│
├── tests/                         ⏳ aún no existe — Jest, se crea en Sprint 2
│
├── public/
├── next.config.ts
├── tsconfig.json
├── package.json
└── eslint.config.mjs
```

`api/`, `(rutas)/`, `components/`, `lib/`, `tests/` no se crean vacíos — aparecen solos cuando empiecen a codear en Sprint 1/2.

---

## 4. Checklist — Hito 1 (límite 11:30 AM)

- [ ] `README.md` — completar nombre, descripción, problema, roles
- [ ] `docs/architecture.md` — agregar módulos específicos del MVP al diagrama
- [ ] `docs/mvp-scope.md` — llenar las 5 secciones con la idea filtrada
- [ ] ADR adicional si el reto obliga a una decisión nueva (DB, librería, etc.)
- [ ] Commit + push + Release: **"Prototipo de arquitectura - [Nombre]"**

```bash
git add . && git commit -m "docs: arquitectura y especificacion del MVP (Sprint 0)"
git push origin main
git tag -a v0.1-arquitectura -m "Prototipo de arquitectura"
git push origin v0.1-arquitectura
gh release create v0.1-arquitectura --title "Prototipo de arquitectura - [Nombre]" --notes "Arquitectura inicial."
```

## 5. Checklist — Hito 2 (límite 18:00)

- [ ] README actualizado al estado final
- [ ] ADRs de decisiones tomadas en Sprint 1/2
- [ ] URL pública verificada en vivo
- [ ] Tests Jest: happy path + 1 caso de error de la función más crítica
- [ ] Release: **"Entrega final - [Nombre]"**

---

## 6. Lo que falta llenar en cada doc (todo lo demás ya está)

| Archivo | Pendiente |
|---|---|
| `docs/mvp-scope.md` | Visión, usuario, problema, in/out of scope, wow moment — 100% depende del reto |
| `docs/architecture.md` | Reemplazar nombres genéricos del diagrama por los módulos reales del MVP |
| `README.md` | Nombre del proyecto, descripción de 3 líneas, problemática, nombres del equipo |
| `prompts/sprint0v00.md` | Pegar los prompts clave que lleven a una decisión (para el Q&A de jueces) |
| `CLAUDE.md` | Agregar nombre del proyecto y módulos cuando se definan (sección comentada al final) |

Cuando tengan el reto, pégamelo aquí y llenamos `mvp-scope.md` + el diagrama + el README juntos en minutos.

---

## 7. Flujo de Git

- `main` protegido. Ramas: `feat/frontend`, `feat/backend`, `feat/ai-prompts`
- Una persona mergea (decídanlo antes del kickoff)
- Commits frecuentes (cada 30-45 min) con mensaje claro — los jueces revisan el historial

```bash
git checkout -b feat/frontend
git commit -m "feat: estructura base de componentes"
git push origin feat/frontend
```

---

## 8. Skills instaladas — qué hace cada una y cuándo se usa

Ya están copiadas las carpetas completas (nunca solo el `SKILL.md` suelto, porque varias referencian scripts/ejemplos en la misma carpeta).

### Ponytail
| Skill | Uso |
|---|---|
| `skills/ponytail/ponytail/` | Activo siempre — evita sobreingeniería en cada feature |
| `skills/ponytail/ponytail-review/` | Correr una vez, justo antes del feature freeze (17:30), para detectar qué cortar |

### Stitch (vía MCP en Antigravity)
| Skill | Uso |
|---|---|
| `skills/stitch/stitch-design/` | Generar pantallas nuevas desde una descripción en lenguaje natural |
| `skills/stitch/stitch-react-components/` | Convertir un diseño de Stitch a componentes Next.js + Tailwind |
| `skills/stitch/stitch-utilities/` | Extraer tokens de diseño (colores, tipografía) a `docs/design/DESIGN.md` |

**Setup de Stitch MCP (hacerlo antes del kickoff):**
1. stitch.withgoogle.com → perfil → Stitch Settings → crear API key
2. Antigravity → panel del agente → "⋯" → MCP Servers → buscar "Stitch" → instalar → pegar la API key

**Uso durante el día:** P1 describe la pantalla en Stitch ("dashboard minimalista, modo oscuro") → en Antigravity: *"Usa el Stitch MCP para traer el diseño, genera DESIGN.md, y conviértelo a componentes respetando mi codebase"*. El servidor está en beta — si falla, fallback de siempre: Tailwind a mano.

Todo esto ya está referenciado en `CLAUDE.md` para que el agente sepa cuándo usar cada una sin que se lo repitan en cada prompt.

---

## 9. Tips finales

- `.gitignore` limpio desde el commit 1: `node_modules`, `.next`, `.env*`, `*.db`, `__pycache__`
- `AGENTS.md` solo redirige a `CLAUDE.md` — no mantener dos fuentes de verdad en paralelo
- El test de Jest se escribe durante Sprint 2, no a las 17:25
- `prompts/` los ayuda a responder el Q&A de los jueces sobre cualquier decisión técnica
- `estructura.md` (esta guía) puede quedarse en el repo como referencia, no afecta la evaluación pero ayuda a que los 3 no se pierdan