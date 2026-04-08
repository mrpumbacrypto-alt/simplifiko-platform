# Plataforma Simplifiko

![Simplifiko Logo](https://img.shields.io/badge/Simplifiko-Platform-blue)
![Version](https://img.shields.io/badge/version-0.1.0-green)
![License](https://img.shields.io/badge/license-MIT-blue)
![Status](https://img.shields.io/badge/status-active-brightgreen)

Plataforma web premium para automatización de negocios con IA. Incluye landing page de alta conversión, chatbot multicanales, sistema de citas y embudo de leads.

## 🚀 Características Principales

- **Landing Page Premium**: Diseño moderno con animaciones avanzadas (Framer Motion)
- **Chatbot IA**: Integración con OpenAI/DeepSeek para respuestas inteligentes
- **Sistema de Citas**: Integración con Google Calendar y recordatorios automáticos
- **Embudo de Leads**: Formularios optimizados con validación y seguimiento
- **Panel Admin**: Gestión de leads, citas y configuraciones
- **Multiplataforma**: Responsive design para todos los dispositivos

## 🏗️ Arquitectura

### Stack Tecnológico
- **Frontend**: React 18 + TypeScript + Vite + Tailwind CSS + Framer Motion
- **Backend**: Node.js + Express + TypeScript + Prisma
- **Base de Datos**: PostgreSQL (Supabase)
- **Hosting**: Vercel (Frontend) + Railway (Backend)
- **Dominio**: simplifiko.es

### Integraciones
- OpenAI/DeepSeek API (Chatbot IA)
- Google Calendar API (Sistema de citas)
- Resend (Email automático)
- Twilio (SMS recordatorios)
- WhatsApp Business API (Fase 2)

## 📁 Estructura del Proyecto

```
plataforma-simplifiko/
├── frontend/                    # Aplicación React
│   ├── src/
│   │   ├── components/         # Componentes React reutilizables
│   │   ├── pages/             # Páginas principales
│   │   ├── hooks/             # Custom hooks
│   │   ├── utils/             # Funciones helper
│   │   └── styles/            # Estilos globales
│   ├── public/                # Assets estáticos
│   └── package.json
├── backend/                    # API Node.js
│   ├── src/
│   │   ├── api/              # Rutas API REST
│   │   ├── services/         # Lógica de negocio
│   │   ├── models/           # Modelos DB
│   │   ├── middleware/       # Middleware
│   │   └── utils/            # Utilidades
│   ├── prisma/               # Schema y migraciones
│   └── package.json
├── docs/                      # Documentación
├── docker/                    # Configuración Docker
└── .env.example              # Variables de entorno
```

## 🚀 Instalación Local

### Prerrequisitos
- Node.js 18+ y npm
- PostgreSQL 14+
- Git

### 1. Clonar el repositorio
```bash
git clone https://github.com/mrpumbacrypto-alt/simplifiko-platform.git
cd simplifiko-platform
```

### 2. Configurar variables de entorno
```bash
cp .env.example .env
# Editar .env con tus valores
```

### 3. Configurar base de datos
```bash
cd backend
npm install
npx prisma generate
npx prisma migrate dev --name init
```

### 4. Iniciar backend
```bash
cd backend
npm run dev
```

### 5. Iniciar frontend
```bash
cd frontend
npm install
npm run dev
```

### 6. Acceder a la aplicación
- Frontend: http://localhost:3000
- Backend API: http://localhost:3001
- Prisma Studio: http://localhost:5555 (ejecutar `npx prisma studio`)

## 📦 Scripts Disponibles

### Frontend
```bash
npm run dev          # Desarrollo
npm run build        # Build producción
npm run preview      # Preview build
npm run test         # Ejecutar tests
npm run lint         # Linter
```

### Backend
```bash
npm run dev          # Desarrollo con hot reload
npm run build        # Build TypeScript
npm start           # Producción
npm test            # Ejecutar tests
npm run lint        # Linter
npm run prisma:generate  # Generar cliente Prisma
npm run prisma:migrate   # Ejecutar migraciones
```

## 🔧 Configuración de Producción

### Despliegue en Vercel (Frontend)
1. Conectar repositorio GitHub a Vercel
2. Configurar variables de entorno en Vercel Dashboard
3. Build command: `npm run build`
4. Output directory: `dist`

### Despliegue en Railway (Backend)
1. Conectar repositorio GitHub a Railway
2. Configurar variables de entorno
3. Build command: `npm run build`
4. Start command: `npm start`

### Base de Datos (Supabase)
1. Crear proyecto en Supabase
2. Configurar conexión en Railway/Backend
3. Ejecutar migraciones: `npx prisma migrate deploy`

## 📊 Métricas de Performance

### Objetivos Frontend
- Lighthouse Score: > 90
- First Contentful Paint: < 1.5s
- Time to Interactive: < 3s
- Bundle Size: < 500KB gzipped

### Objetivos Backend
- API Response Time: < 200ms (p95)
- Uptime: 99.9%
- Concurrent Users: 1000+

## 🧪 Testing

### Frontend
```bash
npm test            # Unit tests
npm run test:watch  # Watch mode
npm run test:coverage # Coverage report
```

### Backend
```bash
npm test            # Unit tests
npm run test:watch  # Watch mode
npm run test:coverage # Coverage report
```

## 🔐 Seguridad

- JWT con expiración 24h
- Rate limiting (100 requests/min por IP)
- CORS configurado solo para dominios permitidos
- Helmet para headers de seguridad
- Validación de input con Zod
- Encriptación bcrypt para contraseñas
- Logs sin datos sensibles

## 📈 Roadmap

### Fase 1 (MVP - 30 días)
- [x] D1: Arquitectura & Setup
- [ ] D2: Diseño UI/UX ✓
- [ ] D3: Frontend Landing
- [ ] D4: Backend API
- [ ] D5: Chatbot IA
- [ ] D6: Sistema Citas
- [ ] D7: Integración & Testing
- [ ] D8: Despliegue & SEO

### Fase 2 (Post-MVP)
- WhatsApp Business API integration
- Panel admin avanzado
- Analytics dashboard
- Mobile app (React Native)
- Multi-language support

## 🤝 Contribución

1. Fork el proyecto
2. Crear feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push al branch (`git push origin feature/AmazingFeature`)
5. Abrir Pull Request

## 📄 Licencia

Distribuido bajo licencia MIT. Ver `LICENSE` para más información.

## 👥 Equipo

- **Pumba** - CEO & Product Owner
- **Kronos (Claude Code)** - Arquitecto & Desarrollador Principal

## 📞 Contacto

- Website: [simplifiko.es](https://simplifiko.es)
- Email: info@simplifiko.es
- GitHub: [@mrpumbacrypto-alt](https://github.com/mrpumbacrypto-alt)

---

**Nota**: Este proyecto sigue un pipeline de desarrollo de 8 departamentos secuenciales. Cada fase requiere aprobación humana antes de continuar.