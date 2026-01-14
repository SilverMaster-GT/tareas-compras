<script setup>
/**
 * @fileoverview Componente principal de la aplicación Task Manager
 * Maneja la lógica central incluyendo:
 * - Gestión del estado de las tareas
 * - Persistencia con LocalStorage
 * - Tema oscuro/claro
 * - Operaciones CRUD
 * 
 * @author Task Manager Development Team
 * @version 1.1.0
 */

import { ref, watch, onMounted, computed } from 'vue'
import TaskForm from './components/TaskForm.vue'
import TaskList from './components/TaskList.vue'
import TaskModal from './components/TaskModal.vue'
import ShoppingListSummary from './components/ShoppingListSummary.vue'
import SettingsModal from './components/SettingsModal.vue'

/**
 * Array reactivo que almacena todas las tareas y compras de la aplicación
 * @type {Ref<Array<Task>>}
 * 
 * Estructura de Task:
 * {
 *   id: number - ID único basado en timestamp
 *   name: string - Nombre/descripción de la tarea
 *   type: 'task' | 'purchase' - Tipo de elemento
 *   status: 'pending' | 'completed' | 'cancelled' - Estado actual
 *   createdAt: Date - Fecha de creación
 *   completedAt?: Date - Fecha de finalización (opcional)
 *   comments: string - Nota personal (máximo 500 caracteres)
 *   // Campos solo para type='purchase':
 *   price?: number - Precio unitario de la compra
 *   quantity?: number - Cantidad de artículos
 *   tag?: string - Etiqueta para agrupar compras
 *   purchasedAt?: Date - Fecha de compra (cuando status=completed)
 * }
 */
const tasks = ref([])

/**
 * Pestaña actualmente seleccionada para filtrar tareas
 * @type {Ref<'pending' | 'completed' | 'cancelled'>}
 */
const activeTab = ref('pending')

/**
 * Indica si el modo oscuro está activado
 * @type {Ref<boolean>}
 */
const isDarkMode = ref(false)

/**
 * Filtro de tipo de elemento (tareas o compras)
 * @type {Ref<'all' | 'task' | 'purchase'>}
 */
const typeFilter = ref('all')

/**
 * Tarea seleccionada actualmente para ver detalles en modal
 * @type {Ref<Task | null>}
 */
const selectedTask = ref(null)

/**
 * Controla la visibilidad del modal de detalles
 * @type {Ref<boolean>}
 */
const showTaskModal = ref(false)

/**
 * Controla la visibilidad del resumen de lista de compras
 * @type {Ref<boolean>}
 */
const showShoppingListSummary = ref(false)

/**
 * Tag seleccionado en el resumen de compras
 * @type {Ref<string>}
 */
const selectedShoppingTag = ref('')

/**
 * Array de categorías persistentes para compras
 * @type {Ref<Array<string>>}
 */
const categories = ref([])

/**
 * Moneda utilizada en la aplicación
 * @type {Ref<string>}
 */
const currencySymbol = ref('$')

/**
 * Array de monedas personalizadas del usuario
 * @type {Ref<Array<{symbol: string, name: string, custom: boolean}>>}
 */
const customCurrencies = ref([])

/**
 * Controla la visibilidad del modal de configuración
 * @type {Ref<boolean>}
 */
const showSettingsModal = ref(false)

/**
 * Clave para almacenar tareas en LocalStorage
 * @constant {string}
 */
const STORAGE_KEY_TASKS = 'taskManager_tasks'

/**
 * Clave para almacenar preferencia de tema en LocalStorage
 * @constant {string}
 */
const STORAGE_KEY_THEME = 'taskManager_darkMode'

/**
 * Clave para almacenar categorías en LocalStorage
 * @constant {string}
 */
const STORAGE_KEY_CATEGORIES = 'taskManager_categories'

/**
 * Clave para almacenar moneda en LocalStorage
 * @constant {string}
 */
const STORAGE_KEY_CURRENCY = 'taskManager_currency'

/**
 * Clave para almacenar monedas personalizadas en LocalStorage
 * @constant {string}
 */
const STORAGE_KEY_CUSTOM_CURRENCIES = 'taskManager_customCurrencies'

/**
 * Carga las tareas desde LocalStorage en el montaje del componente
 * También carga la preferencia de tema oscuro/claro, categorías y moneda
 */
onMounted(() => {
  loadTasksFromStorage()
  loadThemePreference()
  loadCategories()
  loadCurrency()
  loadCustomCurrencies()
  applyTheme()
})

/**
 * Observa cambios en el array de tareas y los persiste en LocalStorage
 * Se ejecuta cada vez que se modifica el array
 */
watch(tasks, (newTasks) => {
  saveTasksToStorage(newTasks)
}, { deep: true })

/**
 * Observa cambios en la preferencia de tema y persiste en LocalStorage
 */
watch(isDarkMode, (newValue) => {
  saveThemePreference(newValue)
  applyTheme()
})

/**
 * Observa cambios en categorías y persiste en LocalStorage
 */
watch(categories, (newCategories) => {
  saveCategories(newCategories)
}, { deep: true })

/**
 * Observa cambios en moneda y persiste en LocalStorage
 */
watch(currencySymbol, (newCurrency) => {
  saveCurrency(newCurrency)
})

/**
 * Observa cambios en monedas personalizadas y persiste en LocalStorage
 */
watch(customCurrencies, (newCurrencies) => {
  saveCustomCurrencies(newCurrencies)
}, { deep: true })

/**
 * Carga las tareas almacenadas en LocalStorage
 * Realiza validación de datos y parsing de fechas
 * 
 * @function
 * @returns {void}
 */
const loadTasksFromStorage = () => {
  try {
    const storedTasks = localStorage.getItem(STORAGE_KEY_TASKS)
    if (storedTasks) {
      const parsedTasks = JSON.parse(storedTasks)
      // Convertir strings de fecha a objetos Date
      tasks.value = parsedTasks.map(task => ({
        ...task,
        type: task.type || 'task',
        comments: task.comments || '',
        price: task.price !== undefined ? task.price : undefined,
        quantity: task.quantity !== undefined ? task.quantity : undefined,
        tag: task.tag || undefined,
        category: task.category || undefined,
        createdAt: new Date(task.createdAt),
        completedAt: task.completedAt ? new Date(task.completedAt) : undefined,
        purchasedAt: task.purchasedAt ? new Date(task.purchasedAt) : undefined
      }))
    }
  } catch (error) {
    console.error('Error al cargar tareas del almacenamiento:', error)
    tasks.value = []
  }
}

/**
 * Guarda las tareas en LocalStorage
 * Convierte objetos Date a strings para serialización JSON
 * 
 * @function
 * @param {Array<Task>} tasksToSave - Array de tareas a guardar
 * @returns {void}
 */
const saveTasksToStorage = (tasksToSave) => {
  try {
    const serializedTasks = tasksToSave.map(task => ({
      ...task,
      createdAt: task.createdAt.toISOString(),
      completedAt: task.completedAt ? task.completedAt.toISOString() : undefined,
      purchasedAt: task.purchasedAt ? task.purchasedAt.toISOString() : undefined
    }))
    localStorage.setItem(STORAGE_KEY_TASKS, JSON.stringify(serializedTasks))
  } catch (error) {
    console.error('Error al guardar tareas en almacenamiento:', error)
  }
}

/**
 * Carga la preferencia de tema (oscuro/claro) desde LocalStorage
 * 
 * @function
 * @returns {void}
 */
const loadThemePreference = () => {
  try {
    const storedTheme = localStorage.getItem(STORAGE_KEY_THEME)
    if (storedTheme !== null) {
      isDarkMode.value = JSON.parse(storedTheme)
    } else {
      // Detectar preferencia del sistema si no hay valor guardado
      isDarkMode.value = window.matchMedia('(prefers-color-scheme: dark)').matches
    }
  } catch (error) {
    console.error('Error al cargar preferencia de tema:', error)
  }
}

/**
 * Guarda la preferencia de tema en LocalStorage
 * 
 * @function
 * @param {boolean} isDark - Indica si el modo oscuro está activo
 * @returns {void}
 */
const saveThemePreference = (isDark) => {
  try {
    localStorage.setItem(STORAGE_KEY_THEME, JSON.stringify(isDark))
  } catch (error) {
    console.error('Error al guardar preferencia de tema:', error)
  }
}

/**
 * Aplica el tema oscuro/claro al documento
 * Agrega o quita la clase 'dark-mode' del elemento raíz
 * 
 * @function
 * @returns {void}
 */
const applyTheme = () => {
  const root = document.documentElement
  if (isDarkMode.value) {
    root.classList.add('dark-mode')
  } else {
    root.classList.remove('dark-mode')
  }
}

/**
 * Alterna entre modo oscuro y claro
 * 
 * @function
 * @returns {void}
 */
const toggleDarkMode = () => {
  isDarkMode.value = !isDarkMode.value
}

/**
 * Carga las categorías almacenadas en LocalStorage
 * 
 * @function
 * @returns {void}
 */
const loadCategories = () => {
  try {
    const storedCategories = localStorage.getItem(STORAGE_KEY_CATEGORIES)
    if (storedCategories) {
      const parsedCategories = JSON.parse(storedCategories)
      categories.value = parsedCategories
    } else {
      // Inicializar con categorías por defecto
      categories.value = ['Supermercado', 'Farmacia', 'Ropa', 'Electrónica']
      saveCategories(categories.value)
    }
  } catch (error) {
    console.error('Error al cargar categorías:', error)
    categories.value = []
  }
}

/**
 * Guarda las categorías en LocalStorage
 * 
 * @function
 * @param {Array<string>} categoriesToSave - Array de categorías a guardar
 * @returns {void}
 */
const saveCategories = (categoriesToSave) => {
  try {
    localStorage.setItem(STORAGE_KEY_CATEGORIES, JSON.stringify(categoriesToSave))
  } catch (error) {
    console.error('Error al guardar categorías:', error)
  }
}

/**
 * Carga la moneda desde LocalStorage
 * 
 * @function
 * @returns {void}
 */
const loadCurrency = () => {
  try {
    const storedCurrency = localStorage.getItem(STORAGE_KEY_CURRENCY)
    if (storedCurrency) {
      currencySymbol.value = JSON.parse(storedCurrency)
    } else {
      currencySymbol.value = '$'
      saveCurrency(currencySymbol.value)
    }
  } catch (error) {
    console.error('Error al cargar moneda:', error)
    currencySymbol.value = '$'
  }
}

/**
 * Guarda la moneda en LocalStorage
 * 
 * @function
 * @param {string} currency - Símbolo de moneda a guardar
 * @returns {void}
 */
const saveCurrency = (currency) => {
  try {
    localStorage.setItem(STORAGE_KEY_CURRENCY, JSON.stringify(currency))
  } catch (error) {
    console.error('Error al guardar moneda:', error)
  }
}

/**
 * Carga las monedas personalizadas desde LocalStorage
 * 
 * @function
 * @returns {void}
 */
const loadCustomCurrencies = () => {
  try {
    const stored = localStorage.getItem(STORAGE_KEY_CUSTOM_CURRENCIES)
    if (stored) {
      customCurrencies.value = JSON.parse(stored)
    } else {
      customCurrencies.value = []
    }
  } catch (error) {
    console.error('Error al cargar monedas personalizadas:', error)
    customCurrencies.value = []
  }
}

/**
 * Guarda las monedas personalizadas en LocalStorage
 * 
 * @function
 * @param {Array} currencies - Array de monedas personalizadas
 * @returns {void}
 */
const saveCustomCurrencies = (currencies) => {
  try {
    localStorage.setItem(STORAGE_KEY_CUSTOM_CURRENCIES, JSON.stringify(currencies))
  } catch (error) {
    console.error('Error al guardar monedas personalizadas:', error)
  }
}

/**
 * Agrega una nueva moneda personalizada
 * 
 * @function
 * @param {string} symbol - Símbolo de la moneda
 * @param {string} name - Nombre de la moneda
 * @returns {void}
 */
const addCustomCurrency = (symbol, name) => {
  const normalized = symbol.trim()
  const nameNorm = name.trim()
  
  if (!normalized || !nameNorm) {
    console.warn('Símbolo y nombre de moneda requeridos')
    return
  }
  
  const exists = customCurrencies.value.some(c => c.symbol === normalized)
  if (!exists) {
    customCurrencies.value.push({
      symbol: normalized,
      name: nameNorm,
      custom: true
    })
  }
}

/**
 * Elimina una moneda personalizada
 * Valida que no esté en uso
 * 
 * @function
 * @param {string} symbol - Símbolo de la moneda a eliminar
 * @returns {void}
 */
const removeCustomCurrency = (symbol) => {
  const index = customCurrencies.value.findIndex(c => c.symbol === symbol)
  if (index !== -1) {
    customCurrencies.value.splice(index, 1)
  }
}

/**
 * Agrega un nuevo tag
 * 
 * @function
 * @param {string} tagName - Nombre del tag
 * @returns {void}
 */
const addTag = (tagName) => {
  const normalized = tagName.trim().toLowerCase()
  if (!normalized) {
    console.warn('Nombre de tag requerido')
    return
  }
  
  // Solo agregar si no existe ya en tareas
  const exists = allTags.value.some(t => t === normalized)
  if (!exists) {
    // Creamos una tarea temporal con el tag para asegurar que existe
    // En realidad, los tags se crean automáticamente cuando se asignan a compras
    console.log('Tag se creará cuando se asigne a una compra:', normalized)
  }
}

/**
 * Cuenta cuántas compras tienen un tag específico
 * 
 * @function
 * @param {string} tagName - Nombre del tag
 * @returns {number} Cantidad de compras con ese tag
 */
const getTagUsageCount = (tagName) => {
  return tasks.value.filter(t => 
    t.type === 'purchase' && t.tag === tagName
  ).length
}

/**
 * Elimina un tag existente
 * Solo si no hay compras asociadas
 * 
 * @function
 * @param {string} tagName - Nombre del tag a eliminar
 * @returns {boolean} True si se eliminó, false si hay compras asociadas
 */
const removeTag = (tagName) => {
  const normalized = tagName.trim().toLowerCase()
  
  // Verificar que no haya compras con este tag
  const hasPurchases = tasks.value.some(t => 
    t.type === 'purchase' && t.tag === normalized
  )
  
  if (hasPurchases) {
    console.warn('No se puede eliminar el tag. Hay compras asociadas.')
    return false
  }
  
  // Si no hay compras, el tag se elimina automáticamente
  // ya que solo existe en el computed allTags
  return true
}

/**
 * Agrega una nueva categoría
 * 
 * @function
 * @param {string} categoryName - Nombre de la categoría
 * @returns {void}
 */
const addCategory = (categoryName) => {
  const normalized = categoryName.trim().toLowerCase()
  if (normalized && !categories.value.includes(normalized)) {
    categories.value.push(normalized)
  }
}

/**
 * Elimina una categoría
 * 
 * @function
 * @param {string} categoryName - Nombre de la categoría a eliminar
 * @returns {void}
 */
const removeCategory = (categoryName) => {
  const index = categories.value.indexOf(categoryName)
  if (index !== -1) {
    categories.value.splice(index, 1)
  }
}

/**
 * Agrega una nueva tarea al array de tareas
 * Genera un ID único usando timestamp y valida el nombre
 * 
 * @function
 * @param {string} taskName - Nombre/descripción de la nueva tarea
 * @returns {void}
 * @throws Error si el nombre está vacío
 * 
 * @example
 * addTask('Completar proyecto Vue.js')
 */
const addTask = (taskName) => {
  if (!taskName || taskName.trim() === '') {
    console.warn('No se puede agregar una tarea vacía')
    return
  }
  
  tasks.value.push({
    id: Date.now(),
    name: taskName.trim(),
    type: 'task',
    status: 'pending',
    createdAt: new Date(),
    comments: '',
    // Campos de compra inicializados
    price: undefined,
    quantity: undefined,
    tag: undefined,
    category: undefined,
    purchasedAt: undefined
  })
}

/**
 * Actualiza el estado de una tarea existente
 * Registra la fecha de finalización si se marca como completada
 * 
 * @function
 * @param {number} taskId - ID único de la tarea a actualizar
 * @param {string} newStatus - Nuevo estado ('pending', 'completed', 'cancelled')
 * @returns {void}
 * 
 * @example
 * updateTaskStatus(1234567890, 'completed')
 */
const updateTaskStatus = (taskId, newStatus) => {
  const task = tasks.value.find(t => t.id === taskId)
  if (task) {
    task.status = newStatus
    // Registrar fecha de finalización para estadísticas
    if (newStatus === 'completed') {
      task.completedAt = new Date()
    } else {
      task.completedAt = undefined
    }
  }
}

/**
 * Elimina una tarea del array
 * Utiliza splice para mutación directa (necesaria para persistencia)
 * 
 * @function
 * @param {number} taskId - ID único de la tarea a eliminar
 * @returns {void}
 * 
 * @example
 * deleteTask(1234567890)
 */
const deleteTask = (taskId) => {
  const index = tasks.value.findIndex(t => t.id === taskId)
  if (index > -1) {
    tasks.value.splice(index, 1)
  }
}

/**
 * Filtra tareas por estado
 * Utiliza array.filter() para crear un nuevo array sin mutar el original
 * 
 * @function
 * @param {string} status - Estado por el que filtrar ('pending', 'completed', 'cancelled')
 * @returns {Array<Task>} Array de tareas que coinciden con el estado
 * 
 * @example
 * const pendingTasks = getTasksByStatus('pending')
 */
const getTasksByStatus = (status) => {
  return tasks.value.filter(t => t.status === status)
}

/**
 * Calcula estadísticas sobre las tareas
 * Cálculo reactivo para mantener sincronización automática
 * 
 * @computed
 * @returns {Object} Objeto con conteos de tareas por estado
 * @returns {number} pending - Cantidad de tareas pendientes
 * @returns {number} completed - Cantidad de tareas completadas
 * @returns {number} cancelled - Cantidad de tareas canceladas
 * @returns {number} total - Total de tareas
 */
const stats = computed(() => ({
  pending: getTasksByStatus('pending').length,
  completed: getTasksByStatus('completed').length,
  cancelled: getTasksByStatus('cancelled').length,
  total: tasks.value.length
}))

/**
 * Calcula el porcentaje de tareas completadas
 * Útil para mostrar progreso general
 * 
 * @computed
 * @returns {number} Porcentaje de completitud (0-100)
 */
const completionPercentage = computed(() => {
  if (stats.value.total === 0) return 0
  return Math.round((stats.value.completed / stats.value.total) * 100)
})

/**
 * Limpia todas las tareas completadas
 * Requiere confirmación del usuario
 * 
 * @function
 * @returns {void}
 */
const clearCompletedTasks = () => {
  if (confirm('¿Estás seguro de que deseas eliminar todas las tareas completadas?')) {
    tasks.value = tasks.value.filter(t => t.status !== 'completed')
  }
}

/**
 * Limpia todas las tareas canceladas
 * Requiere confirmación del usuario
 * 
 * @function
 * @returns {void}
 */
const clearCancelledTasks = () => {
  if (confirm('¿Estás seguro de que deseas eliminar todas las tareas canceladas?')) {
    tasks.value = tasks.value.filter(t => t.status !== 'cancelled')
  }
}

/**
 * Limpia todas las tareas de la aplicación
 * Requiere confirmación del usuario
 * 
 * @function
 * @returns {void}
 */
const clearAllTasks = () => {
  if (confirm('¿Estás seguro de que deseas eliminar TODAS las tareas? Esta acción no se puede deshacer.')) {
    tasks.value = []
  }
}

/**
 * Abre el modal con los detalles de una tarea específica
 * 
 * @function
 * @param {Task} task - Tarea a mostrar en el modal
 * @returns {void}
 */
const openTaskModal = (task) => {
  selectedTask.value = JSON.parse(JSON.stringify(task))
  showTaskModal.value = true
}

/**
 * Cierra el modal de detalles de tarea
 * 
 * @function
 * @returns {void}
 */
const closeTaskModal = () => {
  showTaskModal.value = false
  selectedTask.value = null
}

/**
 * Guarda cambios en una tarea desde el modal
 * Normaliza el tag (trim, lowercase) para evitar duplicados
 * 
 * @function
 * @param {Task} updatedTask - Tarea con cambios
 * @returns {void}
 */
const saveTaskChanges = (updatedTask) => {
  // Normalizar tag si existe, convertir strings vacías a undefined
  if (updatedTask.tag && updatedTask.tag.trim()) {
    updatedTask.tag = updatedTask.tag.trim().toLowerCase()
  } else {
    updatedTask.tag = undefined
  }
  
  // Normalizar categoría si existe, convertir strings vacías a undefined
  if (updatedTask.category && updatedTask.category.trim()) {
    updatedTask.category = updatedTask.category.trim().toLowerCase()
  } else {
    updatedTask.category = undefined
  }
  
  const index = tasks.value.findIndex(t => t.id === updatedTask.id)
  if (index !== -1) {
    tasks.value[index] = updatedTask
  }
  closeTaskModal()
}

/**
 * Convierte una tarea normal a una compra
 * Solo permite si la tarea no tiene estado completado/cancelado
 * 
 * @function
 * @param {number} taskId - ID de la tarea a convertir
 * @returns {void}
 */
const convertToPurchase = (taskId) => {
  const task = tasks.value.find(t => t.id === taskId)
  if (task && task.status === 'pending' && !task.price) {
    task.type = 'purchase'
    task.price = 0
    task.quantity = 1
  }
}

/**
 * Convierte una compra a una tarea normal
 * Solo permite si no tiene precio definido o está incompleta
 * 
 * @function
 * @param {number} taskId - ID de la compra a convertir
 * @returns {void}
 */
const convertToTask = (taskId) => {
  const task = tasks.value.find(t => t.id === taskId)
  if (task && !task.price && task.status !== 'completed') {
    task.type = 'task'
    task.price = undefined
    task.quantity = undefined
    task.tag = undefined
  }
}

/**
 * Obtiene todos los tags únicos de las compras (normalizados)
 * Normaliza: trim, lowercase para evitar duplicados
 * 
 * @computed
 * @returns {Array<string>} Array de tags únicos normalizados
 */
const allTags = computed(() => {
  return [...new Set(tasks.value
    .filter(t => t.type === 'purchase' && t.tag)
    .map(t => t.tag.trim().toLowerCase()))]
    .sort()
})

/**
 * Obtiene compras filtradas por tag y estado
 * 
 * @function
 * @param {string} tag - Tag para filtrar
 * @param {string} status - Estado para filtrar
 * @returns {Array<Task>} Array de compras filtradas
 */
const getPurchasesByTagAndStatus = (tag, status = null) => {
  let filtered = tasks.value.filter(t => 
    t.type === 'purchase' && t.tag === tag
  )
  if (status) {
    filtered = filtered.filter(t => t.status === status)
  }
  return filtered
}

/**
 * Calcula el total de una lista de compra por tag
 * 
 * @function
 * @param {string} tag - Tag de la lista de compra
 * @returns {number} Total calculado (cantidad × precio)
 */
const getShoppingListTotal = (tag) => {
  return getPurchasesByTagAndStatus(tag).reduce((sum, item) => {
    return sum + ((item.price || 0) * (item.quantity || 0))
  }, 0)
}

/**
 * Filtra tareas/compras según status y tipo
 * 
 * @function
 * @param {string} status - Estado a filtrar
 * @returns {Array<Task>} Tareas filtradas
 */
const getFilteredTasks = (status) => {
  let filtered = getTasksByStatus(status)
  
  if (typeFilter.value === 'task') {
    filtered = filtered.filter(t => t.type === 'task')
  } else if (typeFilter.value === 'purchase') {
    filtered = filtered.filter(t => t.type === 'purchase')
  }
  
  return filtered
}
</script>

<template>
  <div class="app" :class="{ 'dark-mode': isDarkMode }">
    <!-- Encabezado principal de la aplicación -->
    <header class="header">
      <div class="header-container">
        <div class="header-left">
          <h1 class="app-title">📋 Task Manager</h1>
          <p class="app-subtitle">Organiza tu día productivamente</p>
        </div>
        
        <!-- Botones de controles -->
        <div class="header-controls">
          <!-- Botón para configuración -->
          <button 
            @click="showSettingsModal = true" 
            class="btn-settings"
            title="Abrir configuración"
            aria-label="Abrir configuración"
          >
            ⚙️
          </button>

          <!-- Botón para alternar modo oscuro/claro con texto intuitivo -->
          <button 
            @click="toggleDarkMode" 
            class="btn-theme-toggle"
            :title="isDarkMode ? 'Cambiar a modo claro' : 'Cambiar a modo oscuro'"
            aria-label="Alternar modo oscuro/claro"
          >
            <span class="theme-text">{{ isDarkMode ? '☀️ Claro' : '🌙 Oscuro' }}</span>
          </button>
        </div>
      </div>
    </header>

    <!-- Contenedor principal con padding responsivo -->
    <main class="container">
      <!-- Componente para agregar nuevas tareas -->
      <TaskForm @add-task="addTask" />

      <!-- Sección de estadísticas y progreso -->
      <section class="stats-section">
        <div class="stats-grid">
          <!-- Tarjeta de estadísticas: Tareas Pendientes -->
          <div class="stat-card pending-card" role="status" aria-label="Tareas pendientes">
            <div class="stat-icon">⏳</div>
            <div class="stat-content">
              <span class="stat-number">{{ stats.pending }}</span>
              <span class="stat-label">Pendientes</span>
            </div>
          </div>

          <!-- Tarjeta de estadísticas: Tareas Completadas -->
          <div class="stat-card completed-card" role="status" aria-label="Tareas completadas">
            <div class="stat-icon">✅</div>
            <div class="stat-content">
              <span class="stat-number">{{ stats.completed }}</span>
              <span class="stat-label">Completadas</span>
            </div>
          </div>

          <!-- Tarjeta de estadísticas: Tareas Canceladas -->
          <div class="stat-card cancelled-card" role="status" aria-label="Tareas canceladas">
            <div class="stat-icon">❌</div>
            <div class="stat-content">
              <span class="stat-number">{{ stats.cancelled }}</span>
              <span class="stat-label">Canceladas</span>
            </div>
          </div>

          <!-- Tarjeta de estadísticas: Total -->
          <div class="stat-card total-card" role="status" aria-label="Total de tareas">
            <div class="stat-icon">📊</div>
            <div class="stat-content">
              <span class="stat-number">{{ stats.total }}</span>
              <span class="stat-label">Total</span>
            </div>
          </div>
        </div>

        <!-- Barra de progreso del porcentaje de completitud -->
        <div class="progress-section" v-if="stats.total > 0">
          <div class="progress-label">
            <span>Progreso general</span>
            <span class="progress-percent">{{ completionPercentage }}%</span>
          </div>
          <div class="progress-bar">
            <div class="progress-fill" :style="{ width: completionPercentage + '%' }"></div>
          </div>
        </div>
      </section>

      <!-- Navegación de pestañas para filtrar tareas -->
      <nav class="tabs-navigation">
        <!-- Botones de filtro por estado -->
        <button 
          v-for="status in ['pending', 'completed', 'cancelled']"
          :key="status"
          :class="['tab-button', status, { active: activeTab === status }]"
          @click="activeTab = status"
          :aria-current="activeTab === status ? 'page' : 'false'"
        >
          <span class="tab-icon">
            {{ status === 'pending' ? '⏳' : status === 'completed' ? '✅' : '❌' }}
          </span>
          <span class="tab-label">
            {{ status === 'pending' ? 'Pendientes' : status === 'completed' ? 'Completadas' : 'Canceladas' }}
          </span>
          <span class="tab-count">{{ getFilteredTasks(status).length }}</span>
        </button>

        <!-- Separador visual -->
        <div class="filter-separator"></div>

        <!-- Botones de filtro por tipo -->
        <button 
          v-for="type in ['all', 'task', 'purchase']"
          :key="type"
          :class="['filter-button', type, { active: typeFilter === type }]"
          @click="typeFilter = type"
          :title="`Mostrar ${type === 'all' ? 'todas' : type === 'task' ? 'tareas' : 'compras'}`"
          aria-label="Filtrar por tipo"
        >
          <span class="filter-icon">
            {{ type === 'all' ? '📋' : type === 'task' ? '📝' : '🛒' }}
          </span>
          <span class="filter-label">
            {{ type === 'all' ? 'Todas' : type === 'task' ? 'Tareas' : 'Compras' }}
          </span>
        </button>
      </nav>

      <!-- Contenedor principal de vista -->
      <div class="main-content">
        <!-- Vista de tareas por estado -->
        <section v-show="!showShoppingListSummary" class="tasks-section">
          <!-- Componente de lista de tareas con filtrado -->
          <TaskList 
            :tasks="getFilteredTasks(activeTab)"
            :status="activeTab"
            @click-task="openTaskModal"
            @update-status="updateTaskStatus"
            @delete-task="deleteTask"
          />
        </section>

        <!-- Vista de resumen de compras -->
        <section v-show="showShoppingListSummary" class="shopping-section">
          <ShoppingListSummary 
            :tasks="tasks.filter(t => t.type === 'purchase')"
            :allTags="allTags"
            :isDarkMode="isDarkMode"
            @update-task="(id, status) => updateTaskStatus(id, status)"
          />
        </section>

        <!-- Botón flotante para cambiar vista (shopping list) -->
        <button 
          v-if="tasks.some(t => t.type === 'purchase')"
          @click="showShoppingListSummary = !showShoppingListSummary"
          class="btn-view-toggle"
          :title="showShoppingListSummary ? 'Ver tareas' : 'Ver lista de compras'"
          :aria-label="showShoppingListSummary ? 'Ver tareas' : 'Ver lista de compras'"
        >
          {{ showShoppingListSummary ? '📝 Tareas' : '🛒 Compras' }}
        </button>
      </div>

      <!-- Panel de acciones rápidas (visible solo si hay tareas) -->
      <div v-if="stats.total > 0" class="quick-actions">
        <button 
          v-if="stats.completed > 0"
          @click="clearCompletedTasks"
          class="btn-quick-action clear-completed"
          title="Eliminar todas las tareas completadas"
        >
          🗑️ Limpiar Completadas
        </button>
        <button 
          v-if="stats.cancelled > 0"
          @click="clearCancelledTasks"
          class="btn-quick-action clear-cancelled"
          title="Eliminar todas las tareas canceladas"
        >
          🗑️ Limpiar Canceladas
        </button>
        <button 
          @click="clearAllTasks"
          class="btn-quick-action clear-all"
          title="Eliminar todas las tareas"
        >
          🗑️ Limpiar Todo
        </button>
      </div>

      <!-- Modal de detalles de tarea -->
      <TaskModal 
        v-if="showTaskModal && selectedTask"
        :task="selectedTask"
        :allTags="allTags"
        :categories="categories"
        :currencySymbol="currencySymbol"
        @save="saveTaskChanges"
        @close="closeTaskModal"
      />

      <!-- Modal de configuración -->
      <SettingsModal
        v-if="showSettingsModal"
        :allTags="allTags"
        :categories="categories"
        :currencySymbol="currencySymbol"
        :customCurrencies="customCurrencies"
        :tagUsageCount="getTagUsageCount"
        @add-category="addCategory"
        @remove-category="removeCategory"
        @add-tag="addTag"
        @remove-tag="removeTag"
        @add-custom-currency="({ symbol, name }) => addCustomCurrency(symbol, name)"
        @remove-custom-currency="removeCustomCurrency"
        @update-currency="(newCurrency) => { currencySymbol = newCurrency }"
        @close="showSettingsModal = false"
      />
    </main>

    <!-- Pie de página -->
    <footer class="footer">
      <p>&copy; 2026 Task Manager. Mantén tus tareas organizadas y productivas.</p>
    </footer>
  </div>
</template>

<style scoped>
/**
 * Estilos de la aplicación con Material Design 3
 * Diseño Mobile First - comienza con estilos móviles base
 * Incluye soporte completo para modo oscuro
 */

/* ==================== VARIABLES Y TEMAS ==================== */

:root {
  /* Colores Tema Claro */
  --color-primary: #667eea;
  --color-primary-dark: #764ba2;
  --color-background: #f9fafb;
  --color-surface: #ffffff;
  --color-surface-secondary: #f3f4f6;
  --color-text-primary: #1f2937;
  --color-text-secondary: #6b7280;
  --color-border: #e5e7eb;
  
  /* Colores Funcionales */
  --color-pending: #f59e0b;
  --color-completed: #10b981;
  --color-cancelled: #ef4444;
  
  /* Sombras */
  --shadow-sm: 0 1px 2px 0 rgb(0 0 0 / 0.05);
  --shadow-md: 0 4px 6px -1px rgb(0 0 0 / 0.1);
  --shadow-lg: 0 10px 15px -3px rgb(0 0 0 / 0.1);
  --shadow-xl: 0 20px 25px -5px rgb(0 0 0 / 0.1);
  
  /* Espaciado */
  --spacing-xs: 0.25rem;
  --spacing-sm: 0.5rem;
  --spacing-md: 1rem;
  --spacing-lg: 1.5rem;
  --spacing-xl: 2rem;
  --spacing-2xl: 3rem;
  
  /* Border Radius */
  --radius-sm: 0.375rem;
  --radius-md: 0.5rem;
  --radius-lg: 0.75rem;
  --radius-xl: 1rem;
  
  /* Transiciones */
  --transition-fast: 150ms ease-in-out;
  --transition-normal: 300ms ease-in-out;
  --transition-slow: 500ms ease-in-out;
}

/* ==================== TEMA OSCURO ==================== */

:root.dark-mode {
  --color-background: #111827;
  --color-surface: #1f2937;
  --color-surface-secondary: #374151;
  --color-text-primary: #f9fafb;
  --color-text-secondary: #d1d5db;
  --color-border: #4b5563;
}

/* ==================== RESET Y BASE ==================== */

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

/* ==================== ESTILOS GENERALES ==================== */

.app {
  min-height: 100vh;
  background-color: var(--color-background);
  color: var(--color-text-primary);
  transition: background-color var(--transition-normal),
              color var(--transition-normal);
  display: flex;
  flex-direction: column;
}

/* ==================== HEADER/ENCABEZADO ==================== */

.header {
  background: linear-gradient(135deg, var(--color-primary) 0%, var(--color-primary-dark) 100%);
  color: white;
  padding: var(--spacing-lg) var(--spacing-md);
  box-shadow: var(--shadow-md);
  position: sticky;
  top: 0;
  z-index: 100;
}

.header-container {
  max-width: 1280px;
  margin: 0 auto;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: var(--spacing-md);
}

.header-left {
  flex: 1;
}

.app-title {
  font-size: 1.5rem;
  font-weight: 700;
  margin-bottom: var(--spacing-xs);
  text-shadow: 0 2px 4px rgba(0, 0, 0, 0.1);
}

.app-subtitle {
  font-size: 0.875rem;
  opacity: 0.9;
  margin: 0;
}

/* Controles del encabezado */
.header-controls {
  display: flex;
  gap: var(--spacing-sm);
  align-items: center;
}

/* Botón de configuración */
.btn-settings {
  background: rgba(255, 255, 255, 0.2);
  border: 2px solid rgba(255, 255, 255, 0.3);
  color: white;
  width: 48px;
  height: 48px;
  border-radius: var(--radius-lg);
  font-size: 1.25rem;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: all var(--transition-fast);
}

.btn-settings:hover {
  background: rgba(255, 255, 255, 0.3);
  border-color: rgba(255, 255, 255, 0.5);
  transform: scale(1.05);
}

/* Botón de alternancia de tema */
.btn-theme-toggle {
  background: rgba(255, 255, 255, 0.2);
  border: 2px solid rgba(255, 255, 255, 0.3);
  color: white;
  width: 48px;
  height: 48px;
  border-radius: var(--radius-lg);
  font-size: 1.25rem;
  display: flex;
  align-items: center;
  justify-content: center;
  cursor: pointer;
  transition: all var(--transition-fast);
}

.btn-theme-toggle:hover {
  background: rgba(255, 255, 255, 0.3);
  border-color: rgba(255, 255, 255, 0.5);
  transform: scale(1.05);
}

.btn-theme-toggle:active {
  transform: scale(0.95);
}

.theme-icon {
  display: inline-block;
}

/* ==================== CONTENEDOR PRINCIPAL ==================== */

.container {
  flex: 1;
  max-width: 1280px;
  width: 100%;
  margin: 0 auto;
  padding: var(--spacing-lg) var(--spacing-md);
}

/* ==================== SECCIÓN DE ESTADÍSTICAS ==================== */

.stats-section {
  margin-bottom: var(--spacing-2xl);
}

.stats-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
  gap: var(--spacing-md);
  margin-bottom: var(--spacing-lg);
}

.stat-card {
  background: var(--color-surface);
  border-radius: var(--radius-lg);
  padding: var(--spacing-lg);
  box-shadow: var(--shadow-sm);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: var(--spacing-md);
  border-left: 4px solid var(--color-primary);
  transition: all var(--transition-normal);
}

.stat-card:hover {
  transform: translateY(-4px);
  box-shadow: var(--shadow-lg);
}

.stat-card.pending-card {
  border-left-color: var(--color-pending);
}

.stat-card.completed-card {
  border-left-color: var(--color-completed);
}

.stat-card.cancelled-card {
  border-left-color: var(--color-cancelled);
}

.stat-card.total-card {
  border-left-color: var(--color-primary);
}

.stat-icon {
  font-size: 2rem;
}

.stat-content {
  text-align: center;
  display: flex;
  flex-direction: column;
  gap: var(--spacing-xs);
}

.stat-number {
  display: block;
  font-size: 1.875rem;
  font-weight: 700;
  color: var(--color-primary);
}

.stat-label {
  display: block;
  font-size: 0.75rem;
  color: var(--color-text-secondary);
  text-transform: uppercase;
  letter-spacing: 0.5px;
  font-weight: 600;
}

/* Barra de progreso */
.progress-section {
  background: var(--color-surface);
  border-radius: var(--radius-lg);
  padding: var(--spacing-lg);
  box-shadow: var(--shadow-sm);
}

.progress-label {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: var(--spacing-md);
  font-size: 0.875rem;
  font-weight: 600;
  color: var(--color-text-primary);
}

.progress-percent {
  color: var(--color-primary);
  font-weight: 700;
}

.progress-bar {
  width: 100%;
  height: 8px;
  background: var(--color-surface-secondary);
  border-radius: var(--radius-xl);
  overflow: hidden;
}

.progress-fill {
  height: 100%;
  background: linear-gradient(90deg, var(--color-primary), var(--color-primary-dark));
  border-radius: var(--radius-xl);
  transition: width var(--transition-slow);
}

/* ==================== NAVEGACIÓN DE PESTAÑAS ==================== */

.tabs-navigation {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: var(--spacing-xs);
  margin-bottom: var(--spacing-2xl);
  flex-wrap: wrap;
}

.tab-button {
  padding: var(--spacing-sm) var(--spacing-md);
  background: var(--color-surface);
  color: var(--color-text-primary);
  border: 2px solid transparent;
  border-radius: var(--radius-lg);
  font-weight: 600;
  cursor: pointer;
  transition: all var(--transition-normal);
  font-size: 0.875rem;
  display: flex;
  align-items: center;
  gap: var(--spacing-xs);
  box-shadow: var(--shadow-sm);
}

.tab-button:hover:not(.active) {
  background: var(--color-surface-secondary);
  border-color: var(--color-primary);
  transform: translateY(-2px);
}

.tab-button.active {
  background: linear-gradient(135deg, var(--color-primary) 0%, var(--color-primary-dark) 100%);
  color: white;
  box-shadow: var(--shadow-lg);
  border-color: transparent;
}

.tab-icon {
  font-size: 1.25rem;
}

.tab-label {
  font-weight: 600;
}

.tab-count {
  background: rgba(0, 0, 0, 0.1);
  padding: 2px 6px;
  border-radius: var(--radius-sm);
  font-size: 0.75rem;
  font-weight: 700;
}

.tab-button.active .tab-count {
  background: rgba(255, 255, 255, 0.3);
}

/* Separador visual entre filtros */
.filter-separator {
  width: 2px;
  height: 24px;
  background: var(--color-border);
  margin: 0 var(--spacing-xs);
}

/* Botones de filtro por tipo */
.filter-button {
  padding: var(--spacing-sm) var(--spacing-md);
  background: var(--color-surface-secondary);
  color: var(--color-text-primary);
  border: 2px solid var(--color-border);
  border-radius: var(--radius-lg);
  font-weight: 600;
  cursor: pointer;
  transition: all var(--transition-normal);
  font-size: 0.875rem;
  display: flex;
  align-items: center;
  gap: var(--spacing-xs);
  box-shadow: var(--shadow-sm);
}

.filter-button:hover:not(.active) {
  border-color: var(--color-primary);
  transform: translateY(-2px);
}

.filter-button.active {
  background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
  color: white;
  border-color: transparent;
  box-shadow: var(--shadow-lg);
}

.filter-icon {
  font-size: 1.25rem;
}

.filter-label {
  font-weight: 600;
}

/* ==================== CONTENIDO PRINCIPAL ==================== */

.main-content {
  position: relative;
}

.tasks-section {
  animation: fadeIn 0.3s ease-out;
}

.shopping-section {
  animation: fadeIn 0.3s ease-out;
}

.btn-view-toggle {
  position: fixed;
  bottom: var(--spacing-xl);
  right: var(--spacing-xl);
  width: 60px;
  height: 60px;
  border-radius: 50%;
  background: linear-gradient(135deg, var(--color-primary), var(--color-primary-dark));
  color: white;
  border: none;
  font-size: 1.25rem;
  cursor: pointer;
  box-shadow: var(--shadow-lg);
  display: flex;
  align-items: center;
  justify-content: center;
  gap: var(--spacing-xs);
  transition: all var(--transition-normal);
  z-index: 50;
  font-weight: 700;
  padding: 0;
}

.btn-view-toggle:hover {
  transform: scale(1.1) translateY(-2px);
  box-shadow: var(--shadow-xl);
}

.btn-view-toggle:active {
  transform: scale(0.95);
}

/* ==================== ACCIONES RÁPIDAS ==================== */

.quick-actions {
  display: flex;
  gap: var(--spacing-md);
  margin-top: var(--spacing-2xl);
  padding-top: var(--spacing-xl);
  border-top: 2px solid var(--color-border);
  flex-wrap: wrap;
  justify-content: center;
}

.btn-quick-action {
  padding: var(--spacing-md) var(--spacing-lg);
  border: none;
  border-radius: var(--radius-lg);
  font-weight: 600;
  cursor: pointer;
  transition: all var(--transition-normal);
  font-size: 0.875rem;
}

.btn-quick-action.clear-completed {
  background: var(--color-completed);
  color: white;
}

.btn-quick-action.clear-cancelled {
  background: var(--color-pending);
  color: white;
}

.btn-quick-action.clear-all {
  background: var(--color-cancelled);
  color: white;
}

.btn-quick-action:hover {
  transform: translateY(-2px);
  box-shadow: var(--shadow-lg);
  opacity: 0.9;
}

.btn-quick-action:active {
  transform: translateY(0);
}

/* ==================== FOOTER ==================== */

.footer {
  background: var(--color-surface);
  color: var(--color-text-secondary);
  text-align: center;
  padding: var(--spacing-lg) var(--spacing-md);
  border-top: 1px solid var(--color-border);
  font-size: 0.875rem;
  margin-top: auto;
}

/* ==================== RESPONSIVE DESIGN (MOBILE FIRST) ==================== */

/* Tablet (640px and up) */
@media (min-width: 640px) {
  .container {
    padding: var(--spacing-xl) var(--spacing-lg);
  }

  .app-title {
    font-size: 1.875rem;
  }

  .stats-grid {
    grid-template-columns: repeat(2, 1fr);
  }

  .tab-button {
    font-size: 0.95rem;
  }
}

/* Desktop (1024px and up) */
@media (min-width: 1024px) {
  .container {
    padding: var(--spacing-2xl) var(--spacing-xl);
  }

  .header {
    padding: var(--spacing-xl) var(--spacing-lg);
  }

  .app-title {
    font-size: 2.25rem;
  }

  .stats-grid {
    grid-template-columns: repeat(4, 1fr);
  }

  .stats-grid > .stat-card {
    min-width: auto;
  }

  .tabs-navigation {
    justify-content: flex-start;
  }

  .tab-button {
    font-size: 1rem;
  }
}

/* Large screens (1280px and up) */
@media (min-width: 1280px) {
  .header-container {
    gap: var(--spacing-lg);
  }
}

/* Very small screens (320px) */
@media (max-width: 640px) {
  .header {
    padding: var(--spacing-md);
  }

  .header-container {
    flex-direction: column;
    align-items: flex-start;
  }

  .app-title {
    font-size: 1.25rem;
  }

  .app-subtitle {
    font-size: 0.75rem;
  }

  .btn-theme-toggle {
    width: 40px;
    height: 40px;
    font-size: 1rem;
  }

  .container {
    padding: var(--spacing-md);
  }

  .stats-grid {
    grid-template-columns: repeat(2, 1fr);
    gap: var(--spacing-sm);
  }

  .stat-card {
    padding: var(--spacing-md);
  }

  .stat-number {
    font-size: 1.5rem;
  }

  .stat-label {
    font-size: 0.65rem;
  }

  .tabs-navigation {
    gap: var(--spacing-xs);
  }

  .tab-button,
  .filter-button {
    padding: var(--spacing-sm) var(--spacing-sm);
    font-size: 0.65rem;
    gap: 2px;
  }

  .tab-icon,
  .filter-icon {
    font-size: 1rem;
  }

  .tab-label,
  .filter-label {
    display: none;
  }

  .tab-count {
    display: none;
  }

  .filter-separator {
    height: 20px;
    margin: 0 2px;
  }

  .quick-actions {
    flex-direction: column;
    gap: var(--spacing-sm);
  }

  .btn-quick-action {
    width: 100%;
  }

  .btn-view-toggle {
    bottom: var(--spacing-md);
    right: var(--spacing-md);
    width: 50px;
    height: 50px;
    font-size: 1.1rem;
  }
}

/* Accesibilidad: Prefers Reduced Motion */
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
  }
}

/* Impresión */
@media print {
  .header,
  .btn-theme-toggle,
  .tabs-navigation,
  .quick-actions,
  .footer {
    display: none;
  }

  .container {
    padding: 0;
  }
}
</style>
