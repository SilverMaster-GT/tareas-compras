<script setup>
/**
 * @fileoverview Componente para ver resumen de listas de compra por tag
 * Muestra un resumen tipo factura con todos los artículos y total
 * 
 * @component ShoppingListSummary
 * @example
 * <ShoppingListSummary 
 *   :tasks="allTasks"
 *   :allTags="tags"
 *   @update-task="handleUpdateTask"
 * />
 * 
 * @author Task Manager Development Team
 * @version 1.1.0
 */

import { ref, computed } from 'vue'

/**
 * Define props que el componente recibe
 * @type {Object}
 */
const props = defineProps({
  tasks: {
    type: Array,
    required: true
  },
  allTags: {
    type: Array,
    required: true
  },
  isDarkMode: {
    type: Boolean,
    default: false
  }
})

/**
 * Define eventos que emite
 * @type {Array<string>}
 */
const emit = defineEmits(['update-task'])

/**
 * Tag seleccionado para mostrar resumen
 * @type {Ref<string>}
 */
const selectedTag = ref(props.allTags.length > 0 ? props.allTags[0] : '')

/**
 * Calcula las compras filtradas por tag seleccionado
 * 
 * @computed
 * @returns {Array<Task>} Compras del tag seleccionado
 */
const itemsInTag = computed(() => {
  if (!selectedTag.value) return []
  return props.tasks.filter(t => 
    t.type === 'purchase' && t.tag === selectedTag.value
  )
})

/**
 * Calcula las compras pendientes del tag seleccionado
 * 
 * @computed
 * @returns {Array<Task>} Compras pendientes
 */
const pendingItems = computed(() => {
  return itemsInTag.value.filter(t => t.status === 'pending')
})

/**
 * Calcula las compras completadas del tag seleccionado
 * 
 * @computed
 * @returns {Array<Task>} Compras completadas
 */
const completedItems = computed(() => {
  return itemsInTag.value.filter(t => t.status === 'completed')
})

/**
 * Calcula el total de compras pendientes
 * 
 * @computed
 * @returns {number} Total pendiente
 */
const pendingTotal = computed(() => {
  return pendingItems.value.reduce((sum, item) => {
    return sum + ((item.price || 0) * (item.quantity || 1))
  }, 0)
})

/**
 * Calcula el total de compras completadas
 * 
 * @computed
 * @returns {number} Total completado
 */
const completedTotal = computed(() => {
  return completedItems.value.reduce((sum, item) => {
    return sum + ((item.price || 0) * (item.quantity || 1))
  }, 0)
})

/**
 * Calcula el total general
 * 
 * @computed
 * @returns {number} Gran total
 */
const grandTotal = computed(() => {
  return pendingTotal.value + completedTotal.value
})

/**
 * Cambia el estado de una compra
 * 
 * @function
 * @param {number} taskId - ID de la tarea
 * @param {string} newStatus - Nuevo estado
 * @returns {void}
 */
const updateItemStatus = (taskId, newStatus) => {
  emit('update-task', taskId, newStatus)
}

/**
 * Genera el path SVG para un slice del pie chart
 * 
 * @function
 * @param {number} startAngle - Ángulo inicial en radianes
 * @param {number} endAngle - Ángulo final en radianes
 * @param {number} centerX - Posición X del centro
 * @param {number} radius - Radio del pie chart
 * @returns {string} Path SVG
 */
const generatePiePath = (startAngle, endAngle, centerX, radius) => {
  const centerY = centerX
  const x1 = centerX + radius * Math.cos(startAngle)
  const y1 = centerY + radius * Math.sin(startAngle)
  const x2 = centerX + radius * Math.cos(endAngle)
  const y2 = centerY + radius * Math.sin(endAngle)
  
  const largeArc = endAngle - startAngle > Math.PI ? 1 : 0
  
  return `M ${centerX} ${centerY} L ${x1} ${y1} A ${radius} ${radius} 0 ${largeArc} 1 ${x2} ${y2} Z`
}

/**
 * Formatea un número como moneda
 * 
 * @function
 * @param {number} amount - Cantidad a formatear
 * @returns {string} Cantidad formateada
 */
const formatCurrency = (amount) => {
  return amount.toFixed(2)
}

/**
 * Calcula el subtotal de un artículo
 * 
 * @function
 * @param {Task} item - Artículo
 * @returns {number} Subtotal (cantidad × precio)
 */
const getItemSubtotal = (item) => {
  return (item.price || 0) * (item.quantity || 1)
}

/**
 * Agrupa los items por categoría
 * 
 * @computed
 * @returns {Array<{category: string, count: number, items: Array}>} Items agrupados por categoría
 */
const itemsByCategory = computed(() => {
  const grouped = {}
  itemsInTag.value.forEach(item => {
    const category = item.category || 'Sin categoría'
    if (!grouped[category]) {
      grouped[category] = []
    }
    grouped[category].push(item)
  })
  
  return Object.entries(grouped).map(([category, items]) => ({
    category,
    count: items.length,
    items
  }))
})

/**
 * Colores para el pie chart (Material Design 3)
 * @constant {Array<string>}
 */
const pieColors = [
  '#667eea', // Azul primario
  '#764ba2', // Púrpura
  '#f59e0b', // Naranja
  '#10b981', // Verde
  '#ef4444', // Rojo
  '#8b5cf6', // Violeta
  '#06b6d4', // Cyan
  '#ec4899', // Rosa
  '#14b8a6', // Teal
  '#f97316'  // Orange deep
]

/**
 * Calcula el color para una categoría basado en su índice
 * 
 * @function
 * @param {number} index - Índice de la categoría
 * @returns {string} Color hexadecimal
 */
const getCategoryColor = (index) => {
  return pieColors[index % pieColors.length]
}

/**
 * Calcula los colores del donut según el tema
 * 
 * @computed
 * @returns {Object} Objeto con colores para centroCircle, centerText, centerLabel
 */
const donutColors = computed(() => ({
  centerCircle: props.isDarkMode ? '#2a3f5f' : '#ffffff',
  centerText: props.isDarkMode ? '#ffffff' : '#1f2937',
  centerLabel: props.isDarkMode ? '#9ca3af' : '#6b7280'
}))

/**
 * Calcula los ángulos para dibujar el pie chart
 * 
 * @computed
 * @returns {Array<{category: string, startAngle: number, endAngle: number, percentage: number, color: string}>} Data para dibujar slices
 */
const pieChartData = computed(() => {
  const total = itemsInTag.value.length
  if (total === 0) return []
  
  let currentAngle = -Math.PI / 2 // Comienza en la parte superior
  
  return itemsByCategory.value.map((group, index) => {
    const percentage = (group.count / total) * 100
    const sliceAngle = (group.count / total) * 2 * Math.PI
    const startAngle = currentAngle
    const endAngle = currentAngle + sliceAngle
    
    currentAngle = endAngle
    
    return {
      category: group.category,
      count: group.count,
      percentage: percentage.toFixed(1),
      startAngle,
      endAngle,
      color: getCategoryColor(index)
    }
  })
})
</script>

<template>
  <div class="shopping-summary">
    <!-- Selector de tag -->
    <div class="tag-selector-container">
      <label for="tag-select" class="tag-label">Selecciona una Lista de Compra:</label>
      <select
        id="tag-select"
        v-model="selectedTag"
        class="tag-select"
        aria-label="Seleccionar lista de compra"
      >
        <option value="">-- Selecciona un tag --</option>
        <option v-for="tag in allTags" :key="tag" :value="tag">
          {{ tag }}
        </option>
      </select>
    </div>

    <!-- Contenido del resumen -->
    <div v-if="selectedTag && itemsInTag.length > 0" class="summary-container">
      <!-- Encabezado -->
      <div class="summary-header">
        <h2 class="summary-title">📋 {{ selectedTag }}</h2>
        <span class="item-count">{{ itemsInTag.length }} artículos</span>
      </div>

      <!-- Tabla de resumen tipo factura -->
      <div class="invoice-wrapper">
        <!-- Items pendientes -->
        <div v-if="pendingItems.length > 0" class="invoice-section pending-section">
          <h3 class="section-header">⏳ Pendientes</h3>
          <div class="items-table">
            <div class="table-header">
              <div class="col-name">Artículo</div>
              <div class="col-qty">Cant.</div>
              <div class="col-price">Precio</div>
              <div class="col-subtotal">Subtotal</div>
              <div class="col-action">Acción</div>
            </div>

            <div
              v-for="item in pendingItems"
              :key="item.id"
              class="table-row pending-row"
            >
              <div class="col-name">
                <span class="item-name">{{ item.name }}</span>
              </div>
              <div class="col-qty">{{ item.quantity }}</div>
              <div class="col-price">${{ formatCurrency(item.price) }}</div>
              <div class="col-subtotal">${{ formatCurrency(getItemSubtotal(item)) }}</div>
              <div class="col-action">
                <button
                  @click="updateItemStatus(item.id, 'completed')"
                  class="btn-status completed-btn"
                  title="Marcar como comprado"
                  aria-label="Marcar como comprado"
                >
                  ✅
                </button>
              </div>
            </div>

            <div class="table-total">
              <span class="total-label">Subtotal Pendiente:</span>
              <span class="total-value">${{ formatCurrency(pendingTotal) }}</span>
            </div>
          </div>
        </div>

        <!-- Items completados -->
        <div v-if="completedItems.length > 0" class="invoice-section completed-section">
          <h3 class="section-header">✅ Comprados</h3>
          <div class="items-table">
            <div class="table-header">
              <div class="col-name">Artículo</div>
              <div class="col-qty">Cant.</div>
              <div class="col-price">Precio</div>
              <div class="col-subtotal">Subtotal</div>
              <div class="col-action">Acción</div>
            </div>

            <div
              v-for="item in completedItems"
              :key="item.id"
              class="table-row completed-row"
            >
              <div class="col-name">
                <span class="item-name">{{ item.name }}</span>
              </div>
              <div class="col-qty">{{ item.quantity }}</div>
              <div class="col-price">${{ formatCurrency(item.price) }}</div>
              <div class="col-subtotal">${{ formatCurrency(getItemSubtotal(item)) }}</div>
              <div class="col-action">
                <button
                  @click="updateItemStatus(item.id, 'pending')"
                  class="btn-status pending-btn"
                  title="Marcar como pendiente"
                  aria-label="Marcar como pendiente"
                >
                  ⏳
                </button>
              </div>
            </div>

            <div class="table-total">
              <span class="total-label">Subtotal Comprado:</span>
              <span class="total-value">${{ formatCurrency(completedTotal) }}</span>
            </div>
          </div>
        </div>

        <!-- Total general con Pie Chart -->
        <div class="grand-total-section">
          <div class="grand-total-header">
            <div class="grand-total">
              <span class="total-label">TOTAL GENERAL</span>
              <span class="total-amount">${{ formatCurrency(grandTotal) }}</span>
            </div>
          </div>

          <!-- Pie Chart de Categorías -->
          <div class="pie-chart-container">
            <h4 class="pie-title">📊 Distribución por Categoría</h4>
            <div class="pie-chart-wrapper">
              <!-- SVG Pie Chart -->
              <svg class="pie-chart" viewBox="0 0 200 200" width="180" height="180">
                <!-- Pie slices -->
                <g v-for="(slice, index) in pieChartData" :key="index">
                  <path
                    :d="generatePiePath(slice.startAngle, slice.endAngle, 100, 75)"
                    :fill="slice.color"
                    stroke="#ffffff"
                    stroke-width="1.5"
                    class="pie-slice"
                    :title="`${slice.category}: ${slice.count} (${slice.percentage}%)`"
                  />
                </g>
                
                <!-- Center circle para donut effect -->
                <circle cx="100" cy="100" r="50" :fill="donutColors.centerCircle" />
                
                <!-- Total en el centro -->
                <text x="100" y="95" text-anchor="middle" class="pie-center-text" :fill="donutColors.centerText">
                  {{ itemsInTag.length }}
                </text>
                <text x="100" y="112" text-anchor="middle" class="pie-center-label" :fill="donutColors.centerLabel">
                  artículos
                </text>
              </svg>

              <!-- Leyenda de categorías -->
              <div class="pie-legend">
                <div
                  v-for="(group, index) in itemsByCategory"
                  :key="group.category"
                  class="legend-item"
                >
                  <span class="legend-color" :style="{ backgroundColor: getCategoryColor(index) }"></span>
                  <span class="legend-text">{{ group.category }}: <strong>{{ group.count }}</strong></span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Estado vacío -->
    <div v-else class="empty-state">
      <div class="empty-icon">🛒</div>
      <h3 class="empty-title">Sin Compras</h3>
      <p class="empty-message">
        {{ allTags.length === 0 
          ? 'No tienes listas de compra. ¡Convierte una tarea en compra y asigna un tag!' 
          : 'Selecciona una lista de compra para ver el resumen.'
        }}
      </p>
    </div>
  </div>
</template>

<style scoped>
/**
 * Estilos para el Resumen de Listas de Compra
 * Basados en Material Design 3 - Estilo Factura
 */

.shopping-summary {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-xl);
}

/* ==================== SELECTOR DE TAG ==================== */
.tag-selector-container {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-sm);
  background: var(--color-surface-secondary);
  padding: var(--spacing-lg);
  border-radius: var(--radius-lg);
}

.tag-label {
  font-size: 0.95rem;
  font-weight: 600;
  color: var(--color-text-primary);
}

.tag-select {
  padding: var(--spacing-md);
  border: 2px solid var(--color-border);
  border-radius: var(--radius-md);
  background: var(--color-surface);
  color: var(--color-text-primary);
  font-size: 0.95rem;
  font-weight: 500;
  cursor: pointer;
  transition: all var(--transition-normal);
  -webkit-appearance: none;
  appearance: none;
  background-image: url("data:image/svg+xml;charset=UTF-8,%3csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 24 24' fill='none' stroke='currentColor' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'%3e%3cpolyline points='6 9 12 15 18 9'%3e%3c/polyline%3e%3c/svg%3e");
  background-repeat: no-repeat;
  background-position: right var(--spacing-md) center;
  background-size: 1.5em;
  padding-right: calc(var(--spacing-lg) + 1.5em);
}

.tag-select:focus {
  outline: none;
  border-color: var(--color-primary);
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

/* ==================== CONTENEDOR RESUMEN ==================== */
.summary-container {
  background: var(--color-surface);
  border-radius: var(--radius-lg);
  padding: var(--spacing-lg);
  box-shadow: var(--shadow-md);
  border: 1px solid var(--color-border);
}

.summary-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: var(--spacing-xl);
  padding-bottom: var(--spacing-lg);
  border-bottom: 2px solid var(--color-border);
}

.summary-title {
  font-size: 1.5rem;
  font-weight: 700;
  color: var(--color-text-primary);
  margin: 0;
}

.item-count {
  background: var(--color-primary);
  color: white;
  padding: var(--spacing-sm) var(--spacing-md);
  border-radius: var(--radius-full);
  font-size: 0.85rem;
  font-weight: 600;
}

/* ==================== INVOICE WRAPPER ==================== */
.invoice-wrapper {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-xl);
}

.invoice-section {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-md);
}

.section-header {
  font-size: 1rem;
  font-weight: 700;
  color: var(--color-text-primary);
  margin: 0;
  padding-bottom: var(--spacing-sm);
  border-bottom: 1px solid var(--color-border);
}

.pending-section {
  background: rgba(245, 158, 11, 0.05);
  padding: var(--spacing-lg);
  border-radius: var(--radius-md);
  border-left: 4px solid #f59e0b;
}

.completed-section {
  background: rgba(16, 185, 129, 0.05);
  padding: var(--spacing-lg);
  border-radius: var(--radius-md);
  border-left: 4px solid #10b981;
}

/* ==================== TABLA ==================== */
.items-table {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-md);
  overflow-x: auto;
}

.table-header,
.table-row {
  display: grid;
  grid-template-columns: 2fr 0.5fr 1fr 1fr 1fr;
  gap: var(--spacing-md);
  align-items: center;
  padding: var(--spacing-md);
  border-radius: var(--radius-md);
}

.table-header {
  background: var(--color-surface-secondary);
  font-weight: 700;
  font-size: 0.85rem;
  color: var(--color-text-secondary);
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

.table-row {
  background: var(--color-surface);
  border: 1px solid var(--color-border);
  transition: all var(--transition-normal);
}

.table-row:hover {
  box-shadow: var(--shadow-md);
  transform: translateY(-2px);
}

.pending-row {
  border-left: 3px solid #f59e0b;
}

.completed-row {
  border-left: 3px solid #10b981;
  opacity: 0.85;
}

.col-name,
.col-qty,
.col-price,
.col-subtotal,
.col-action {
  display: flex;
  align-items: center;
}

.item-name {
  font-weight: 500;
  color: var(--color-text-primary);
  word-break: break-word;
}

.col-qty,
.col-price,
.col-subtotal {
  justify-content: flex-end;
  font-weight: 600;
  color: var(--color-text-primary);
}

.col-action {
  justify-content: center;
}

/* ==================== TOTALES ==================== */
.table-total {
  display: grid;
  grid-template-columns: 2fr 0.5fr 1fr 1fr 1fr;
  gap: var(--spacing-md);
  align-items: center;
  padding: var(--spacing-md);
  background: var(--color-surface-secondary);
  border-radius: var(--radius-md);
  border-top: 2px solid var(--color-border);
  font-weight: 700;
}

.total-label {
  grid-column: 1 / 4;
  text-align: right;
  color: var(--color-text-primary);
}

.total-value {
  font-size: 1.15rem;
  color: var(--color-primary);
}

/* ==================== TOTAL GENERAL ==================== */
.grand-total-section {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-lg);
  padding: var(--spacing-lg);
  background: linear-gradient(135deg, var(--color-primary) 0%, var(--color-primary-dark) 100%);
  border-radius: var(--radius-lg);
  color: white;
}

.grand-total-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.grand-total {
  display: flex;
  justify-content: space-between;
  align-items: center;
  width: 100%;
}

.grand-total .total-label {
  font-size: 1rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 1px;
  color: white;
}

.total-amount {
  font-size: 2rem;
  font-weight: 700;
}

/* ==================== PIE CHART ==================== */
.pie-chart-container {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-md);
  background: var(--color-surface);
  padding: var(--spacing-lg);
  border-radius: var(--radius-lg);
  color: var(--color-text-primary);
}

.pie-title {
  margin: 0;
  font-size: 0.95rem;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  color: var(--color-text-secondary);
}

.pie-chart-wrapper {
  display: flex;
  align-items: center;
  gap: var(--spacing-lg);
  justify-content: center;
  flex-wrap: wrap;
}

.pie-chart {
  flex-shrink: 0;
  cursor: pointer;
  filter: drop-shadow(0 2px 4px rgba(0, 0, 0, 0.1));
}

.pie-slice {
  transition: opacity var(--transition-normal), filter var(--transition-normal);
  cursor: pointer;
}

.pie-slice:hover {
  opacity: 0.8;
  filter: drop-shadow(0 4px 8px rgba(0, 0, 0, 0.2));
}

.pie-center-text {
  font-size: 1.5rem;
  font-weight: 700;
  fill: var(--color-text-primary);
}

.pie-center-label {
  font-size: 0.7rem;
  fill: var(--color-text-secondary);
  font-weight: 500;
}

.pie-legend {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-sm);
  min-width: 200px;
}

.legend-item {
  display: flex;
  align-items: center;
  gap: var(--spacing-sm);
  font-size: 0.85rem;
  padding: var(--spacing-xs) var(--spacing-sm);
  border-radius: var(--radius-md);
  transition: all var(--transition-normal);
}

.legend-item:hover {
  background: var(--color-surface-secondary);
}

.legend-color {
  width: 16px;
  height: 16px;
  border-radius: var(--radius-sm);
  flex-shrink: 0;
  border: 2px solid var(--color-border);
}

.legend-text {
  color: var(--color-text-primary);
  flex-grow: 1;
}

/* ==================== BOTONES ESTADO ==================== */
.btn-status {
  width: 40px;
  height: 40px;
  border: none;
  background: transparent;
  font-size: 1.2rem;
  cursor: pointer;
  border-radius: var(--radius-md);
  transition: all var(--transition-normal);
  display: flex;
  align-items: center;
  justify-content: center;
}

.completed-btn:hover {
  background: rgba(16, 185, 129, 0.1);
  transform: scale(1.1);
}

.pending-btn:hover {
  background: rgba(245, 158, 11, 0.1);
  transform: scale(1.1);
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
}

.empty-icon {
  font-size: 3rem;
  margin-bottom: var(--spacing-md);
}

.empty-title {
  font-size: 1.25rem;
  font-weight: 700;
  color: var(--color-text-primary);
  margin: var(--spacing-sm) 0;
}

.empty-message {
  color: var(--color-text-secondary);
  margin: 0;
  max-width: 300px;
  line-height: 1.5;
}

/* ==================== RESPONSIVE ==================== */
@media (max-width: 640px) {
  .summary-header {
    flex-direction: column;
    gap: var(--spacing-md);
    align-items: flex-start;
  }

  .summary-title {
    font-size: 1.25rem;
  }

  .table-header,
  .table-row,
  .table-total {
    grid-template-columns: 1fr 0.7fr 0.7fr;
    gap: var(--spacing-sm);
    padding: var(--spacing-sm);
  }

  .col-name {
    grid-column: 1 / 2;
  }

  .col-qty {
    display: none;
  }

  .col-price {
    grid-column: 2;
  }

  .col-subtotal {
    grid-column: 3;
  }

  .col-action {
    grid-column: 3;
    justify-content: flex-end;
  }

  .table-total {
    grid-template-columns: 1fr 1fr;
  }

  .table-total .total-label {
    grid-column: 1;
    text-align: left;
  }

  .table-total .total-value {
    grid-column: 2;
  }

  .grand-total {
    flex-direction: column;
    gap: var(--spacing-md);
  }

  .total-amount {
    font-size: 1.5rem;
  }

  .invoice-section {
    padding: var(--spacing-md);
  }

  .pie-chart-wrapper {
    flex-direction: column;
    gap: var(--spacing-md);
  }

  .pie-chart {
    width: 150px;
    height: 150px;
  }

  .pie-legend {
    width: 100%;
    min-width: auto;
  }
}
</style>
