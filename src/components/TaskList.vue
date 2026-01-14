<script setup>
/**
 * @fileoverview Componente de listado vertical de tareas/compras
 * Muestra las tareas en un listado vertical scrolleable con colores diferenciados
 * Permite ver detalles al hacer click, cambiar estado y eliminar
 * 
 * @component TaskList
 * @example
 * <TaskList 
 *   :tasks="filteredTasks"
 *   :status="activeTab"
 *   @click-task="handleClickTask"
 *   @update-status="handleUpdateStatus"
 *   @delete-task="handleDeleteTask"
 * />
 * 
 * @props {Array<Task>} tasks - Array de tareas a mostrar
 * @props {string} status - Estado actual ('pending', 'completed', 'cancelled')
 * 
 * @emits click-task - Emitido cuando se hace click en una tarea (abre modal)
 * @emits update-status - Emitido con (taskId, newStatus) para cambiar estado
 * @emits delete-task - Emitido con taskId para eliminar
 * 
 * @author Task Manager Development Team
 * @version 1.1.0
 */

/**
 * Props del componente
 * @type {Object}
 */
const props = defineProps({
  /**
   * Array de tareas a mostrar
   * @type {Array<Task>}
   */
  tasks: {
    type: Array,
    required: true
  },

  /**
   * Estado actual de las tareas
   * @type {String}
   */
  status: {
    type: String,
    required: true
  }
})

/**
 * Emits del componente
 * @type {Array<string>}
 */
const emit = defineEmits(['click-task', 'update-status', 'delete-task'])

/**
 * Obtiene el ícono según el tipo de elemento
 * 
 * @function
 * @param {Task} task - Tarea a evaluar
 * @returns {string} Ícono correspondiente
 */
const getIcon = (task) => {
  if (task.type === 'purchase') return '🛒'
  return '📝'
}

/**
 * Obtiene la clase CSS por tipo
 * 
 * @function
 * @param {Task} task - Tarea a evaluar
 * @returns {string} Clase CSS
 */
const getTypeClass = (task) => {
  return `type-${task.type}`
}

/**
 * Abre el modal al hacer click
 * 
 * @function
 * @param {Task} task - Tarea seleccionada
 * @returns {void}
 */
const openTaskDetail = (task) => {
  emit('click-task', task)
}

/**
 * Actualiza el estado de una tarea
 * 
 * @function
 * @param {number} taskId - ID de la tarea
 * @param {string} newStatus - Nuevo estado
 * @returns {void}
 */
const updateStatus = (taskId, newStatus) => {
  emit('update-status', taskId, newStatus)
}

/**
 * Elimina una tarea
 * 
 * @function
 * @param {number} taskId - ID de la tarea
 * @returns {void}
 */
const deleteTask = (taskId) => {
  if (confirm('¿Estás seguro de que deseas eliminar esta tarea?')) {
    emit('delete-task', taskId)
  }
}

/**
 * Formatea una fecha para mostrar
 * 
 * @function
 * @param {Date} date - Fecha a formatear
 * @returns {string} Fecha formateada
 */
const formatDate = (date) => {
  if (!date) return ''
  return new Date(date).toLocaleDateString('es-ES', {
    year: 'numeric',
    month: 'short',
    day: 'numeric'
  })
}

/**
 * Calcula tiempo relativo desde una fecha
 * 
 * @function
 * @param {Date} date - Fecha a calcular
 * @returns {string} Tiempo relativo
 */
const getTimeAgo = (date) => {
  if (!date) return ''
  const now = new Date()
  const taskDate = new Date(date)
  const diffMs = now - taskDate
  const diffMins = Math.floor(diffMs / 60000)
  const diffHours = Math.floor(diffMins / 60)
  const diffDays = Math.floor(diffHours / 24)

  if (diffMins < 1) return 'hace poco'
  if (diffMins < 60) return `hace ${diffMins}m`
  if (diffHours < 24) return `hace ${diffHours}h`
  if (diffDays < 30) return `hace ${diffDays}d`
  return formatDate(date)
}

/**
 * Obtiene el subtotal de una compra
 * 
 * @function
 * @param {Task} task - Compra
 * @returns {number} Subtotal (cantidad × precio)
 */
const getItemTotal = (task) => {
  if (task.type === 'purchase') {
    return (task.price || 0) * (task.quantity || 1)
  }
  return 0
}
</script>

<template>
  <section class="task-list-container">
    <!-- Listado horizontal de tareas en una línea -->
    <div v-if="tasks.length > 0" class="tasks-list">
      <div
        v-for="task in tasks"
        :key="task.id"
        :class="['task-row', getTypeClass(task), `status-${task.status}`]"
        role="listitem"
      >
        <!-- Ícono -->
        <span class="task-icon" @click="openTaskDetail(task)" :title="`Ver detalles de ${task.name}`">{{ getIcon(task) }}</span>

        <!-- Nombre (clickeable) -->
        <h3 class="task-name" @click="openTaskDetail(task)">{{ task.name }}</h3>

        <!-- Metadatos compactos -->
        <div class="task-metadata">
          <span v-if="task.type === 'purchase' && task.price !== undefined" class="meta-price">
            💰 ${{ task.price.toFixed(2) }}
          </span>
          <span v-if="task.type === 'purchase' && task.quantity" class="meta-qty">
            x{{ task.quantity }}
          </span>
          <span v-if="task.tag" class="meta-tag">
            {{ task.tag }}
          </span>
        </div>

        <!-- Fecha/Tiempo -->
        <div class="task-date">
          <span v-if="task.status === 'pending'">{{ getTimeAgo(task.createdAt) }}</span>
          <span v-else-if="task.status === 'completed' && task.purchasedAt">{{ formatDate(task.purchasedAt) }}</span>
          <span v-else-if="task.status === 'completed'">{{ formatDate(task.completedAt) }}</span>
        </div>

        <!-- Total para compras -->
        <div v-if="task.type === 'purchase'" class="task-total">
          ${{ getItemTotal(task).toFixed(2) }}
        </div>

        <!-- Acciones agrupadas -->
        <div class="task-actions-group" @click.stop>
          <button
            v-if="status === 'pending'"
            @click.stop="updateStatus(task.id, 'completed')"
            class="btn-icon-action"
            :title="`Marcar como ${task.type === 'purchase' ? 'comprado' : 'completado'}`"
          >
            ✅
          </button>

          <button
            v-if="status === 'pending'"
            @click.stop="updateStatus(task.id, 'cancelled')"
            class="btn-icon-action"
            title="Marcar como cancelado"
          >
            ❌
          </button>

          <button
            v-if="status === 'completed' || status === 'cancelled'"
            @click.stop="updateStatus(task.id, 'pending')"
            class="btn-icon-action"
            title="Restaurar a pendiente"
          >
            ↩️
          </button>

          <button
            @click.stop="deleteTask(task.id)"
            class="btn-icon-action btn-delete"
            title="Eliminar"
          >
            🗑️
          </button>
        </div>

        <!-- Estado badge -->
        <div :class="['status-badge', `badge-${task.status}`]" :title="task.status">
          {{ task.status === 'pending' ? '⏳' : task.status === 'completed' ? '✅' : '❌' }}
        </div>
      </div>
    </div>

    <!-- Estado vacío -->
    <div v-else class="empty-state">
      <div class="empty-icon">
        {{ status === 'pending' ? '🎉' : status === 'completed' ? '🏆' : '⚠️' }}
      </div>
      <h3 class="empty-title">
        {{
          status === 'pending'
            ? '¡Sin tareas pendientes!'
            : status === 'completed'
            ? 'Aún no hay tareas completadas'
            : 'Aún no hay tareas canceladas'
        }}
      </h3>
      <p class="empty-message">
        {{
          status === 'pending'
            ? '¡Felicidades! Has completado todas tus tareas.'
            : 'Completa tareas para verlas aquí.'
        }}
      </p>
    </div>
  </section>
</template>

<style scoped>
/**
 * Estilos para Listado Horizontal de Tareas en una Línea
 * Basados en Material Design 3 - Diseño compacto tipo tabla
 */

.task-list-container {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-lg);
}

/* ==================== LISTA HORIZONTAL ==================== */
.tasks-list {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-xs);
}

/* ==================== FILA DE TAREA ==================== */
.task-row {
  display: grid;
  grid-template-columns: 40px 1fr auto auto auto auto 50px;
  gap: var(--spacing-md);
  align-items: center;
  background: var(--color-surface);
  border-radius: var(--radius-lg);
  padding: var(--spacing-md) var(--spacing-lg);
  border-left: 4px solid var(--color-primary);
  box-shadow: var(--shadow-sm);
  transition: all var(--transition-normal);
  animation: slideInLeft 0.3s ease-out;
}

.task-row:hover {
  box-shadow: var(--shadow-md);
  transform: translateX(4px);
}

/* Colores según tipo */
.task-row.type-task {
  border-left-color: #667eea;
}

.task-row.type-purchase {
  border-left-color: #f59e0b;
  background: linear-gradient(to right, rgba(245, 158, 11, 0.02), transparent);
}

/* Colores según estado */
.task-row.status-completed {
  opacity: 0.8;
  border-left-color: #10b981;
}

.task-row.status-cancelled {
  opacity: 0.6;
  border-left-color: #ef4444;
  text-decoration: line-through;
}

/* ==================== ÍCONO ==================== */
.task-icon {
  font-size: 1.5rem;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: transform var(--transition-normal);
}

.task-icon:hover {
  transform: scale(1.2);
}

/* ==================== NOMBRE DE TAREA ==================== */
.task-name {
  margin: 0;
  font-size: 0.95rem;
  font-weight: 600;
  color: var(--color-text-primary);
  cursor: pointer;
  word-break: break-word;
  transition: color var(--transition-fast);
}

.task-name:hover {
  color: var(--color-primary);
  text-decoration: underline;
}

/* ==================== METADATOS COMPACTOS ==================== */
.task-metadata {
  display: flex;
  gap: var(--spacing-sm);
  align-items: center;
  font-size: 0.8rem;
  flex-wrap: wrap;
  min-width: 100px;
}

.meta-price {
  background: rgba(245, 158, 11, 0.1);
  color: #f59e0b;
  padding: 2px 6px;
  border-radius: var(--radius-sm);
  font-weight: 600;
}

.meta-qty {
  background: rgba(102, 126, 234, 0.1);
  color: #667eea;
  padding: 2px 6px;
  border-radius: var(--radius-sm);
}

.meta-tag {
  background: linear-gradient(135deg, var(--color-primary), var(--color-primary-dark));
  color: white;
  padding: 2px 8px;
  border-radius: var(--radius-sm);
  font-weight: 600;
  font-size: 0.75rem;
}

/* ==================== FECHA ==================== */
.task-date {
  font-size: 0.8rem;
  color: var(--color-text-secondary);
  min-width: 80px;
  text-align: center;
  white-space: nowrap;
}

/* ==================== TOTAL ==================== */
.task-total {
  font-size: 0.95rem;
  font-weight: 700;
  color: #f59e0b;
  min-width: 70px;
  text-align: right;
}

/* ==================== ACCIONES AGRUPADAS ==================== */
.task-actions-group {
  display: flex;
  gap: 2px;
  align-items: center;
}

.btn-icon-action {
  width: 32px;
  height: 32px;
  border: none;
  background: transparent;
  color: var(--color-text-primary);
  cursor: pointer;
  font-size: 0.9rem;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: var(--radius-md);
  transition: all var(--transition-fast);
}

.btn-icon-action:hover {
  background: var(--color-surface-secondary);
  transform: scale(1.15);
}

.btn-icon-action:active {
  transform: scale(0.95);
}

.btn-icon-action.btn-delete:hover {
  background: rgba(239, 68, 68, 0.1);
}

/* ==================== ESTADO BADGE ==================== */
.status-badge {
  width: 32px;
  height: 32px;
  border-radius: var(--radius-full);
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 1rem;
}

.badge-pending {
  background: rgba(245, 158, 11, 0.1);
}

.badge-completed {
  background: rgba(16, 185, 129, 0.1);
}

.badge-cancelled {
  background: rgba(239, 68, 68, 0.1);
}

/* ==================== ESTADO VACÍO ==================== */
.empty-state {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: var(--spacing-2xl);
  text-align: center;
  background: var(--color-surface-secondary);
  border-radius: var(--radius-lg);
  border: 2px dashed var(--color-border);
  animation: fadeIn 0.4s ease-out;
}

.empty-icon {
  font-size: 3rem;
  margin-bottom: var(--spacing-md);
  animation: bounce 2s ease-in-out infinite;
}

.empty-title {
  font-size: 1.15rem;
  font-weight: 700;
  color: var(--color-text-primary);
  margin: var(--spacing-sm) 0;
}

.empty-message {
  color: var(--color-text-secondary);
  margin: 0;
  font-size: 0.9rem;
}

/* ==================== ANIMACIONES ==================== */
@keyframes slideInLeft {
  from {
    opacity: 0;
    transform: translateX(-10px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

@keyframes bounce {
  0%, 100% {
    transform: translateY(0);
  }
  50% {
    transform: translateY(-10px);
  }
}

/* ==================== RESPONSIVE - TABLET (640px) ==================== */
@media (max-width: 1024px) {
  .task-row {
    grid-template-columns: 40px 1fr auto auto 40px;
    gap: var(--spacing-sm);
  }

  .task-metadata {
    display: none;
  }

  .task-total {
    min-width: auto;
  }
}

/* ==================== RESPONSIVE - MOBILE (640px) ==================== */
@media (max-width: 640px) {
  .task-row {
    grid-template-columns: 36px 1fr 36px;
    gap: var(--spacing-sm);
    padding: var(--spacing-sm) var(--spacing-md);
  }

  .task-icon {
    font-size: 1.25rem;
  }

  .task-name {
    font-size: 0.9rem;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
  }

  .task-metadata {
    display: none;
  }

  .task-date {
    display: none;
  }

  .task-total {
    display: none;
  }

  .task-actions-group {
    display: none;
  }

  .status-badge {
    width: 28px;
    height: 28px;
    font-size: 0.9rem;
  }
}

/* ==================== ACCESIBILIDAD ==================== */
@media (prefers-reduced-motion: reduce) {
  .task-row,
  .empty-icon {
    animation: none !important;
  }

  .task-row,
  .btn-icon-action {
    transition: none !important;
  }
}

.btn-icon-action:focus-visible {
  outline: 2px solid var(--color-primary);
  outline-offset: 2px;
}

/* ==================== IMPRESIÓN ==================== */
@media print {
  .task-actions-group {
    display: none;
  }

  .task-row {
    break-inside: avoid;
    page-break-inside: avoid;
  }
}
</style>
