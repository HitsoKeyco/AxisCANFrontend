# 🚗 AXISCAN - Sistema de Monitoreo de Flota

Una aplicación web moderna y corporativa para el monitoreo y gestión de flotas de vehículos, construida con React, TypeScript, Material-UI y Vite.

## ✨ Características

- **Dashboard Interactivo**: Visualización en tiempo real de métricas de rendimiento
- **Gestión de Vehículos**: CRUD completo para vehículos de la flota
- **Gestión de Conductores**: Administración de conductores con perfiles
- **Telemetría Avanzada**: Gráficos y análisis de datos de sensores
- **Trayectorias**: Seguimiento de rutas y viajes
- **Autenticación JWT**: Sistema seguro de login y sesiones
- **Diseño Responsivo**: Interfaz adaptativa para todos los dispositivos
- **Tema Corporativo**: Diseño moderno con gradientes y animaciones

## 🛠️ Tecnologías Utilizadas

- **React 18** - Biblioteca de interfaz de usuario
- **TypeScript** - Tipado estático para mayor seguridad
- **Material-UI (MUI)** - Componentes de UI modernos
- **MUI X Charts** - Gráficos interactivos y responsivos
- **React Router** - Navegación entre páginas
- **Axios** - Cliente HTTP para APIs
- **Vite** - Herramienta de construcción rápida

## 📦 Instalación

1. **Clonar el repositorio**
   ```bash
   git clone <repository-url>
   cd AxisCANFrontend
   ```

2. **Instalar dependencias**
   ```bash
   npm install
   ```

3. **Configurar variables de entorno**
   ```bash
   # Crear archivo .env si es necesario
   VITE_API_URL=http://localhost:3020
   ```

4. **Ejecutar en modo desarrollo**
   ```bash
   npm run dev
   ```

5. **Construir para producción**
   ```bash
   npm run build
   ```

## 🏗️ Arquitectura del Proyecto

```
src/
├── components/          # Componentes reutilizables
│   ├── auth/           # Componentes de autenticación
│   ├── common/         # Componentes comunes (Layout, etc.)
│   ├── dashboard/      # Página del dashboard principal
│   ├── vehiculos/      # Gestión de vehículos
│   ├── conductores/    # Gestión de conductores
│   ├── trayectorias/   # Gestión de trayectorias
│   └── telemetria/     # Visualización de telemetría
├── contexts/           # Contextos de React (Auth, etc.)
├── services/           # Servicios de API
├── types/              # Definiciones de tipos TypeScript
└── App.tsx            # Componente principal
```

## 🔐 Autenticación

La aplicación utiliza JWT (JSON Web Tokens) para la autenticación:

- **Login**: Formulario seguro con validación
- **Sesiones**: Persistencia de sesión con localStorage
- **Protección de Rutas**: Redirección automática para usuarios no autenticados
- **Interceptores**: Manejo automático de tokens en requests

## 📊 Dashboard

El dashboard principal incluye:

- **Métricas en Tiempo Real**: Velocidad, temperatura, RPM, combustible
- **Gráficos Interactivos**: Line charts, bar charts, pie charts
- **Resumen de Flota**: Total de vehículos y registros
- **Vehículos Activos**: Lista con estado y información

## 🚗 Gestión de Vehículos

Funcionalidades completas de CRUD:

- **Listar Vehículos**: Vista en grid con información detallada
- **Agregar Vehículo**: Formulario con validación
- **Editar Vehículo**: Modificación de datos existentes
- **Eliminar Vehículo**: Confirmación antes de eliminar
- **Filtros**: Búsqueda por marca, modelo, placa

## 👥 Gestión de Conductores

Administración completa de conductores:

- **Perfiles de Conductores**: Información personal y profesional
- **Avatares**: Iniciales automáticas con colores
- **Estados**: Activo/Inactivo con chips visuales
- **Validación**: DNI, email, información requerida

## 📈 Telemetría

Análisis avanzado de datos de sensores:

- **Gráficos en Tiempo Real**: Velocidad, temperatura, RPM
- **Estadísticas**: Máximos, promedios, tendencias
- **Filtros por Vehículo**: Datos específicos por unidad
- **Tabla de Registros**: Historial detallado de telemetría

## 🛣️ Trayectorias

Seguimiento de rutas y viajes:

- **Creación de Trayectorias**: Asignación conductor-vehículo
- **Estados**: Activa/Inactiva con indicadores visuales
- **Fechas**: Filtrado por períodos específicos
- **Resumen**: Estadísticas de trayectorias por día

## 🎨 Diseño y UX

### Tema Corporativo
- **Paleta de Colores**: Gradientes modernos (#667eea, #764ba2)
- **Tipografía**: Roboto para mejor legibilidad
- **Componentes**: Bordes redondeados y sombras suaves
- **Animaciones**: Transiciones suaves y efectos hover

### Responsividad
- **Mobile First**: Diseño optimizado para móviles
- **Breakpoints**: Adaptación automática a diferentes pantallas
- **Sidebar**: Colapsable en dispositivos móviles
- **Grid System**: Layout flexible y adaptable

## 🔧 Configuración de Desarrollo

### Scripts Disponibles

```bash
npm run dev          # Servidor de desarrollo
npm run build        # Construcción para producción
npm run preview      # Vista previa de producción
npm run lint         # Linting del código
```

### Estructura de API

La aplicación se conecta a una API REST en `http://localhost:3020` con los siguientes endpoints principales:

- **Autenticación**: `/api/users/login`, `/api/users/validate-session`
- **Vehículos**: `/api/vehiculos`
- **Conductores**: `/api/conductores`
- **Telemetría**: `/api/telemetrias`
- **Trayectorias**: `/api/trayectorias`

## 🚀 Despliegue

### Producción
```bash
npm run build
# Los archivos se generan en /dist
```

### Variables de Entorno
```env
VITE_API_URL=http://localhost:3020
VITE_APP_TITLE=AXISCAN
```

## 📝 Contribución

1. Fork el proyecto
2. Crear una rama para tu feature (`git checkout -b feature/AmazingFeature`)
3. Commit tus cambios (`git commit -m 'Add some AmazingFeature'`)
4. Push a la rama (`git push origin feature/AmazingFeature`)
5. Abrir un Pull Request

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Ver el archivo `LICENSE` para más detalles.

## 🤝 Soporte

Para soporte técnico o preguntas sobre la implementación, contactar al equipo de desarrollo.

---

**AXISCAN** - Sistema de Monitoreo de Flota © 2024
# AxisCANFrontend
