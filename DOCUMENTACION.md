# 📚 Documentación — FRONTEND-POLIRED

> Aplicación web de gestión de redes académicas (PoliRed), desarrollada en React + Vite.
> Orientada a dos roles principales: **SuperAdministrador** y **Administrador de Red (AR)**.

---

## 🗂️ Estructura del Proyecto

```
FRONTEND-POLIRED/
├── public/
│   ├── images/                    # Imágenes estáticas públicas
│   ├── _redirects                 # Configuración de redirecciones (Netlify/Vercel)
│   └── vite.svg
│
├── src/
│   ├── assets/                    # Assets estáticos importados en código
│   │
│   ├── components/                # Componentes reutilizables de UI
│   │   ├── Aurora.jsx             # Efecto visual Aurora animado (canvas/WebGL)
│   │   ├── CommentsLoop.jsx       # Carrusel/bucle de comentarios
│   │   ├── CountUp.jsx            # Contador animado con IntersectionObserver
│   │   ├── HeaderDynamic.jsx      # Navbar dinámico (cambia en scroll)
│   │   ├── HeroWithAnimatedTitle.jsx  # Hero section con título animado
│   │   ├── Masonry.jsx            # Grid de tipo masonry con animaciones
│   │   ├── Particles.jsx          # Partículas animadas via canvas/OGL
│   │   ├── PhonesMockup.jsx       # Mockup visual de teléfonos
│   │   ├── RotatingText.jsx       # Texto con rotación animada
│   │   ├── ShineBorder.jsx / .css # Componente de borde brillante (glassmorphism)
│   │   ├── StarBorder.jsx         # Borde con efecto de estrellas
│   │   │
│   │   ├── create/                # Formularios de creación
│   │   │   ├── Estudiantes_AR.jsx       # Formulario para crear/invitar estudiantes (AR)
│   │   │   └── RedesC_Panel_AR.jsx      # Formulario para crear/editar redes (AR)
│   │   │
│   │   ├── list/                  # Componentes de listado/tablas
│   │   │   ├── Articulos_AR.jsx              # Lista de artículos (AR)
│   │   │   ├── Estudiantes_Panel_Admin.jsx   # Tabla de estudiantes (SuperAdmin)
│   │   │   ├── Estudiantes_Red_AR.jsx        # Tabla de estudiantes de la red (AR)
│   │   │   ├── Publicaciones_Panel_AR.jsx    # Lista de publicaciones (AR)
│   │   │   ├── RedGlobal_Panel_Admin.jsx     # Panel de red global (SuperAdmin)
│   │   │   ├── Redes_Panel_Admin.jsx         # Tabla de redes (SuperAdmin)
│   │   │   ├── Reportes_Panel_Admin.jsx      # Gestión de reportes (SuperAdmin)
│   │   │   ├── Reportes_Solicitudes_AR.jsx   # Reportes y solicitudes (AR)
│   │   │   ├── SolicitudesRedes_Panel_Admin.jsx  # Solicitudes de redes (SuperAdmin)
│   │   │   └── Solicitudes_Panel_Admin.jsx   # Solicitudes generales (SuperAdmin)
│   │   │
│   │   ├── profile/               # Componentes de perfil
│   │   │   ├── CardPassword.jsx       # Tarjeta de cambio de contraseña (SuperAdmin)
│   │   │   ├── CardPasswordAR.jsx     # Tarjeta de cambio de contraseña (AR)
│   │   │   ├── CardProfile.jsx        # Tarjeta de datos de perfil (SuperAdmin)
│   │   │   ├── CardProfileAR.jsx      # Tarjeta de datos de perfil (AR)
│   │   │   ├── FormProfile.jsx        # Formulario de edición de perfil (SuperAdmin)
│   │   │   └── FormProfileAR.jsx      # Formulario de edición de perfil (AR)
│   │   │
│   │   └── strikes/               # Gestión de strikes/advertencias
│   │       └── StrikesModal.jsx   # Modal para ver y eliminar strikes de un usuario/red
│   │
│   ├── hooks/                     # Custom React Hooks
│   │   ├── useRedesValidation.js  # Validaciones de nombre y descripción de redes
│   │   ├── useScrollAnimation.js  # Hook para animaciones al hacer scroll
│   │   └── useSmoothScroll.js     # Integración de Lenis para scroll suave
│   │
│   ├── layout/                    # Layouts y contexto global
│   │   ├── AuthContext.jsx        # Context de autenticación (token, user, role)
│   │   ├── Dashboard.jsx          # Layout principal del SuperAdmin (sidebar + outlet)
│   │   ├── DashboardRed.jsx       # Layout del Administrador de Red (sidebar + outlet)
│   │   ├── ProtectedRoute.jsx     # Guard de rutas por rol
│   │   └── PublicRoute.jsx        # Guard para rutas públicas (redirige si autenticado)
│   │
│   ├── pages/                     # Páginas / vistas de la aplicación
│   │   ├── Home.jsx               # Landing page pública
│   │   ├── Login.jsx              # Página de inicio de sesión (dual: SuperAdmin / AR)
│   │   ├── Forgot.jsx             # Solicitud de recuperación de contraseña
│   │   ├── recuperarpassword.jsx  # Formulario de nueva contraseña (via token)
│   │   ├── NotFound.jsx           # Página 404
│   │   │
│   │   ├── Profile.jsx            # Perfil del SuperAdmin
│   │   ├── ProfileAR.jsx          # Perfil del Administrador de Red
│   │   ├── Redes.jsx              # Gestión de redes (SuperAdmin)
│   │   ├── RedesAR.jsx            # Gestión de redes (AR)
│   │   ├── RedGlobal.jsx          # Vista de red global (SuperAdmin)
│   │   ├── Reportes.jsx           # Reportes (SuperAdmin)
│   │   ├── ReportesSolicitudesAR.jsx  # Reportes y solicitudes (AR)
│   │   ├── Solicitudes.jsx        # Solicitudes generales (SuperAdmin)
│   │   ├── SolicitudesRedes.jsx   # Solicitudes de redes (SuperAdmin)
│   │   ├── Estudiantes.jsx        # Gestión de estudiantes (SuperAdmin)
│   │   ├── EstudiantesAR.jsx      # Gestión de estudiantes (AR)
│   │   ├── ArticulosAR.jsx        # Artículos de la red (AR)
│   │   └── Publicaciones.jsx      # Publicaciones (SuperAdmin)
│   │
│   ├── services/                  # Capa de acceso a la API REST
│   │   ├── apiClient.js           # Instancia de Axios con interceptores
│   │   ├── authService.js         # Endpoints de autenticación y contraseñas
│   │   ├── adminRedService.js     # Endpoints para el rol Admin_Red
│   │   ├── superadminService.js   # Endpoints para el rol SuperAdmin
│   │   └── publicacionesService.js # Endpoints de publicaciones y artículos
│   │
│   ├── utils/                     # Utilidades genéricas
│   │   └── imageCompression.js    # Compresión de imágenes antes de subir
│   │
│   ├── App.jsx                    # Definición de rutas (BrowserRouter)
│   ├── main.jsx                   # Punto de entrada React (ReactDOM.render)
│   └── index.css                  # Estilos globales base
│
├── .env                           # Variables de entorno locales
├── .gitignore
├── components.json                # Config de shadcn/ui
├── eslint.config.js               # Configuración ESLint
├── index.html                     # HTML shell de Vite
├── package.json                   # Dependencias y scripts
├── tailwind.config.cjs            # Configuración de Tailwind CSS
├── tsconfig.json                  # TypeScript config (base)
├── tsconfig.node.json             # TypeScript config (Node/Vite)
├── vercel.json                    # Config de despliegue en Vercel
└── vite.config.js                 # Configuración de Vite
```

---

## 🛣️ Rutas de la Aplicación

El enrutamiento está manejado con **React Router v7** (`react-router-dom`).

| Ruta | Página | Acceso | Descripción |
|------|--------|--------|-------------|
| `/` | `Home` | Público | Landing page principal |
| `/login` | `Login` | Público (PublicRoute) | Login dual SuperAdmin / Admin Red |
| `/forgot` | `Forgot` | Público | Solicitar recuperación de contraseña |
| `/recuperarpassword` | `Reset` | Público | Formulario para nueva contraseña |
| `/dashboard` | `Dashboard` (layout) | `SuperAdmin` | Layout del panel del SuperAdmin |
| `/dashboard` (index) | `Profile` | `SuperAdmin` | Perfil del SuperAdmin |
| `/dashboard/redes` | `Redes` | `SuperAdmin` | Gestión de redes académicas |
| `/dashboard/red-global` | `RedGlobal` | `SuperAdmin` | Vista de red global |
| `/dashboard/reportes` | `Reportes` | `SuperAdmin` | Gestión de reportes |
| `/dashboard/solicitudes` | `Solicitudes` | `SuperAdmin` | Solicitudes generales |
| `/dashboard/solicitudes-redes` | `SolicitudesRedes` | `SuperAdmin` | Solicitudes de verificación/rehabilitación de redes |
| `/dashboard/estudiantes` | `Estudiantes` | `SuperAdmin` | Gestión de estudiantes |
| `/dashboardRed` | `DashboardRed` (layout) | `Admin_Red` | Layout del panel del Admin de Red |
| `/dashboardRed/perfilAR` | `ProfileAR` | `Admin_Red` | Perfil del Admin de Red |
| `/dashboardRed/redesAR` | `RedesAR` | `Admin_Red` | Gestión de la red propia |
| `/dashboardRed/reportes` | `ReportesSolicitudesAR` | `Admin_Red` | Reportes y solicitudes del AR |
| `/dashboardRed/estudiantes` | `EstudiantesAR` | `Admin_Red` | Gestión de estudiantes de la red |
| `*` | `NotFound` | Público | Página 404 |

---

## 🔌 API — Endpoints Consumidos

La URL base se configura desde la variable de entorno `VITE_BACKEND_URL` (por defecto: `http://localhost:3000/api`).

El cliente HTTP está en [`src/services/apiClient.js`](./src/services/apiClient.js) y agrega automáticamente el token JWT desde `sessionStorage` en cada petición.

### 🔐 Autenticación — `authService.js`

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| `POST` | `/login` | Login del SuperAdmin |
| `POST` | `/auth/login` | Login del Admin de Red (con `context: 'admin_panel'`) |
| `POST` | `/recuperar-password` | Solicitar recuperación de contraseña (SuperAdmin) |
| `POST` | `/recuperar-password-e` | Solicitar recuperación de contraseña (Estudiante) |
| `GET`  | `/recuperar-password/:token` | Verificar validez del token de reset |
| `POST` | `/nuevo-password/:token` | Establecer nueva contraseña con token |

---

### 👤 Perfil SuperAdmin — `superadminService.js`

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| `GET`   | `/perfil-superadmin` | Obtener perfil del SuperAdmin |
| `PATCH` | `/actualizar-superadmin/` | Actualizar datos del perfil |
| `PATCH` | `/perfil/avatar` | Actualizar avatar (multipart/form-data) |
| `PATCH` | `/superadmin/actualizar-password/` | Cambiar contraseña |

### 👥 Estudiantes — `superadminService.js`

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| `GET`    | `/estudiantes` | Listar todos los estudiantes |
| `GET`    | `/estudiantes/:id` | Obtener estudiante por ID |
| `PATCH`  | `/actualizar-estudiantes/:id` | Actualizar datos del estudiante |
| `DELETE` | `/eliminar-estudiantes/:id` | Eliminar estudiante |
| `PATCH`  | `/estudiantes/:id/suspender` | Suspender cuenta de estudiante |
| `PATCH`  | `/estudiantes/:id/habilitar` | Habilitar cuenta de estudiante |
| `GET`    | `/estudiantes/:id/strikes` | Obtener strikes de un estudiante |
| `DELETE` | `/estudiantes/:userId/strikes/:strikeId` | Eliminar un strike de un estudiante |

### 🌐 Redes — `superadminService.js`

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| `GET`    | `/redes` | Listar todas las redes |
| `GET`    | `/red/:id` | Obtener red por ID |
| `PATCH`  | `/actualizar-red/:id` | Actualizar datos de una red |
| `DELETE` | `/eliminar-red/:id` | Eliminar una red |
| `PATCH`  | `/red/:id/verificada` | Verificar/desverificar una red |
| `GET`    | `/redes/:id/strikes` | Obtener strikes de una red |
| `DELETE` | `/redes/:redId/strikes/:strikeId` | Eliminar un strike de una red |
| `PATCH`  | `/superadmin/redes/:id/aprobacion` | Aprobar/rechazar creación de red |

### 📋 Solicitudes — `superadminService.js`

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| `GET`   | `/superadmin/redes/pendientes` | Redes pendientes de aprobación |
| `GET`   | `/redes/rehabilitar/solicitudes` | Solicitudes de rehabilitación de redes |
| `PATCH` | `/redes/solicitudes/:id/resolver` | Resolver solicitud de red |
| `PATCH` | `/redes/rehabilitar/solicitudes/:id/resolver` | Resolver solicitud de rehabilitación |
| `GET`   | `/solicitudes/ver/:subtype` | Listar solicitudes por subtipo |
| `PATCH` | `/superadmin/solicitudes/habilitar-usuarios/:id/resolver` | Resolver solicitud de habilitación de usuario |
| `PATCH` | `/superadmin/solicitudes/verificacion/:id/resolver` | Resolver solicitud de verificación |
| `PATCH` | `/superadmin/solicitudes/oficializacion/:id/resolver` | Resolver solicitud de oficialización |
| `PATCH` | `/superadmin/solicitudes/rehabilitar/:id/resolver` | Resolver solicitud de rehabilitación |

### 🚨 Reportes — `superadminService.js`

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| `GET`    | `/reportes/ver/:subtype` | Listar reportes por subtipo |
| `PATCH`  | `/reportes/usuarios/:id/resolver` | Resolver reporte de usuario |
| `PATCH`  | `/reportes/app/:id/resolver` | Resolver reporte de la app |
| `PATCH`  | `/reportes/redes/:id/resolver` | Resolver reporte de red |
| `PATCH`  | `/reportes/superadmin/red-global/:id/resolver` | Resolver reporte de red global |
| `DELETE` | `/superadmin/reportes/:subtype/:id` | Eliminar un reporte |

---

### 👤 Perfil Admin de Red — `adminRedService.js`

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| `GET`   | `/perfil/admin-red` | Obtener perfil del Admin de Red |
| `PATCH` | `/perfil/admin-red/actualizar` | Actualizar datos del perfil |
| `PATCH` | `/perfil/admin-red/actualizar/password` | Cambiar contraseña |

### 🌐 Gestión de Red — `adminRedService.js`

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| `GET`   | `/red/admin/informacion` | Información de la red del AR |
| `PATCH` | `/admin/actualizar/red` | Actualizar datos/imagen de la red |
| `GET`   | `/admin/estudiantes/listar` | Listar estudiantes de la red |
| `DELETE`| `/admin/estudiantes/eliminar/:id` | Eliminar estudiante de la red |

### 📋 Solicitudes AR — `adminRedService.js`

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| `POST`  | `/redes/solicitar-verificacion` | Solicitar verificación de red |
| `POST`  | `/solicitudes/rehabilitar` | Solicitar rehabilitación de red |
| `GET`   | `/solicitudes/verificacion` | Listar solicitudes de verificación |
| `GET`   | `/solicitudes/rehabilitar_red` | Listar solicitudes de rehabilitación |
| `DELETE`| (endpoint dinámico) | Eliminar una solicitud |

### 🚨 Reportes AR — `adminRedService.js`

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| `GET`   | `/admin/red/reportes` | Reportes de la red del AR |
| `PATCH` | `/admin/reportes/:id/resolver` | Resolver un reporte |
| `GET`   | `/reportes` | Reportes generales |
| `PATCH` | `/reportes/:id/resolver` | Resolver reporte general |
| `DELETE`| `/reportes/:id` | Eliminar reporte general |

---

### 📰 Publicaciones y Artículos — `publicacionesService.js`

| Método | Endpoint | Descripción |
|--------|----------|-------------|
| `GET`    | `/publicaciones/red/:redId` | Publicaciones de una red |
| `GET`    | `/publicaciones/articulos/listar/:redId` | Artículos de una red |
| `GET`    | `/publicaciones/articulos/listar/admin` | Artículos (vista admin) |
| `DELETE` | `/publicaciones/admin/articulo/eliminar/:id` | Eliminar un artículo |
| `DELETE` | `/publicaciones/admin/eliminar/:id` | Eliminar una publicación |

---

## 🔐 Autenticación y Roles

El sistema maneja autenticación basada en **JWT Bearer Token**, almacenado en `sessionStorage`.

### Flujo de autenticación

```
Login → Backend devuelve JWT → Guardado en sessionStorage
→ apiClient adjunta el token en cada request (Authorization: Bearer <token>)
→ Si 401 → limpia sesión y redirige a /login
→ Si 403 → muestra toast de "Sin permisos"
```

### Roles disponibles

| Rol | Clave interna | Panel |
|-----|--------------|-------|
| Super Administrador | `SuperAdmin` / `superadmin` | `/dashboard` |
| Administrador de Red | `Admin_Red` / `admin_red` | `/dashboardRed` |

El contexto de autenticación ([`AuthContext`](./src/layout/AuthContext.jsx)) expone:
- `token` — JWT actual
- `user` — objeto con datos del usuario
- `role` — rol simplificado
- `isAuthenticated` — booleano
- `login(token, userObj)` — inicia sesión
- `logout()` — cierra sesión
- `updateUser(fields)` — actualiza datos del usuario en contexto

---

## 📦 Librerías y Dependencias

### Dependencias de producción

| Librería | Versión | Uso |
|----------|---------|-----|
| `react` | ^18.3.1 | Framework UI principal |
| `react-dom` | ^18.3.1 | Renderizado DOM |
| `react-router-dom` | ^7.6.1 | Enrutamiento SPA |
| `react-router` | ^7.1.4 | Primitivas de router |
| `axios` | ^1.9.0 | Cliente HTTP para la API REST |
| `react-hook-form` | ^7.56.4 | Gestión de formularios |
| `react-toastify` | ^11.0.5 | Notificaciones toast |
| `react-icons` | ^5.4.0 | Iconos (varios packs) |
| `framer-motion` | ^12.16.0 | Animaciones declarativas |
| `motion` | ^12.38.0 | Animaciones (complemento) |
| `gsap` | ^3.15.0 | Animaciones imperativas avanzadas |
| `lenis` | ^1.3.23 | Scroll suave nativo |
| `ogl` | ^1.0.11 | WebGL para efectos de partículas |
| `socket.io-client` | ^4.8.1 | Conexión WebSocket en tiempo real |
| `tailwindcss` | ^4.0.1 | Framework CSS utility-first |
| `@tailwindcss/vite` | ^4.0.1 | Plugin de Tailwind para Vite |
| `tailwind-merge` | ^3.5.0 | Merge seguro de clases Tailwind |
| `tw-animate-css` | ^1.4.0 | Animaciones CSS para Tailwind |
| `tailwindcss-textshadow` | ^2.1.3 | Plugin de text-shadow para Tailwind |
| `clsx` | ^2.1.1 | Construcción condicional de clases CSS |
| `class-variance-authority` | ^0.7.1 | Variantes de componentes (para shadcn) |
| `shadcn` | ^4.6.0 | Librería de componentes UI (Radix + Tailwind) |
| `radix-ui` | ^1.4.3 | Primitivas de UI accesibles |
| `lucide-react` | ^0.515.0 | Iconos SVG de Lucide |
| `@heroicons/react` | ^2.2.0 | Iconos de Heroicons |
| `@stripe/react-stripe-js` | ^3.9.0 | Componentes React para Stripe |
| `@stripe/stripe-js` | ^7.8.0 | SDK de Stripe para el navegador |
| `browser-image-compression` | ^2.0.2 | Compresión de imágenes en cliente |
| `@fontsource-variable/geist` | ^5.2.8 | Fuente Geist (variable) |

### Dependencias de desarrollo

| Librería | Versión | Uso |
|----------|---------|-----|
| `vite` | ^6.0.5 | Bundler y dev server |
| `@vitejs/plugin-react` | ^4.3.4 | Plugin React para Vite (Fast Refresh) |
| `eslint` | ^9.17.0 | Linter de código |
| `eslint-plugin-react` | ^7.37.2 | Reglas ESLint para React |
| `eslint-plugin-react-hooks` | ^5.0.0 | Reglas para React Hooks |
| `eslint-plugin-react-refresh` | ^0.4.16 | Soporte de Fast Refresh en ESLint |
| `@eslint/js` | ^9.17.0 | Config base de ESLint |
| `globals` | ^15.14.0 | Variables globales para ESLint |
| `@types/react` | ^18.3.18 | Tipos TypeScript para React |
| `@types/react-dom` | ^18.3.5 | Tipos TypeScript para React DOM |

---

## ⚙️ Configuración y Variables de Entorno

### `.env`
```env
VITE_BACKEND_URL=http://localhost:3000/api
```
> En producción esta variable debe apuntar a la URL del backend desplegado.

### `vite.config.js`
- Plugin: `@vitejs/plugin-react` (Fast Refresh)
- Plugin: `@tailwindcss/vite`
- Alias `@` → `./src` (permite imports como `import X from '@/components/X'`)

### `vercel.json`
- Configurado para despliegue en **Vercel** (SPA rewrite a `index.html`)

### `components.json`
- Configuración de **shadcn/ui** para la generación de componentes

---

## 🔧 Scripts disponibles

```bash
# Servidor de desarrollo
npm run dev       # (o pnpm dev)

# Build de producción
npm run build

# Preview del build
npm run preview

# Linting
npm run lint
```

---

## 🪝 Custom Hooks

| Hook | Archivo | Descripción |
|------|---------|-------------|
| `useRedesValidation` | `hooks/useRedesValidation.js` | Valida nombre (2-60 chars) y descripción (10-1000 chars) de redes con toast de error |
| `useScrollAnimation` | `hooks/useScrollAnimation.js` | Activa animaciones CSS cuando el elemento entra en el viewport (IntersectionObserver) |
| `useSmoothScroll` | `hooks/useSmoothScroll.js` | Inicializa **Lenis** para scroll suave en la página |

---

## 🏗️ Patrones Arquitectónicos

### Separación de roles
El proyecto bifurca por completo la experiencia de usuario según el rol:
- `Dashboard.jsx` + páginas `/dashboard/*` → **SuperAdmin**
- `DashboardRed.jsx` + páginas `/dashboardRed/*` → **Admin de Red**

### Capa de servicios
Toda la comunicación con el backend pasa por `src/services/`, con `apiClient.js` como única instancia de Axios. Los interceptores gestionan:
- Inyección del token JWT automáticamente
- Manejo centralizado de errores HTTP (401 → logout, 403 → toast, 500 → toast)

### Protección de rutas
- `ProtectedRoute` — verifica autenticación y rol; redirige al panel correcto si el rol no coincide
- `PublicRoute` — redirige al dashboard si el usuario ya está autenticado (evita doble login)

### Gestión del estado de auth
`AuthContext` (React Context API) persiste la sesión en `sessionStorage` y expone métodos de `login`, `logout` y `updateUser` a toda la aplicación.

---

*Documentación generada automáticamente — FRONTEND-POLIRED*
