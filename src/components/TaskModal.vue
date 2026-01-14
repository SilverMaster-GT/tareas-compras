<script setup>
/**
 * @fileoverview Componente Modal para ver detalles de tarea/compra
 * Permite ver información completa, agregar comentarios,
 * convertir entre tarea y compra, y editar datos de compra
 * 
 * @component TaskModal
 * @example
 * <TaskModal 
 *   v-if="showModal"
 *   :task="selectedTask"
 *   @save="handleSave"
 *   @close="handleClose"
 * />
 * 
 * @emits save - Emitido cuando se guardan cambios en la tarea
 * @emits close - Emitido cuando se cierra el modal
 * 
 * @author Task Manager Development Team
 * @version 1.1.0
 */

import { ref, computed, watch } from 'vue'

/**
 * Define props que el componente recibe del padre
 * @type {Object}
 */
const props = defineProps({
  task: {
    type: Object,
    required: true
  },
  /**
   * Array de todos los tags disponibles para seleccionar
   * @type {Array<string>}
   */
  allTags: {
    type: Array,
    default: () => []
  },
  /**
   * Array de todas las categorías disponibles
   * @type {Array<string>}
   */
  categories: {
    type: Array,
    default: () => []
  },
  /**
   * Símbolo de moneda para mostrar
   * @type {string}
   */
  currencySymbol: {
    type: String,
    default: '$'
  }
})

/**
 * Define los eventos que el componente emite
 * @type {Array<string>}
 */
const emit = defineEmits(['save', 'close'])

/**
 * Copia local de la tarea para editar sin afectar original
 * @type {Ref<Task>}
 */
const editedTask = ref(JSON.parse(JSON.stringify(props.task)))

/**
 * Indica si está en modo edición de compra
 * @type {Ref<boolean>}
 */
const isEditingPurchase = ref(props.task.type === 'purchase')

/**
 * Lista de tags disponibles más el nuevo input
 * @type {Ref<string>}
 */
const newTag = ref('')

/**
 * Vigila cambios en la prop task y actualiza editedTask
 * Asegura que tag sea una string válida para el select
 */
watch(() => props.task, (newTask) => {
  editedTask.value = JSON.parse(JSON.stringify(newTask))
  isEditingPurchase.value = newTask.type === 'purchase'
  // Asegurar que tag sea string vacío si no existe
  if (editedTask.value.tag === undefined || editedTask.value.tag === null) {
    editedTask.value.tag = ''
  }
  // Asegurar que categoría sea string vacío si no existe
  if (editedTask.value.category === undefined || editedTask.value.category === null) {
    editedTask.value.category = ''
  }
  newTag.value = ''
}, { deep: true })

/**
 * Calcula el total automático para compras (cantidad × precio)
 * 
 * @computed
 * @returns {number} Total de la compra
 */
const purchaseTotal = computed(() => {
  if (editedTask.value.type === 'purchase') {
    return (editedTask.value.price || 0) * (editedTask.value.quantity || 1)
  }
  return 0
})

/**
 * Obtiene el label de estado legible
 * 
 * @computed
 * @returns {string} Estado formateado
 */
const statusLabel = computed(() => {
  const labels = {
    pending: 'Pendiente',
    completed: 'Completada',
    cancelled: 'Cancelada'
  }
  return labels[editedTask.value.status] || editedTask.value.status
})

/**
 * Obtiene el ícono de estado
 * 
 * @computed
 * @returns {string} Ícono del estado
 */
const statusIcon = computed(() => {
  const icons = {
    pending: '⏳',
    completed: '✅',
    cancelled: '❌'
  }
  return icons[editedTask.value.status] || '📝'
})

/**
 * Obtiene la clase de color por estado
 * 
 * @computed
 * @returns {string} Clase CSS del estado
 */
const statusClass = computed(() => {
  return `status-${editedTask.value.status}`
})

/**
 * Convierte tarea a compra
 * 
 * @function
 * @returns {void}
 */
const convertToPurchase = () => {
  editedTask.value.type = 'purchase'
  editedTask.value.price = 0
  editedTask.value.quantity = 1
  isEditingPurchase.value = true
}

/**
 * Convierte compra a tarea
 * 
 * @function
 * @returns {void}
 */
const convertToTask = () => {
  editedTask.value.type = 'task'
  editedTask.value.price = undefined
  editedTask.value.quantity = undefined
  editedTask.value.tag = undefined
  isEditingPurchase.value = false
}

/**
 * Agrega un nuevo tag normalizado
 * Normaliza: trim, lowercase, sin duplicados
 * 
 * @function
 * @returns {void}
 */
const addNewTag = () => {
  const trimmedTag = newTag.value.trim().toLowerCase()
  if (trimmedTag && !props.allTags.includes(trimmedTag)) {
    editedTask.value.tag = trimmedTag
    newTag.value = ''
  } else if (trimmedTag) {
    // Si ya existe, simplemente seleccionarlo
    editedTask.value.tag = trimmedTag
    newTag.value = ''
  }
}

/**
 * Cambia el estado de la tarea
 * 
 * @function
 * @param {string} newStatus - Nuevo estado
 * @returns {void}
 */
const changeStatus = (newStatus) => {
  editedTask.value.status = newStatus
  if (newStatus === 'completed' && editedTask.value.type === 'purchase') {
    editedTask.value.purchasedAt = new Date()
  }
}

/**
 * Guarda los cambios y cierra el modal
 * Asegura que las fechas sean objetos Date válidos
 * Normaliza y valida los campos de compra
 * 
 * @function
 * @returns {void}
 */
const saveChanges = () => {
  // Asegurar que las fechas son objetos Date válidos
  const taskToSave = {
    ...editedTask.value,
    createdAt: editedTask.value.createdAt instanceof Date ? editedTask.value.createdAt : new Date(editedTask.value.createdAt),
    completedAt: editedTask.value.completedAt ? (editedTask.value.completedAt instanceof Date ? editedTask.value.completedAt : new Date(editedTask.value.completedAt)) : undefined,
    purchasedAt: editedTask.value.purchasedAt ? (editedTask.value.purchasedAt instanceof Date ? editedTask.value.purchasedAt : new Date(editedTask.value.purchasedAt)) : undefined,
    // Normalizar tag: si está vacío o undefined, asegurarlo como undefined
    tag: editedTask.value.tag && editedTask.value.tag.trim() ? editedTask.value.tag.trim().toLowerCase() : undefined,
    // Normalizar categoría: si está vacío o undefined, asegurarlo como undefined
    category: editedTask.value.category && editedTask.value.category.trim() ? editedTask.value.category.trim().toLowerCase() : undefined
  }
  emit('save', taskToSave)
}

/**
 * Cierra el modal sin guardar
 * 
 * @function
 * @returns {void}
 */
const closeModal = () => {
  emit('close')
}

/**
 * Formatea una fecha para mostrar
 * 
 * @function
 * @param {Date} date - Fecha a formatear
 * @returns {string} Fecha formateada
 */
const formatDate = (date) => {
  if (!date) return 'No definida'
  return new Date(date).toLocaleDateString('es-ES', {
    year: 'numeric',
    month: 'long',
    day: 'numeric',
    hour: '2-digit',
    minute: '2-digit'
  })
}
</script>

<template>
  <!-- Overlay/Fondo del modal -->
  <div class="modal-overlay" @click="closeModal">
    <!-- Contenedor del modal -->
    <div class="modal-content" @click.stop>
      <!-- Encabezado del modal -->
      <div class="modal-header">
        <div class="modal-title-section">
          <span class="modal-status-icon">{{ statusIcon }}</span>
          <h2 class="modal-title">{{ editedTask.name }}</h2>
        </div>
        <button
          @click="closeModal"
          class="btn-close"
          aria-label="Cerrar modal"
          title="Cerrar"
        >
          ✕
        </button>
      </div>

      <!-- Cuerpo del modal con scroll -->
      <div class="modal-body">
        <!-- Tipo y Estado en la misma línea -->
        <section class="modal-section type-state-section">
          <!-- Tipo de Elemento -->
          <div class="control-group">
            <label class="control-label">Tipo</label>
            <div class="type-buttons">
              <button
                @click="convertToTask"
                :class="['type-btn', { active: editedTask.type === 'task' }]"
                :disabled="editedTask.type === 'purchase' && editedTask.price"
                title="Convertir a tarea"
              >
                📝
              </button>
              <button
                @click="convertToPurchase"
                :class="['type-btn', { active: editedTask.type === 'purchase' }]"
                title="Convertir a compra"
              >
                🛒
              </button>
            </div>
          </div>

          <!-- Estado -->
          <div class="control-group">
            <label class="control-label">Estado</label>
            <div class="status-buttons">
              <button
                v-for="status in ['pending', 'completed', 'cancelled']"
                :key="status"
                @click="changeStatus(status)"
                :class="['status-btn-compact', `status-${status}`, { active: editedTask.status === status }]"
                :title="status === 'pending' ? 'Pendiente' : status === 'completed' ? 'Completada' : 'Cancelada'"
              >
                {{ status === 'pending' ? '⏳' : status === 'completed' ? '✅' : '❌' }}
              </button>
            </div>
          </div>
        </section>

        <!-- Fechas -->
        <section class="modal-section dates-section">
          <div class="dates-row">
            <div class="date-item">
              <span class="date-label">Creado:</span>
              <span class="date-value">{{ formatDate(editedTask.createdAt) }}</span>
            </div>
            <div v-if="editedTask.type === 'purchase' && editedTask.purchasedAt" class="date-item">
              <span class="date-label">Comprado:</span>
              <span class="date-value">{{ formatDate(editedTask.purchasedAt) }}</span>
            </div>
          </div>
        </section>

        <p v-if="editedTask.type === 'purchase' && editedTask.price" class="hint-text">
          ℹ️ Tienes un precio asignado. Elimínalo para convertir a tarea.
        </p>

        <!-- Datos de compra (solo si es compra) -->
        <section v-if="editedTask.type === 'purchase'" class="modal-section purchase-section">
          <h3 class="section-title">💰 Detalles de Compra</h3>

          <!-- Precio y Cantidad en una fila -->
          <div style="display: grid; grid-template-columns: 1fr 1fr; gap: var(--spacing-xs);">
            <!-- Precio -->
            <div class="purchase-group">
              <label for="purchase-price" class="input-label">Precio</label>
              <div class="input-with-currency">
                <input
                  id="purchase-price"
                  v-model.number="editedTask.price"
                  type="number"
                  step="0.01"
                  min="0"
                  class="purchase-input"
                  placeholder="0.00"
                  aria-label="Precio unitario"
                />
                <span class="currency">{{ currencySymbol }}</span>
              </div>
            </div>

            <!-- Cantidad -->
            <div class="purchase-group">
              <label for="purchase-quantity" class="input-label">Cantidad</label>
              <input
                id="purchase-quantity"
                v-model.number="editedTask.quantity"
                type="number"
                min="1"
                class="purchase-input"
                placeholder="1"
                aria-label="Cantidad"
              />
            </div>
          </div>

          <!-- Total (calculado automáticamente) - Compacto -->
          <div class="purchase-group total-group">
            <span class="input-label">Total</span>
            <div class="total-value">
              {{ currencySymbol }}{{ purchaseTotal.toFixed(2) }}
            </div>
          </div>

          <!-- Categoría y Etiqueta en una fila -->
          <div style="display: grid; grid-template-columns: 1fr 1fr; gap: var(--spacing-xs);">
            <!-- Categoría con dropdown -->
            <div class="purchase-group">
              <label for="purchase-category" class="input-label">Categoría</label>
              <select
                id="purchase-category"
                :value="editedTask.category || ''"
                @change="(e) => { editedTask.category = e.target.value || undefined }"
                class="tag-select"
                aria-label="Seleccionar categoría"
              >
                <option value="">-- Categoría --</option>
                <option v-for="cat in props.categories" :key="cat" :value="cat">
                  {{ cat }}
                </option>
              </select>
            </div>

            <!-- Etiqueta con dropdown -->
            <div class="purchase-group">
              <label for="purchase-tag" class="input-label">Etiqueta</label>
              <select
                id="purchase-tag"
                :value="editedTask.tag || ''"
                @change="(e) => { editedTask.tag = e.target.value || undefined }"
                class="tag-select"
                aria-label="Seleccionar etiqueta"
              >
                <option value="">-- Etiqueta --</option>
                <option v-for="tag in props.allTags" :key="tag" :value="tag">
                  {{ tag }}
                </option>
              </select>
            </div>
          </div>

          <!-- Input para crear nueva etiqueta -->
          <div class="tag-input-group">
            <input
              v-model="newTag"
              type="text"
              class="purchase-input tag-input"
              placeholder="Nueva etiqueta..."
              @keyup.enter="addNewTag"
              aria-label="Nueva etiqueta"
            />
            <button
              @click="addNewTag"
              :disabled="!newTag.trim()"
              class="btn-add-tag"
              title="Crear etiqueta"
            >
              ➕
            </button>
          </div>
        </section>

        <!-- Notas Personales (al final) -->
        <section class="modal-section">
          <h3 class="section-title">📝 Notas Personales</h3>
          <textarea
            v-model="editedTask.comments"
            class="comments-textarea"
            placeholder="Agrega notas sobre esta tarea/compra (máx. 500 caracteres)"
            maxlength="500"
            rows="3"
            aria-label="Notas personales"
          />
          <span class="char-count">{{ editedTask.comments?.length || 0 }}/500</span>
        </section>
      </div>

      <!-- Pie del modal -->
      <div class="modal-footer">
        <button
          @click="closeModal"
          class="btn-modal btn-secondary"
        >
          Cancelar
        </button>
        <button
          @click="saveChanges"
          class="btn-modal btn-primary"
        >
          Guardar Cambios
        </button>
      </div>
    </div>
  </div>
</template>

<style scoped>
/**
 * Estilos para el Modal de Tareas
 * Basados en Material Design 3 con modal overlay
 */

/* ==================== OVERLAY ==================== */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  animation: fadeIn 0.3s ease-out;
  padding: var(--spacing-md);
}

/* ==================== CONTENEDOR MODAL ==================== */
.modal-content {
  background: var(--color-surface);
  border-radius: var(--radius-xl);
  box-shadow: var(--shadow-xl);
  max-width: 500px;
  width: 100%;
  max-height: 90vh;
  display: flex;
  flex-direction: column;
  animation: slideUp 0.3s ease-out;
}

/* ==================== ENCABEZADO ==================== */
.modal-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: var(--spacing-md) var(--spacing-lg);
  border-bottom: 1px solid var(--color-border);
}

.modal-title-section {
  display: flex;
  gap: var(--spacing-sm);
  align-items: center;
  flex: 1;
}

.modal-status-icon {
  font-size: 1.25rem;
}

.modal-title {
  font-size: 1rem;
  font-weight: 700;
  color: var(--color-text-primary);
  margin: 0;
  word-break: break-word;
  overflow: hidden;
  text-overflow: ellipsis;
  white-space: nowrap;
}

.btn-close {
  background: transparent;
  border: none;
  font-size: 1.5rem;
  cursor: pointer;
  color: var(--color-text-secondary);
  width: 40px;
  height: 40px;
  display: flex;
  align-items: center;
  justify-content: center;
  border-radius: var(--radius-md);
  transition: all var(--transition-normal);
}

.btn-close:hover {
  background: var(--color-surface-secondary);
  color: var(--color-text-primary);
}

/* ==================== CUERPO ==================== */
.modal-body {
  flex: 1;
  overflow-y: auto;
  padding: var(--spacing-md) var(--spacing-lg);
  display: flex;
  flex-direction: column;
  gap: var(--spacing-md);
}

.modal-section {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-sm);
}

.section-title {
  font-size: 0.85rem;
  font-weight: 600;
  color: var(--color-text-primary);
  margin: 0;
  padding-bottom: 0;
  border-bottom: none;
}

/* ==================== INFORMACIÓN ==================== */
.info-group {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-sm);
}

.info-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--spacing-md);
}

.info-item {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-xs);
}

.info-label {
  font-size: 0.75rem;
  font-weight: 600;
  color: var(--color-text-secondary);
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.info-value {
  font-size: 0.95rem;
  color: var(--color-text-primary);
}

/* ==================== CONTROLES TIPO/ESTADO EN LÍNEA ==================== */
.type-state-section {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: var(--spacing-md);
  margin-bottom: 0 !important;
}

.control-group {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-xs);
}

.control-label {
  font-size: 0.75rem;
  font-weight: 600;
  color: var(--color-text-secondary);
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

/* ==================== BOTONES DE TIPO (compacto) ==================== */
.type-buttons {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  gap: var(--spacing-xs);
}

.type-btn {
  padding: var(--spacing-xs) var(--spacing-sm);
  border: 2px solid var(--color-border);
  border-radius: var(--radius-md);
  background: var(--color-surface-secondary);
  color: var(--color-text-primary);
  font-size: 1.1rem;
  cursor: pointer;
  transition: all var(--transition-normal);
  min-height: 36px;
}

.type-btn:hover:not(:disabled) {
  border-color: var(--color-primary);
  background: var(--color-primary);
  color: white;
}

.type-btn.active {
  border-color: var(--color-primary);
  background: var(--color-primary);
  color: white;
}

.type-btn:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

/* ==================== BOTONES DE ESTADO (compacto) ==================== */
.status-buttons {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: var(--spacing-xs);
}

.status-btn-compact {
  padding: var(--spacing-xs) var(--spacing-sm);
  border: 2px solid var(--color-border);
  border-radius: var(--radius-md);
  background: var(--color-surface-secondary);
  color: var(--color-text-primary);
  font-size: 1.1rem;
  cursor: pointer;
  transition: all var(--transition-normal);
  min-height: 36px;
}

.status-btn-compact:hover:not(:disabled) {
  border-color: var(--color-primary);
  background: var(--color-primary);
  color: white;
}

.status-btn-compact.active {
  border-color: var(--color-primary);
  background: var(--color-primary);
  color: white;
}

/* ==================== FECHAS (compacto) ==================== */
.dates-section {
  background: var(--color-surface-secondary);
  padding: var(--spacing-sm);
  border-radius: var(--radius-md);
  margin-bottom: var(--spacing-sm) !important;
}

.dates-row {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-xs);
  font-size: 0.8rem;
}

.date-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.date-label {
  font-weight: 600;
  color: var(--color-text-secondary);
}

.date-value {
  color: var(--color-text-primary);
  text-align: right;
}

/* ==================== COMENTARIOS ==================== */
.comments-textarea {
  width: 100%;
  padding: var(--spacing-md);
  border: 2px solid var(--color-border);
  border-radius: var(--radius-md);
  background: var(--color-surface-secondary);
  color: var(--color-text-primary);
  font-family: inherit;
  font-size: 0.95rem;
  resize: vertical;
  transition: all var(--transition-normal);
}

.comments-textarea:focus {
  outline: none;
  border-color: var(--color-primary);
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

.char-count {
  font-size: 0.75rem;
  color: var(--color-text-secondary);
  text-align: right;
}

.hint-text {
  font-size: 0.8rem;
  color: #f59e0b;
  margin: var(--spacing-sm) 0 0 0;
  padding: var(--spacing-xs) var(--spacing-sm);
  background: rgba(245, 158, 11, 0.1);
  border-radius: var(--radius-md);
}

/* ==================== DATOS DE COMPRA (Compacto) ==================== */
.purchase-section {
  background: var(--color-surface-secondary);
  padding: var(--spacing-sm);
  border-radius: var(--radius-md);
  border-left: 4px solid var(--color-primary);
}

.purchase-group {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-xs);
}

.input-label {
  font-size: 0.75rem;
  font-weight: 600;
  color: var(--color-text-secondary);
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.purchase-input,
.tag-input {
  width: 100%;
  padding: var(--spacing-xs) var(--spacing-sm);
  border: 2px solid var(--color-border);
  border-radius: var(--radius-md);
  background: var(--color-surface);
  color: var(--color-text-primary);
  font-size: 0.9rem;
  transition: all var(--transition-normal);
}

.purchase-input:focus,
.tag-input:focus {
  outline: none;
  border-color: var(--color-primary);
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

.input-with-currency {
  position: relative;
}

.currency {
  position: absolute;
  right: var(--spacing-md);
  top: 50%;
  transform: translateY(-50%);
  color: var(--color-text-secondary);
  font-weight: 600;
}

.purchase-input[type="number"] {
  padding-right: calc(var(--spacing-md) + 20px);
}

.total-group {
  background: var(--color-surface);
  padding: var(--spacing-xs) var(--spacing-sm);
  border-radius: var(--radius-md);
  border: 2px solid var(--color-primary);
}

.total-value {
  font-size: 1.2rem;
  font-weight: 700;
  color: var(--color-primary);
}

/* ==================== TAG SELECT (Compacto) ==================== */
.tag-select {
  width: 100%;
  padding: var(--spacing-xs) var(--spacing-sm);
  border: 2px solid var(--color-border);
  border-radius: var(--radius-md);
  background: var(--color-surface);
  color: var(--color-text-primary);
  font-size: 0.9rem;
  cursor: pointer;
  transition: all var(--transition-normal);
  appearance: none;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12' viewBox='0 0 12 12'%3E%3Cpath fill='%23667eea' d='M1 4l5 5 5-5'/%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: right var(--spacing-md) center;
  padding-right: var(--spacing-2xl);
}

.tag-select:focus {
  outline: none;
  border-color: var(--color-primary);
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

.tag-select option {
  background: var(--color-surface);
  color: var(--color-text-primary);
  padding: var(--spacing-sm);
}

.tag-select option:checked {
  background: var(--color-primary);
  color: white;
}

/* ==================== TAG INPUT ==================== */
.tag-input-group {
  display: flex;
  gap: var(--spacing-sm);
}

.tag-input {
  flex: 1;
}

.btn-add-tag {
  width: 44px;
  height: 44px;
  padding: var(--spacing-md);
  border: 2px solid var(--color-border);
  border-radius: var(--radius-md);
  background: var(--color-surface);
  color: var(--color-text-primary);
  font-size: 1.1rem;
  cursor: pointer;
  transition: all var(--transition-normal);
  display: flex;
  align-items: center;
  justify-content: center;
}

.btn-add-tag:hover:not(:disabled) {
  background: var(--color-primary);
  color: white;
  border-color: var(--color-primary);
}

.btn-add-tag:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.tag-badge {
  background: var(--color-primary);
  color: white;
  padding: var(--spacing-sm) var(--spacing-md);
  border-radius: var(--radius-md);
  font-size: 0.85rem;
  font-weight: 600;
  display: inline-block;
}

.btn-remove-tag {
  width: 32px;
  height: 32px;
  border: none;
  background: transparent;
  color: var(--color-text-secondary);
  cursor: pointer;
  font-size: 1.2rem;
  border-radius: var(--radius-sm);
  transition: all var(--transition-normal);
}

.btn-remove-tag:hover {
  background: var(--color-surface-secondary);
  color: #ef4444;
}

/* ==================== FOOTER ==================== */
.modal-footer {
  display: flex;
  gap: var(--spacing-md);
  padding: var(--spacing-lg);
  border-top: 1px solid var(--color-border);
  justify-content: flex-end;
}

.btn-modal {
  padding: var(--spacing-md) var(--spacing-lg);
  border: none;
  border-radius: var(--radius-md);
  font-size: 0.95rem;
  font-weight: 600;
  cursor: pointer;
  transition: all var(--transition-normal);
  min-height: 44px;
  min-width: 120px;
}

.btn-primary {
  background: linear-gradient(135deg, var(--color-primary) 0%, var(--color-primary-dark) 100%);
  color: white;
}

.btn-primary:hover {
  transform: translateY(-2px);
  box-shadow: var(--shadow-lg);
}

.btn-secondary {
  background: var(--color-surface-secondary);
  color: var(--color-text-primary);
  border: 1px solid var(--color-border);
}

.btn-secondary:hover {
  background: var(--color-border);
}

/* ==================== ANIMACIONES ==================== */
@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

@keyframes slideUp {
  from {
    transform: translateY(20px);
    opacity: 0;
  }
  to {
    transform: translateY(0);
    opacity: 1;
  }
}

/* ==================== RESPONSIVE ==================== */
@media (max-width: 640px) {
  .modal-overlay {
    padding: 0;
  }

  .modal-content {
    max-height: 100vh;
    border-radius: var(--radius-lg) var(--radius-lg) 0 0;
    max-width: none;
  }

  .modal-header {
    padding: var(--spacing-md);
  }

  .modal-body {
    padding: var(--spacing-md);
    gap: var(--spacing-lg);
  }

  .modal-footer {
    flex-direction: column-reverse;
    padding: var(--spacing-md);
  }

  .btn-modal {
    width: 100%;
  }

  .info-row {
    grid-template-columns: 1fr;
  }

  .status-buttons {
    grid-template-columns: 1fr;
  }

  .type-buttons {
    grid-template-columns: 1fr;
  }
}
</style>
