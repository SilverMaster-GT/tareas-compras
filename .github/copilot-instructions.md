# Instrucciones de Copilot para Task Manager v1.1.0

## 📋 Descripción General del Proyecto

**Task Manager** es una aplicación web moderna de gestión de tareas personal construida con Vue.js 3 y Vite. Características principales:

- ✅ **CRUD Completo**: Crear, leer, actualizar, eliminar tareas
- 🌙 **Tema Oscuro**: Toggle con persistencia en LocalStorage
- 💾 **Persistencia**: Todas las tareas se guardan automáticamente
- 📱 **100% Responsivo**: Mobile First, funciona en todos los dispositivos
- ♿ **Accesible**: WCAG 2.1 AA conforme
- 📖 **Totalmente Documentado**: JSDoc completo en todo el código
- 🎨 **Material Design 3**: Interfaz moderna y consistente

## 🏗️ Arquitectura del Proyecto

### Stack Tecnológico
- **Vue.js 3.x**: Framework progresivo reactivo
- **Vite 7.3.1+**: Herramienta de construcción ultrarrápida
- **Composition API**: Enfoque moderno de lógica
- **CSS3 Variables**: Temas dinámicos y responsive
- **LocalStorage API**: Persistencia de datos

### Versiones Requeridas
- **Node.js**: 22.16.0 o superior
- **npm**: 10.9.2 o superior

## 📁 Estructura de Archivos

### `src/App.vue` - Componente Principal
**Responsabilidades:**
- Gestión de estado central (tasks array)
- Persistencia con LocalStorage (guardar/cargar)
- Control de tema oscuro/claro
- Cálculo de estadísticas y progreso
- Enrutamiento por pestañas (pending/completed/cancelled)

**Funciones principales:**
- `loadTasksFromStorage()` - Cargar tareas del navegador
- `saveTasksToStorage()` - Guardar tareas automáticamente
- `addTask(taskName)` - Crear nueva tarea
- `updateTaskStatus(taskId, newStatus)` - Cambiar estado
- `deleteTask(taskId)` - Eliminar tarea
- `getTasksByStatus(status)` - Filtrar tareas
- `toggleDarkMode()` - Alternar tema

### `src/components/TaskForm.vue` - Formulario
**Responsabilidades:**
- Capturar entrada del usuario
- Validar contenido de tarea
- Emitir evento 'add-task' al padre
- Proporcionar feedback visual

**Props:** Ninguno
**Emits:** 
- `add-task(taskName: string)` - Emitir tarea para crear

### `src/components/TaskList.vue` - Lista de Tareas
**Responsabilidades:**
- Mostrar tareas filtradas
- Renderizar controles de acción
- Emitir cambios de estado
- Formatear fechas y metadatos

**Props:**
- `tasks: Array<Task>` - Tareas a mostrar
- `status: string` - Estado actual (pending/completed/cancelled)

**Emits:**
- `update-status(taskId, newStatus)` - Cambiar estado
- `delete-task(taskId)` - Solicitar eliminación

### `src/style.css` - Estilos Globales
- Variables CSS para temas
- Reset CSS y estilos base
- Tipografía global
- Utilidades y helpers
- Media queries responsivas

### `src/main.js` - Punto de Entrada
Crea la aplicación Vue y la monta en #app

## 🎯 Convenciones de Código

### Nombrado
- **Componentes**: PascalCase (`TaskForm.vue`, `TaskList.vue`)
- **Funciones**: camelCase (`addTask`, `formatDate`)
- **Constantes**: UPPER_SNAKE_CASE (`STORAGE_KEY_TASKS`)
- **Variables**: camelCase (`taskInput`, `isDarkMode`)
- **Clases CSS**: kebab-case (`.task-card`, `.btn-primary`)

### Estructura de Componentes Vue
```vue
<script setup>
// 1. Comentario JSDoc del archivo
// 2. Imports
// 3. Props (si aplica)
// 4. Emits (si aplica)
// 5. Refs y variables
// 6. Métodos y funciones
// 7. Computed properties (si aplica)
</script>

<template>
  <!-- HTML semántico con ARIA labels -->
</template>

<style scoped>
/* Variables CSS primero */
/* Luego estilos base */
/* Después responsive */
</style>
```

### Documentación JSDoc
```javascript
/**
 * Descripción breve de la función
 * Explicación detallada si es necesario
 * 
 * @function
 * @param {type} paramName - Descripción del parámetro
 * @returns {type} Descripción del retorno
 * @example
 * functionName(param) // Muestra cómo usarlo
 */
```

### Reactividad en Vue 3
```javascript
// Para datos mutables
const variable = ref(initialValue)

// Para valores derivados
const computed = computed(() => calculation)

// Para observar cambios
watch(variable, (newValue) => {
  // Hacer algo
})
```

## 🎨 Guía de Estilos

### Sistema de Diseño (Material Design 3)
- **Colores Primarios**: `#667eea` (azul), `#764ba2` (púrpura)
- **Colores Funcionales**: 
  - Pendientes: `#f59e0b` (naranja)
  - Completadas: `#10b981` (verde)
  - Canceladas: `#ef4444` (rojo)

### Breakpoints Responsive
- **Mobile**: < 640px (1 columna)
- **Tablet**: 640px - 1024px (2 columnas)
- **Desktop**: 1024px - 1280px (3 columnas)
- **Large**: > 1280px (4+ columnas)

### Paleta de Sombras
```css
--shadow-sm: 0 1px 2px 0 rgb(0 0 0 / 0.05);
--shadow-md: 0 4px 6px -1px rgb(0 0 0 / 0.1);
--shadow-lg: 0 10px 15px -3px rgb(0 0 0 / 0.1);
--shadow-xl: 0 20px 25px -5px rgb(0 0 0 / 0.1);
```

## 🔄 Flujo de Datos

```
Usuario escribe tarea
    ↓
TaskForm valida
    ↓
Emite 'add-task'
    ↓
App.vue recibe evento
    ↓
Ejecuta addTask()
    ↓
Actualiza array tasks (ref)
    ↓
Watch detecta cambio
    ↓
saveTasksToStorage()
    ↓
TaskList se actualiza automáticamente
    ↓
DOM se re-renderiza con reactivity
```

## 💾 Persistencia (LocalStorage)

### Claves utilizadas
- `taskManager_tasks` - Array de tareas en JSON
- `taskManager_darkMode` - Booleano para tema

### Estructura de una Tarea
```javascript
{
  id: number,           // Timestamp único
  name: string,         // Descripción de tarea
  status: string,       // 'pending' | 'completed' | 'cancelled'
  createdAt: Date,      // Fecha de creación
  completedAt?: Date    // Fecha de finalización (opcional)
}
```

## ♿ Accesibilidad

### WCAG 2.1 AA Conforme
- ✅ Colores con suficiente contraste
- ✅ ARIA labels en elementos interactivos
- ✅ Navegación por teclado (Tab, Enter, Space)
- ✅ Roles semánticos (button, link, status)
- ✅ Focus visible en todos los elementos
- ✅ Respeta `prefers-reduced-motion`
- ✅ Tamaño mínimo de botones 44x44px

### Implementación
```vue
<button 
  @click="action"
  class="btn"
  :title="description"
  aria-label="Descripción para lectores de pantalla"
  role="button"
>
  Contenido
</button>
```

## 🔌 Integración con Padre/Hijo

### App.vue → TaskForm.vue
```vue
<!-- App.vue -->
<TaskForm @add-task="addTask" />

<!-- TaskForm.vue -->
<script setup>
const emit = defineEmits(['add-task'])
// ...
emit('add-task', taskName)
</script>
```

### App.vue → TaskList.vue
```vue
<!-- App.vue -->
<TaskList 
  :tasks="getTasksByStatus(activeTab)"
  :status="activeTab"
  @update-status="updateTaskStatus"
  @delete-task="deleteTask"
/>

<!-- TaskList.vue -->
<script setup>
const props = defineProps({
  tasks: Array,
  status: String
})
const emit = defineEmits(['update-status', 'delete-task'])
</script>
```

## 🚀 Desarrollo de Nuevas Características

### Checklist para agregar Feature
1. ✅ Crear componente en `src/components/`
2. ✅ Documentar con JSDoc
3. ✅ Definir props e emits claramente
4. ✅ Agregar validación de entrada
5. ✅ Implementar estilos responsive
6. ✅ Asegurar accesibilidad (ARIA, focus)
7. ✅ Probar en múltiples dispositivos
8. ✅ Comprobar compilación sin errores

### Patrón para Nuevo Componente
```vue
<script setup>
/**
 * @fileoverview Descripción del componente
 */

const props = defineProps({
  // Props documentadas
})

const emit = defineEmits([
  // Events documentados
])

// Funciones con JSDoc
</script>

<template>
  <!-- HTML semántico -->
</template>

<style scoped>
/* Estilos responsive mobile-first */
</style>
```

## 🎯 Mejores Prácticas

### Vue.js
- ✅ Usar Composition API con `<script setup>`
- ✅ Evitar mutación directa de props
- ✅ Usar `watch` para efectos secundarios
- ✅ Computed para valores derivados
- ✅ One-way data flow (padre → hijo)

### CSS
- ✅ Mobile First (media queries para bigger)
- ✅ Usar CSS Variables para consistencia
- ✅ Scoped styles para aislar componentes
- ✅ Flexbox/Grid para layouts
- ✅ Transiciones para fluidez

### JavaScript
- ✅ Validación de entrada
- ✅ Try-catch para manejo de errores
- ✅ Console.log para debugging
- ✅ Números como IDs (Date.now())
- ✅ Inmutabilidad cuando sea posible

### Documentación
- ✅ JSDoc en todas las funciones
- ✅ Comentarios en lógica compleja
- ✅ README actualizado
- ✅ Ejemplos de uso

## 📦 Scripts NPM

```bash
npm run dev      # Desarrollar (http://localhost:5173)
npm run build    # Compilar producción
npm run preview  # Ver build localmente
```

## 🐛 Debugging

### En el Navegador
- Abre DevTools (F12)
- Pestaña Console para logs
- Pestaña Network para requests
- Pestaña Application para LocalStorage

### VS Code
- Breakpoints en el editor
- Debug en terminal con Launch Config
- Console del debugger

## 🔍 Testing Manual

### Casos de Prueba Críticos
1. ✅ Agregar tarea vacía (debe fallar)
2. ✅ Agregar tarea válida (debe funcionar)
3. ✅ Cambiar estado de tarea (debe actualizar)
4. ✅ Eliminar tarea (debe desaparecer)
5. ✅ Recargar página (datos deben persistir)
6. ✅ Cambiar tema (debe guardarse)
7. ✅ Responsive en móvil (debe verse bien)

## 📚 Recursos Útiles

### Documentación Oficial
- [Vue.js 3](https://vuejs.org/)
- [Vite](https://vitejs.dev/)
- [MDN CSS](https://developer.mozilla.org/en-US/docs/Web/CSS)
- [WCAG 2.1](https://www.w3.org/WAI/WCAG21/quickref/)

### Material Design 3
- [Google Material Design](https://m3.material.io/)
- [Color Palette](https://m3.material.io/styles/color/overview)

## ✨ Notas Importantes

1. **LocalStorage**: Datos se pierden con Limpiar Caché/Historial
2. **Privacidad**: No usar datos sensibles sin cifrado
3. **Performance**: Array grande (1000+) puede ralentizar
4. **Compatibilidad**: IE 11 NO soportado
5. **Documentación**: Mantener JSDoc actualizado
6. **Testing**: Probar en múltiples navegadores
7. **Accesibilidad**: Usar herramientas como axe DevTools

## 🎓 Convenciones de Commit (Recomendado)

```
feat: Agregar nueva característica
fix: Corregir bug
docs: Actualizar documentación
style: Cambios de formato
refactor: Refactorizar código
perf: Mejoras de rendimiento
test: Agregar tests
```

---

**Última Actualización**: 12 de enero de 2026  
**Versión**: 1.1.0  
**Mantenedor**: Task Manager Development Team

### 🎯 Objetivo
Mantener un código limpio, documentado y accesible que sea fácil de entender y extender para futuros desarrolladores.
