# 📋 Task Manager - Gestor de Tareas Personal

Una aplicación web moderna, responsiva y accesible de gestión de tareas construida con **Vue.js 3**, **Vite** y **Material Design 3**. Diseñada con enfoque **Mobile First** y totalmente documentada.

## ✨ Características Principales

### 🎯 Funcionalidades Core
- ✅ **CRUD Completo**: Crear, leer, actualizar y eliminar tareas
- 📊 **Gestión de Estados**: 
  - ⏳ **Pendientes** - Tareas por hacer
  - ✅ **Completadas** - Tareas finalizadas
  - ❌ **Canceladas** - Tareas descartadas
- 🔄 **Cambio de Estado Fluido**: Transiciones entre estados sin restricciones
- 📈 **Dashboard en Tiempo Real**: Estadísticas y barra de progreso
- 🗑️ **Limpieza Rápida**: Botones para limpiar tareas completadas/canceladas

### 🌙 Tema y Apariencia
- 🎨 **Modo Oscuro/Claro**: Toggle automático con almacenamiento
- 🎭 **Detección de Preferencia del Sistema**: Respeta `prefers-color-scheme`
- 🌊 **Gradientes y Animaciones**: Diseño moderno y pulido
- 📱 **100% Responsive**: Mobile First, funciona perfectamente en todos los dispositivos

### 💾 Persistencia y Datos
- 💿 **LocalStorage**: Las tareas se guardan automáticamente
- ⚡ **Sincronización en Tiempo Real**: Cambios inmediatos
- 🔐 **Seguridad**: Validación de datos y manejo de errores

### ♿ Accesibilidad y UX
- 🎯 **WCAG 2.1 AA**: Conforme con estándares de accesibilidad
- ⌨️ **Navegación por Teclado**: Completamente soportada
- 📢 **ARIA Labels**: Descripciones para lectores de pantalla
- 🎬 **Respeta Prefers Reduced Motion**: Accesibilidad para usuarios sensibles
- 🕐 **Timestamps Relativos**: "Hace 2 horas" en lugar de dates absolutas

## 🚀 Tecnologías Utilizadas

### Frontend
- **Vue.js 3**: Framework progresivo reactivo
- **Vite 7.3.1**: Herramienta de construcción ultrarrápida
- **Composition API**: Enfoque moderno de lógica en componentes
- **CSS3**: Variables CSS, Flexbox, Grid

### Stack
- **Node.js**: 22.16.0+
- **npm**: 10.9.2+
- **ES6+**: Características modernas de JavaScript

### Metodologías
- **Material Design 3**: Sistema de diseño de Google
- **Mobile First**: Desarrollo comenzando por dispositivos móviles
- **BEM**: Nomenclatura clara de clases CSS
- **JSDoc**: Documentación exhaustiva del código

## 📦 Instalación

### 1. Clonar o descargar el proyecto
```bash
cd TaskManager
```

### 2. Instalar dependencias
```bash
npm install
```

### 3. Iniciar servidor de desarrollo
```bash
npm run dev
```

La aplicación estará disponible en: **`http://localhost:5173/`**

## 📚 Uso de la Aplicación

### Agregar una Tarea
1. Escribe el nombre en el campo de entrada
2. Presiona **Enter** o haz clic en **➕ Agregar**
3. La tarea aparecerá en la pestaña "Pendientes"

### Cambiar Estado de una Tarea
- **Pendiente → Completada**: Haz clic en **✓ Completar**
- **Pendiente → Cancelada**: Haz clic en **✕ Cancelar**
- **Completada/Cancelada → Pendiente**: Haz clic en **↺ Reactivar**

### Eliminar una Tarea
- Haz clic en **🗑️ Eliminar** en cualquier tarjeta

### Cambiar Tema
- Haz clic en el icono **🌙/☀️** en la esquina superior derecha

### Limpiar Tareas
- Usa los botones de acción rápida en la parte inferior:
  - 🗑️ **Limpiar Completadas**
  - 🗑️ **Limpiar Canceladas**
  - 🗑️ **Limpiar Todo**

## 📁 Estructura del Proyecto

```
TaskManager/
├── src/
│   ├── components/
│   │   ├── TaskForm.vue      # Formulario para agregar tareas
│   │   │                     # - Validación de entrada
│   │   │                     # - Feedback visual
│   │   │                     # - Accesibilidad WCAG
│   │   │
│   │   └── TaskList.vue      # Lista y gestión de tareas
│   │                         # - Grid responsivo
│   │                         # - Tarjetas con estados
│   │                         # - Botones de acción contextuales
│   │
│   ├── App.vue              # Componente raíz
│   │                        # - Lógica de estado central
│   │                        # - Persistencia LocalStorage
│   │                        # - Gestión de tema oscuro
│   │                        # - Dashboard y estadísticas
│   │
│   ├── main.js              # Punto de entrada
│   ├── style.css            # Estilos globales
│   │                        # - Variables CSS
│   │                        # - Reset y base
│   │                        # - Utilidades
│   │
│   └── assets/              # Recursos estáticos
│
├── public/                  # Archivos públicos
├── .github/
│   └── copilot-instructions.md  # Instrucciones para Copilot
├── index.html              # HTML principal
├── vite.config.js          # Configuración de Vite
├── package.json            # Dependencias y scripts
└── README.md               # Este archivo
```

## 💻 Scripts Disponibles

```bash
# Inicia servidor de desarrollo (http://localhost:5173)
npm run dev

# Compila para producción (carpeta dist/)
npm run build

# Previsualiza la compilación de producción
npm run preview
```

## 🎨 Paleta de Colores

### Tema Claro
- **Primario**: `#667eea` (Azul Púrpura)
- **Primario Oscuro**: `#764ba2` (Púrpura)
- **Fondo**: `#f9fafb` (Gris muy claro)
- **Superficie**: `#ffffff` (Blanco)

### Funcionales
- **Pendientes**: `#f59e0b` (Naranja)
- **Completadas**: `#10b981` (Verde)
- **Canceladas**: `#ef4444` (Rojo)

### Tema Oscuro
- Automáticamente invertido para confort visual

## 📱 Breakpoints Responsivos

| Dispositivo | Ancho | Columnas |
|---|---|---|
| Móvil | < 640px | 1-2 |
| Tablet | 640-1024px | 2-3 |
| Desktop | 1024-1280px | 3-4 |
| Large | > 1280px | 4+ |

## 📖 Documentación del Código

Todos los archivos incluyen documentación JSDoc completa:

### App.vue
- 📋 Gestión de estado central
- 💾 Persistencia LocalStorage
- 🌙 Control de tema oscuro
- 📊 Cálculo de estadísticas

### TaskForm.vue
- ✍️ Validación de entrada
- 🎯 Manejo de eventos
- ♿ Accesibilidad WCAG
- 🎨 Feedback visual

### TaskList.vue
- 📝 Renderizado de tareas
- 🔄 Cambio de estados
- ⌚ Formateo de fechas
- 📱 Grid responsivo

## 🔒 LocalStorage

Las siguientes claves se usan en LocalStorage:

```javascript
// Almacena el array de tareas
localStorage.getItem('taskManager_tasks')

// Almacena la preferencia de tema
localStorage.getItem('taskManager_darkMode')
```

## ⌨️ Atajos de Teclado

| Tecla | Acción |
|---|---|
| **Enter** | Agregar tarea (en el input) |
| **Tab** | Navegar entre elementos |
| **Space** | Activar botón enfocado |

## 🌐 Compatibilidad de Navegadores

| Navegador | Versión | Soporte |
|---|---|---|
| Chrome | 90+ | ✅ Completo |
| Firefox | 88+ | ✅ Completo |
| Safari | 14+ | ✅ Completo |
| Edge | 90+ | ✅ Completo |
| IE | 11 | ❌ No soportado |

## 🚀 Optimizaciones

### Rendimiento
- ✅ Tree-shaking automático de Vite
- ✅ Code splitting por componentes
- ✅ CSS crítico inline
- ✅ Lazy loading de recursos

### UX
- ✅ Animaciones suaves (respeta prefers-reduced-motion)
- ✅ Feedback inmediato de acciones
- ✅ Estados visuales claros
- ✅ Mensajes de validación

### Accesibilidad
- ✅ Colores accesibles (WCAG AA)
- ✅ Contraste suficiente en todos modos
- ✅ ARIA labels y roles
- ✅ Navegación por teclado

## 🐛 Debugging

Para ver logs en la consola:
```bash
# En navegador, abre DevTools (F12)
console.log() aparecerá en la pestaña "Console"
```

Mensajes de debug en la app:
- ✅ Tarea agregada exitosamente
- ⚠️ Tarea inválida (vacía o solo espacios)
- ❌ Errores de almacenamiento

## 📝 Ejemplos de Uso

### Agregar una tarea
```javascript
// La tarea se agrega automáticamente al hacer clic o presionar Enter
// Validación: min 1 carácter, no solo espacios
```

### Cambiar tema
```javascript
// Automáticamente guardado en localStorage
// Se carga al recargar la página
// Respeta preferencia del sistema si no hay guardado
```

### Persistencia
```javascript
// Todas las tareas se guardan automáticamente
// Los cambios se sincronizan en tiempo real
```

## 🔄 Flujo de Datos

```
Input del Usuario
    ↓
Validación en TaskForm
    ↓
Emitir evento 'add-task'
    ↓
App.vue recibe evento
    ↓
Agregar a array reactivo tasks
    ↓
Watch automático guarda en LocalStorage
    ↓
TaskList se actualiza
    ↓
DOM se re-renderiza
```

## 🎓 Conceptos Utilizados

### Vue.js 3
- **Composition API**: `ref()`, `computed()`, `watch()`
- **Reactive State**: Datos reactivos automáticos
- **v-for, v-if, v-on**: Directivas principales
- **Props y Emits**: Comunicación padre-hijo

### JavaScript
- **ES6+**: Arrow functions, destructuring, spread operator
- **Array Methods**: `filter()`, `map()`, `find()`
- **Async/Await**: Manejo asincrónico (validación)
- **JSON**: Serialización para LocalStorage

### CSS
- **Variables CSS**: Temas dinámicos
- **Grid y Flexbox**: Layouts responsivos
- **Media Queries**: Breakpoints adaptativos
- **Transiciones**: Animaciones suaves

## 🚀 Próximas Mejoras Posibles

- 🔗 **Backend API**: Integración con servidor
- 👤 **Autenticación**: Login y cuentas de usuario
- 🏷️ **Categorías**: Organizador por proyectos
- 🔎 **Búsqueda**: Filtrado de tareas
- 📅 **Fechas**: Vencimiento de tareas
- ⏰ **Recordatorios**: Notificaciones
- 📊 **Reportes**: Estadísticas avanzadas
- 🌐 **Multi-idioma**: Localización i18n
- 🔔 **Push Notifications**: Notificaciones del navegador

## 📄 Licencia

Este proyecto es de uso libre. Puedes modificarlo y adaptarlo según tus necesidades.

## 👨‍💻 Autor

**Task Manager Development Team**  
Versión: 1.1.0  
Última actualización: 12 de enero de 2026

## 🤝 Contribuir

Este proyecto está abierto a mejoras y sugerencias. Si encuentras un bug o tienes una idea, ¡no dudes en reportarlo!

---

## 🎉 ¡Disfruta organizando tus tareas!

Con Task Manager, mantén tu productividad al máximo y nunca olvides lo que necesitas hacer.

### Consejos de Uso
- ⏰ Revisa tu lista de tareas cada mañana
- ✅ Marca como completadas regularmente para seguir motivado
- 🎯 Mantén los números gestionables (5-10 tareas por día)
- 🗑️ Limpia tareas completadas semanalmente

**¡Happy TaskManaging! 🚀📋**
