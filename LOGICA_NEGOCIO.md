# Lógica de negocio — Plataforma Simplifiko

**Fuente:** RECOPILACION.md
**Fecha:** 2026-04-07
**Generado por:** Motor Inicio Proyecto (OpenClaw)

---

## Resumen ejecutivo

Plataforma Simplifiko es la web oficial de la empresa, diseñada para ser un referente en el mercado de desarrollo web + automatización para pymes y autónomos. La plataforma integra: (1) Landing page de alto valor con embudo de lead optimizado para conversión, (2) Chatbot multicanales (web + WhatsApp) con atención 24/7 mediante IA, y (3) Sistema de gestión de citas con recordatorios automáticos. El objetivo es posicionar a Simplifiko como líder del sector, atrayendo clientes mediante una experiencia digital premium que refleje un valor mínimo de 3.000€.

## Objetivos medibles

1. **Conversión de leads:** 15% tasa de conversión visitante → lead en los primeros 3 meses
2. **Atención 24/7:** Chatbot capaz de resolver 80% de consultas frecuentes sin intervención humana
3. **Agenda automatizada:** Reducción del 70% en tiempo de gestión de citas para el equipo interno
4. **Posicionamiento SEO:** Top 3 resultados búsqueda "desarrollo web automatización pymes" en 6 meses
5. **Retorno inversión:** Primer cliente pagando proyecto completo (1.500€-3.500€) en 30 días desde lanzamiento

## Arquitectura propuesta

- **Frontend:** React + TypeScript + Framer Motion (animaciones premium)
- **Animaciones:** Nivel profesional (500-1500€ valor) - Scroll-triggered, hover effects, micro-interacciones
- **Referencias:** Awwwards/CSS Design Awards para inspiración premium
- **Backend:** Node.js + Express (ligero, escalable, buen ecosistema para integraciones)
- **Base de datos:** PostgreSQL (relacional, robusto para datos de clientes y citas)
- **Hosting:** Vercel (frontend) + Railway/Heroku (backend) + Supabase (PostgreSQL)
- **Dominio:** simplifiko.es (ya adquirido)
- **Chatbot IA:** Integración con OpenAI/DeepSeek API (ya disponibles) + WhatsApp Business API (evaluar)
- **Sistema citas:** Calendly-like custom + integración Google Calendar API

## Departamentos (Pipeline de Ejecución)

El VPS orquestará la fábrica siguiendo esta cadena. Un departamento no recibe tareas hasta que el anterior ha entregado su output aprobado.

| ID | Departamento | Output Crítico (Bloqueante) | Input Requerido | Contexto / Modelo |
|----|--------------|-----------------------------|-----------------|-------------------|
| D1 | **Arquitectura & Setup** | `architecture.md` + `package.json` iniciales | `RECOPILACION.md` | Arquitecto Software |
| D2 | **Diseño UI/UX** | Figma/design system + componentes React | Output D1 + `RECOPILACION.md` | Diseñador UI/UX |
| D3 | **Frontend Landing** | Landing page funcional (React) | Output D2 | Frontend React |
| D4 | **Backend API** | API REST funcional (Node.js) | Output D1 | Backend Engineer |
| D5 | **Chatbot IA** | Integración OpenAI/Claude + WhatsApp API | Output D4 | Especialista IA |
| D6 | **Sistema Citas** | Módulo gestión citas + recordatorios | Output D4 | Fullstack |
| D7 | **Integración & Testing** | Plataforma completa funcionando | Output D3 + D5 + D6 | QA/DevOps |
| D8 | **Despliegue & SEO** | Producción live + SEO básico | Output D7 | DevOps |

## Dependencias

- **D1 → D2, D3, D4:** Arquitectura debe estar aprobada antes de empezar desarrollo
- **D4 → D5, D6:** Backend API debe estar funcionando antes de integrar chatbot y citas
- **Cliente (Simplifiko):** Debe aprobar diseño UI/UX (D2) antes de desarrollo frontend (D3)
- **APIs externas:** Necesitamos credenciales para WhatsApp Business API, Google Calendar API

## Riesgos identificados

| Riesgo | Probabilidad | Impacto | Mitigación |
|--------|-------------|---------|------------|
| **WhatsApp Business API rechazada** | Media | Alto | Plan B: Chatbot solo web + email, WhatsApp como futuro |
| **Coste APIs IA elevado** | Alta | Medio | Usar modelos locales (Ollama) para desarrollo, API premium solo producción |
| **Complejidad sistema citas** | Media | Medio | MVP simple (formulario contacto), versión avanzada en fase 2 |
| **SEO lento en posicionamiento** | Alta | Medio | Contenido optimizado desde día 1 + backlinks estratégicos |
| **Presupuesto agotado antes MVP** | Baja | Alto | Desarrollo por fases mínimas viables, priorizar embudo de lead |

## Criterios de aceptación finales

- [ ] Landing page carga en < 3 segundos, diseño responsive, pasa Core Web Vitals
- [ ] Formulario de contacto funciona, envía emails, almacena leads en base de datos
- [ ] Chatbot web responde preguntas frecuentes en < 2 segundos
- [ ] Sistema de solicitud de citas básico funciona (formulario → email confirmación)
- [ ] Sitio desplegado en producción con dominio simplifiko.es (o subdominio)
- [ ] Panel admin básico para ver leads y solicitudes de contacto
- [ ] Documentación técnica completa para mantenimiento futuro