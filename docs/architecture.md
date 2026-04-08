# Arquitectura Plataforma Simplifiko

**Fecha:** 2026-04-08  
**Responsable:** Kronos (Claude Code 2.1.92)  
**Estado:** ✅ D1 - Arquitectura & Setup

---

## 🏗️ Visión General

### **Objetivo**
Crear una plataforma web premium para Simplifiko que combine:
1. Landing page de alta conversión
2. Embudo de lead optimizado
3. Chatbot IA multicanales
4. Sistema de citas integrado

### **Stack Tecnológico**
- **Frontend:** React 18 + TypeScript + Vite
- **Estilos:** Tailwind CSS + Framer Motion
- **Backend:** Node.js + Express + TypeScript
- **Base de datos:** PostgreSQL (Supabase)
- **Hosting:** Vercel (frontend) + Railway (backend)

---

## 📐 Arquitectura de Sistema

### **Diagrama de Componentes**
```
┌─────────────────────────────────────────────────────────────┐
│                    Cliente (Browser)                         │
└──────────────────────────┬──────────────────────────────────┘
                           │ HTTPS
┌──────────────────────────▼──────────────────────────────────┐
│                    Vercel (Frontend)                        │
│  ┌──────────────────────────────────────────────────────┐  │
│  │ React App (SPA)                                      │  │
│  │  • Landing Page                                      │  │
│  │  • Chatbot UI                                        │  │
│  │  • Sistema de Citas                                  │  │
│  │  • Formularios                                       │  │
│  └──────────────────────────────────────────────────────┘  │
└──────────────────────────┬──────────────────────────────────┘
                           │ API Calls
┌──────────────────────────▼──────────────────────────────────┐
│                   Railway (Backend)                         │
│  ┌──────────────────────────────────────────────────────┐  │
│  │ Express API                                          │  │
│  │  • /api/leads (POST)                                 │  │
│  │  • /api/chat (POST)                                  │  │
│  │  • /api/appointments (POST, GET)                     │  │
│  │  • /api/admin/* (JWT protected)                      │  │
│  └──────────────────────────────────────────────────────┘  │
└──────────────────────────┬──────────────────────────────────┘
                           │ Database Connection
┌──────────────────────────▼──────────────────────────────────┐
│                  Supabase (PostgreSQL)                      │
│  ┌──────────────────────────────────────────────────────┐  │
│  │ Tables:                                              │  │
│  │  • leads                                             │  │
│  │  • chat_sessions                                     │  │
│  │  • appointments                                      │  │
│  │  • users (admin)                                     │  │
│  └──────────────────────────────────────────────────────┘  │
└──────────────────────────┬──────────────────────────────────┘
                           │ External APIs
     ┌────────────┬──────────────┬─────────────┐
     │            │              │             │
┌────▼───┐  ┌────▼────┐  ┌──────▼────┐  ┌────▼────┐
│OpenAI/ │  │Google   │  │Resend     │  │Twilio   │
│DeepSeek│  │Calendar │  │(Email)    │  │(SMS)    │
└────────┘  └─────────┘  └───────────┘  └─────────┘
```

---

## 🗂️ Estructura de Proyecto

### **Monorepo Organización**
```
plataforma-simplifiko/
├── frontend/                    # Aplicación React
│   ├── src/
│   │   ├── components/         # Componentes React
│   │   │   ├── layout/        # Header, Footer, Layout
│   │   │   ├── sections/      # Hero, Services, Contact
│   │   │   ├── ui/            # Buttons, Cards, Forms
│   │   │   └── animations/    # Componentes animados
│   │   ├── pages/             # Páginas principales
│   │   ├── hooks/             # Custom hooks
│   │   ├── utils/             # Funciones helper
│   │   └── styles/            # Tailwind config
│   ├── public/                # Assets estáticos
│   └── package.json
├── backend/                    # API Node.js
│   ├── src/
│   │   ├── api/              # Rutas API REST
│   │   ├── services/         # Lógica de negocio
│   │   ├── models/           # Modelos DB
│   │   ├── middleware/       # Auth, validation
│   │   └── utils/            # Helpers
│   ├── prisma/               # ORM schema/migrations
│   └── package.json
├── shared/                    # Código compartido
├── docker/                    # Config Docker
├── docs/                     # Documentación
└── .env.example              # Variables de entorno
```

---

## 🔧 Configuración Técnica

### **Frontend (React + Vite)**
```json
{
  "react": "^18.2.0",
  "typescript": "^5.0.0",
  "vite": "^5.0.0",
  "tailwindcss": "^3.3.0",
  "framer-motion": "^10.0.0",
  "axios": "^1.6.0",
  "react-hook-form": "^7.0.0",
  "date-fns": "^2.30.0"
}
```

### **Backend (Node.js + Express)**
```json
{
  "express": "^4.18.0",
  "typescript": "^5.0.0",
  "prisma": "^5.0.0",
  "jsonwebtoken": "^9.0.0",
  "bcrypt": "^5.1.0",
  "cors": "^2.8.5",
  "dotenv": "^16.0.0",
  "openai": "^4.0.0",
  "googleapis": "^120.0.0",
  "resend": "^2.0.0"
}
```

### **Base de Datos (PostgreSQL)**
```sql
-- Schema inicial
CREATE TABLE leads (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(100) NOT NULL,
  email VARCHAR(255) NOT NULL UNIQUE,
  phone VARCHAR(20),
  company VARCHAR(100),
  message TEXT,
  source VARCHAR(50) DEFAULT 'website',
  created_at TIMESTAMP DEFAULT NOW()
);

CREATE TABLE appointments (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  lead_id UUID REFERENCES leads(id),
  date TIMESTAMP NOT NULL,
  duration_minutes INTEGER DEFAULT 30,
  status VARCHAR(20) DEFAULT 'pending',
  google_calendar_event_id VARCHAR(255),
  created_at TIMESTAMP DEFAULT NOW()
);
```

---

## 🔐 Seguridad

### **Autenticación & Autorización**
1. **JWT para panel admin:** Tokens con expiración 24h
2. **Rate limiting:** 100 requests/min por IP
3. **CORS:** Configurado solo para dominios permitidos
4. **Helmet:** Headers de seguridad HTTP
5. **Input validation:** Zod para validación de schemas

### **Protección de Datos**
1. **Encriptación:** bcrypt para contraseñas
2. **PII:** Datos sensibles encriptados en DB
3. **GDPR:** Consentimiento explícito para leads
4. **Logs:** Sin datos sensibles en logs

---

## 📡 Integraciones Externas

### **1. Chatbot IA (OpenAI/DeepSeek)**
- **Endpoint:** `POST /api/chat`
- **Streaming:** Respuestas en tiempo real
- **Context:** Historial de conversación
- **Fallback:** Respuestas predefinidas si API falla

### **2. Google Calendar API**
- **OAuth 2.0:** Autenticación service account
- **Sincronización:** Citas → Google Calendar
- **Recordatorios:** Email + SMS 24h antes

### **3. Email Service (Resend)**
- **Templates:** HTML responsive
- **Triggers:** Lead recibido, cita confirmada
- **Tracking:** Opens y clicks

### **4. WhatsApp Business API (Fase 2)**
- **Webhooks:** Recepción de mensajes
- **Templates:** Mensajes preaprobados
- **Media:** Soporte para imágenes/PDFs

---

## 🚀 Despliegue

### **Entornos**
1. **Development:** Local con hot reload
2. **Staging:** Preview en Vercel + Railway
3. **Production:** simplifiko.es

### **CI/CD Pipeline**
```
Push to main → 
  Lint & Test → 
    Build Frontend → 
      Deploy to Vercel →
        Build Backend →
          Deploy to Railway →
            Run DB Migrations
```

### **Monitoring**
1. **Vercel Analytics:** Performance frontend
2. **Railway Metrics:** Uptime backend
3. **Supabase Dashboard:** Queries DB
4. **Sentry:** Error tracking

---

## 📊 Performance Targets

### **Frontend**
- **Lighthouse Score:** > 90
- **First Contentful Paint:** < 1.5s
- **Time to Interactive:** < 3s
- **Bundle Size:** < 500KB gzipped

### **Backend**
- **API Response Time:** < 200ms (p95)
- **Uptime:** 99.9%
- **Concurrent Users:** 1000+
- **Database Queries:** < 50ms

---

## 🔄 Flujos de Datos

### **1. Lead Capture**
```
Usuario → Formulario → Validación → POST /api/leads → 
  DB Insert → Email de confirmación → 
    Admin notification → CRM sync (future)
```

### **2. Chatbot Conversation**
```
Usuario pregunta → POST /api/chat → 
  OpenAI API call → Streaming response → 
    Save to chat_history → Analytics
```

### **3. Appointment Booking**
```
Usuario selecciona fecha → Validación disponibilidad → 
  POST /api/appointments → Google Calendar create → 
    Email/SMS confirmation → Reminder scheduling
```

---

## 🧪 Testing Strategy

### **Frontend**
- **Unit Tests:** Jest + React Testing Library
- **Component Tests:** Storybook + Chromatic
- **E2E Tests:** Playwright
- **Visual Regression:** Percy

### **Backend**
- **Unit Tests:** Jest
- **Integration Tests:** Supertest
- **API Tests:** Postman/Newman
- **Load Tests:** k6

---

## 📈 Escalabilidad

### **Horizontal Scaling**
1. **Frontend:** CDN global (Vercel Edge)
2. **Backend:** Multiple Railway instances
3. **Database:** Supabase read replicas
4. **Cache:** Redis (future)

### **Vertical Optimization**
1. **Code splitting:** React.lazy()
2. **Image optimization:** Next-gen formats
3. **API caching:** Redis/memcached
4. **Database indexing:** Query optimization

---

## 🔍 Decisiones Arquitectónicas

### **1. Monorepo vs Multi-repo**
**Decisión:** Monorepo  
**Razón:** Mejor coordinación frontend/backend, shared code, deployment sincronizado

### **2. SSR vs SPA**
**Decisión:** SPA (Single Page Application)  
**Razón:** Mejor UX para aplicación interactiva, más fácil implementar animaciones complejas

### **3. REST vs GraphQL**
**Decisión:** REST  
**Razón:** Simplicidad, mejor soporte para caching, suficiente para necesidades actuales

### **4. Prisma vs TypeORM**
**Decisión:** Prisma  
**Razón:** Type safety superior, mejor developer experience, migrations robustas

### **5. Vercel vs Netlify**
**Decisión:** Vercel  
**Razón:** Mejor integración con Next.js (future), Edge Functions, Analytics integrado

---

## 🚧 Roadmap Técnico

### **Fase 1 (MVP - 30 días)**
- [x] D1: Arquitectura & Setup
- [ ] D2: Diseño UI/UX
- [ ] D3: Frontend Landing
- [ ] D4: Backend API
- [ ] D5: Chatbot IA
- [ ] D6: Sistema Citas
- [ ] D7: Integración & Testing
- [ ] D8: Despliegue & SEO

### **Fase 2 (Post-MVP)**
- WhatsApp Business API integration
- Panel admin avanzado
- Analytics dashboard
- Mobile app (React Native)
- Multi-language support

---

## 📝 Notas de Implementación

### **Configuración Inicial**
1. Clonar repositorio
2. `npm install` en frontend/ y backend/
3. Configurar `.env` con variables
4. `npx prisma migrate dev`
5. `npm run dev` en ambos

### **Variables de Entorno Críticas**
```env
# Frontend
VITE_API_URL=https://api.simplifiko.es

# Backend
DATABASE_URL=postgresql://...
OPENAI_API_KEY=sk-...
GOOGLE_CALENDAR_CREDENTIALS={...}
RESEND_API_KEY=re_...
JWT_SECRET=...
```

---

## ✅ Checklist D1 - Arquitectura

- [x] Crear repositorio GitHub
- [x] Definir estructura de proyecto
- [x] Documentar arquitectura
- [x] Configurar monorepo básico
- [x] Definir stack tecnológico
- [x] Planificar integraciones
- [x] Establecer métricas de performance
- [x] Documentar decisiones arquitectónicas

---

**Próximo paso:** D2 - Diseño UI/UX (Checkpoint humano para aprobación)