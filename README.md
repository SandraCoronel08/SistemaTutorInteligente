# Sistema Tutor Inteligente — AED I

Tutor conversacional con IA para la materia **Algoritmos y Estructuras de Datos I**. Responde a partir del material de la cátedra, guarda el historial de cada estudiante y rechaza consultas fuera de la materia.

Trabajo Final de Grado de Ingeniería Informática, Universidad Nacional de Itapúa (Paraguay), 2026.

**Estado:** prototipo académico. Se ejecuta en local con las instrucciones de abajo.

## El problema

Un chatbot genérico responde cualquier cosa, con la notación de cualquier libro. Un estudiante de AED I necesita explicaciones alineadas con el programa de su materia, en español y con ejercicios resueltos paso a paso. Este sistema busca primero en el material curado de la materia y recién después le pide la respuesta al modelo.

## Arquitectura

```mermaid
flowchart LR
  E[Estudiante] --> F[Frontend<br/>React + Vite]
  F -->|login| A[Supabase Auth]
  F -->|Bearer token| B[Backend<br/>Express + TypeScript]
  B -->|valida token| A
  B -->|1. busca contexto| K[(PostgreSQL<br/>27 temas · 52 materiales)]
  B -->|2. prompt + contexto + historial| O[OpenRouter<br/>LLM]
  B -->|3. guarda mensajes| H[(PostgreSQL<br/>sesiones y mensajes, con RLS)]
```

## Stack

| Capa | Tecnologías |
| --- | --- |
| Frontend | React 18, TypeScript, Vite, React Router |
| Backend | Node.js, Express, TypeScript |
| Datos y autenticación | PostgreSQL y Auth de Supabase, Row Level Security, Google OAuth |
| IA | OpenRouter (`openai/gpt-5.6-luna` por defecto, configurable) |

## Decisiones técnicas

- **Recuperación léxica, sin embeddings.** La búsqueda combina coincidencias de texto en temas y materiales con palabras clave curadas por tema. Con 52 materiales es simple, barata y fácil de depurar. El límite es que no entiende sinónimos que no estén en las palabras clave; el siguiente paso sería `pgvector`.
- **Siglas cortas como caso especial.** Los términos de menos de 4 letras se descartan por ruido, salvo una lista propia de la materia (AVL, BST, TDA, LIFO, FIFO).
- **El modelo solo se llama desde el backend.** La clave de OpenRouter nunca llega al navegador.
- **Contexto acotado.** El prompt limita el historial a 4.000 caracteres y el material recuperado a 18.000.
- **Modelo elegido con evaluación propia,** no por popularidad (ver abajo).

## Evaluación de modelos

[`evals/model-comparison`](evals/model-comparison) compara modelos en condiciones iguales: 7 casos congelados × 3 modelos × 3 corridas = 63 respuestas. Cada registro guarda latencia, tokens y errores, además de un hash del prompt y del contexto que permite comprobar que todos recibieron la misma entrada.

Modelos comparados: `openai/gpt-5.6-luna` (elegido), `anthropic/claude-sonnet-5` y `google/gemini-3.8-flash`.

## Cómo correrlo

Requisitos: Node.js 22, pnpm, un proyecto de Supabase y una clave de OpenRouter.

1. En el SQL Editor de Supabase, ejecutá en este orden: `database/schema.sql`, `database/rls-policies.sql`, `database/seed-topics.sql` y `database/profile-and-error-reports.sql`.
2. Copiá `backend/.env.example` a `backend/.env` y `frontend/.env.example` a `frontend/.env`, y completá los valores.
3. Levantá cada parte en una terminal:

```bash
cd backend && pnpm install && pnpm run dev     # http://localhost:3001
cd frontend && pnpm install && pnpm run dev    # http://localhost:5173
```

## Seguridad

- Token de Supabase validado en las rutas protegidas.
- Row Level Security para aislar sesiones y mensajes por usuario.
- Límite de 20 solicitudes por minuto en el chat y mensajes de hasta 4.000 caracteres.
- CORS restringido y errores sin stack trace hacia el cliente.

## Pruebas

CI ejecuta verificación de tipos y build de backend y frontend. Las pruebas funcionales y de seguridad son manuales y están documentadas en [`docs/`](docs). Todavía no hay tests automatizados.

## Limitaciones

- El límite de solicitudes vive en memoria: no sirve para varias instancias.
- No corrige código ni reemplaza la evaluación docente.
- Las respuestas pueden contener errores y requieren criterio del estudiante.
