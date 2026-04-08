# Especificaciones Técnicas — Plataforma Simplifiko

**Destino:** Kronos (Claude Code 2.1.92)
**Origen:** OpenClaw (PC-1) - Motor Inicio Proyecto
**Fecha:** 2026-04-07
**Estado:** ✅ FASE 1 y 2 COMPLETADAS

---

## 📋 RESUMEN EJECUTIVO PARA KLAUDE

**Proyecto:** Plataforma Simplifiko (web oficial)
**Objetivo:** Landing page premium + embudo de lead + chatbot multicanales + sistema de citas
**Valor objetivo:** 3.000€+ (sensación premium para atraer clientes pymes)
**Timeline:** Sin prisa pero sin pausa - desarrollo iterativo
**Presupuesto:** Ajustado pero inteligente - gastar donde aporte valor real

**COMPLEJIDAD:** **ALTA** (integración múltiple, diseño premium, animaciones avanzadas)
**MODELO RECOMENDADO:** **Claude Opus** (para arquitectura compleja + revisión PRISM)

---

## 🏗️ ARQUITECTURA TÉCNICA

### **Stack Tecnológico**
- **Frontend:** React 18 + TypeScript + Vite
- **Estilos:** Tailwind CSS + Framer Motion (animaciones)
- **Backend:** Node.js + Express + TypeScript
- **Base de datos:** PostgreSQL (Supabase)
- **Hosting:** Vercel (frontend) + Railway (backend) + Supabase (DB)
- **Dominio:** simplifiko.es (ya adquirido)

### **Integraciones Externas**
1. **Chatbot IA:** OpenAI/DeepSeek API (ya disponibles)
2. **WhatsApp Business API:** Evaluar (plan B: chatbot solo web)
3. **Google Calendar API:** Para sistema de citas
4. **Email/SMS:** Resend + Twilio (recordatorios)
5. **Analytics:** Plausible/Google Analytics 4

### **Animaciones (Nivel Premium)**
- **Librería:** Framer Motion (React)
- **Nivel:** Profesional (500-1500€ valor percibido)
- **Tipos:** Scroll-triggered, hover effects, micro-interacciones
- **Referencias:** Awwwards / CSS Design Awards winners

---

## 📁 ESTRUCTURA DE PROYECTO

```
plataforma-simplifiko/
├── frontend/
│   ├── src/
│   │   ├── components/     # Componentes React reutilizables
│   │   │   ├── layout/     # Header, Footer, Layout
│   │   │   ├── sections/   # Hero, Services, Contact, etc.
│   │   │   ├── ui/         # Buttons, Cards, Forms
│   │   │   └── animations/ # Componentes animados específicos
│   │   ├── pages/          # Páginas principales
│   │   ├── hooks/          # Custom hooks
│   │   ├── utils/          # Funciones helper
│   │   └── styles/         # Tailwind config, global styles
│   ├── public/             # Assets estáticos
│   └── package.json
├── backend/
│   ├── src/
│   │   ├── api/            # Rutas API REST
│   │   ├── services/       # Lógica de negocio
│   │   ├── models/         # Modelos DB
│   │   ├── middleware/     # Auth, validation, etc.
│   │   └── utils/          # Helpers
│   ├── prisma/             # ORM schema/migrations
│   └── package.json
├── shared/                 # Código compartido front/back
├── docker/                 # Config Docker (opcional)
├── docs/                   # Documentación
└── .env.example            # Variables de entorno
```

---

## 🎯 CRITERIOS DE ACEPTACIÓN (MVP)

### **Frontend - Landing Page**
- [ ] **Hero Section:** Animación de entrada typewriter + CTA claro
- [ ] **Servicios:** 3 tarjetas con hover effects + scroll animations
- [ ] **Embudo de Lead:** Formulario funcional con validación visual
- [ ] **Diseño:** Responsive (mobile/tablet/desktop) + accesibilidad AA
- [ ] **Performance:** Core Web Vitals > 90, carga < 3s
- [ ] **SEO:** Meta tags, sitemap, robots.txt, OG tags

### **Backend - API**
- [ ] **API REST:** Endpoints para leads, citas, chatbot
- [ ] **Base de datos:** Schema PostgreSQL con migrations
- [ ] **Autenticación:** JWT básico para panel admin
- [ ] **Email:** Envío automático al recibir lead
- [ ] **Chatbot:** Integración básica con OpenAI/DeepSeek

### **Integraciones**
- [ ] **Formulario → DB → Email:** Pipeline completo funcional
- [ ] **Chatbot web:** Respuestas básicas a preguntas frecuentes
- [ ] **Sistema citas básico:** Formulario → email confirmación
- [ ] **Panel admin:** Ver leads y solicitudes (CRUD básico)

### **Despliegue**
- [ ] **Producción:** Frontend en Vercel, Backend en Railway
- [ ] **Dominio:** simplifiko.es apuntando correctamente
- [ ] **SSL:** HTTPS automático
- [ ] **Monitoring:** Logs básicos + error tracking

---

## 🔄 PIPELINE DE EJECUCIÓN (8 Departamentos)

**Kronos debe orquestar esta cadena secuencial:**

### **D1: Arquitectura & Setup (Día 1-2)**
- **Output:** `architecture.md` + repositorio inicial
- **Tasks:** 
  - Crear monorepo con frontend/backend
  - Configurar TypeScript, ESLint, Prettier
  - Setup básico de Tailwind + Framer Motion
  - Docker config (opcional)

### **D2: Diseño UI/UX (Día 3-5)**
- **Output:** Figma/design system + componentes base
- **Tasks:**
  - Design system (colors, typography, spacing)
  - Component library en Storybook (opcional)
  - Layout principal (Header, Footer, Grid)
  - Animaciones definidas por sección

### **D3: Frontend Landing (Día 6-10)**
- **Output:** Landing page funcional (React)
- **Tasks:**
  - Hero section con animaciones
  - Services section con cards
  - Contact form con validación
  - Responsive design completo

### **D4: Backend API (Día 11-15)**
- **Output:** API REST funcional (Node.js)
- **Tasks:**
  - Setup Express + TypeScript
  - PostgreSQL schema + Prisma
  - API endpoints (leads, contact)
  - Email service integration

### **D5: Chatbot IA (Día 16-20)**
- **Output:** Integración OpenAI/DeepSeek
- **Tasks:**
  - Chatbot UI component
  - API integration con streaming
  - Prompt engineering para FAQs
  - Fallback a respuestas predefinidas

### **D6: Sistema Citas (Día 21-25)**
- **Output:** Módulo gestión citas
- **Tasks:**
  - Calendar picker UI
  - Google Calendar API integration
  - Email/SMS reminders
  - Admin panel para ver citas

### **D7: Integración & Testing (Día 26-28)**
- **Output:** Plataforma completa funcionando
- **Tasks:**
  - Integrar todos los módulos
  - Testing E2E (Cypress/Playwright)
  - Performance optimization
  - Security audit básica

### **D8: Despliegue & SEO (Día 29-30)**
- **Output:** Producción live + SEO
- **Tasks:**
  - Deploy a Vercel + Railway
  - Configurar dominio + SSL
  - SEO optimization
  - Analytics setup

---

## ⚠️ RIESGOS Y MITIGACIÓN

| Riesgo | Probabilidad | Impacto | Mitigación |
|--------|-------------|---------|------------|
| **WhatsApp API rechazada** | Media | Alto | MVP sin WhatsApp, solo chatbot web |
| **Coste APIs IA elevado** | Alta | Medio | Usar DeepSeek (más barato) + caching |
| **Complejidad animaciones** | Media | Medio | Priorizar animaciones esenciales primero |
| **SEO lento** | Alta | Medio | Contenido optimizado + backlinks desde día 1 |
| **Integración Google Calendar** | Media | Medio | Formulario simple primero, integración después |

---

## 📊 MÉTRICAS DE ÉXITO

### **Técnicas:**
- **Performance:** Lighthouse score > 90
- **SEO:** Indexación en Google en 7 días
- **Uptime:** 99.9% primer mes
- **Load time:** < 3s en 3G

### **Business:**
- **Conversión:** 15% visitante → lead (primer mes)
- **Leads:** 50 leads/mes objetivo
- **Clientes:** 1 cliente pagando (1.500€-3.500€) en 30 días
- **ROI:** Recuperar inversión desarrollo en 60 días

---

## 🧠 CONTEXTO PARA CLAUDE CODE

### **Por qué este proyecto es COMPLEJO (ALTA):**
1. **Integración múltiple:** 3+ APIs externas (IA, Calendar, Email)
2. **Diseño premium:** Animaciones avanzadas + UX cuidadosa
3. **Arquitectura fullstack:** Frontend + Backend + DB + DevOps
4. **Business critical:** Web es imagen principal de Simplifiko

### **Recomendaciones específicas para Claude:**
- **Usar Opus** para arquitectura y decisiones complejas
- **Revisión PRISM obligatoria** en cada departamento
- **Testing desde día 1** (no dejar para el final)
- **Documentar decisiones** en `/docs/decisions/`
- **Commits atomicos** con mensajes claros

### **Puntos de atención especial:**
- **Animaciones:** No sobrecargar, priorizar performance
- **Chatbot:** Prompt engineering crítico para respuestas útiles
- **Formularios:** UX perfecta, mínimo friction
- **Mobile:** Diseño mobile-first, 40% tráfico será móvil

---

## 📎 DOCUMENTOS ADJUNTOS

1. **`RECOPILACION.md`** - Requerimientos comerciales completos
2. **`LOGICA_NEGOCIO.md`** - Arquitectura técnica + pipeline
3. **`INVESTIGACION_ANIMACIONES.md`** - Referencias diseño premium

---

## 🚀 INSTRUCCIONES FINALES PARA KLAUDE

**Kronos, tu tarea es:**

1. **Crear repositorio** en GitHub/GitLab con la estructura anterior
2. **Ejecutar pipeline** de 8 departamentos secuencialmente
3. **Usar Claude Opus** para decisiones arquitectónicas
4. **Aplicar PRISM** después de cada departamento
5. **Mantener comunicación** con OpenClaw (PC-1) para aprobaciones
6. **Entregar MVP funcional** en 30 días máximo

**Checkpoints de aprobación humana:**
- ✅ Después de D2 (Diseño UI/UX) - Pumba debe aprobar diseño
- ✅ Después de D3 (Frontend Landing) - Revisión visual completa
- ✅ Después de D7 (Integración) - Testing de usuario final
- ✅ Después de D8 (Despliegue) - Aprobación final producción

---

**FIRMADO:** 
- **OpenClaw (PC-1)** - Motor Inicio Proyecto
- **Aprobado por:** Pumba (CEO Simplifiko)
- **Fecha:** 2026-04-07

**ESTADO:** ✅ LISTO PARA EJECUCIÓN