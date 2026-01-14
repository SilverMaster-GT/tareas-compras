<script setup>
/**
 * @fileoverview Modal de Configuración para gestionar tags, categorías y preferencias
 * Permite editar moneda, gestionar tags y categorías
 * 
 * @component SettingsModal
 * @author Task Manager Development Team
 * @version 1.0.0
 */

import { ref, computed } from 'vue'

const props = defineProps({
  allTags: {
    type: Array,
    default: () => []
  },
  categories: {
    type: Array,
    default: () => []
  },
  currencySymbol: {
    type: String,
    default: '$'
  },
  customCurrencies: {
    type: Array,
    default: () => []
  },
  tagUsageCount: {
    type: Function,
    default: () => 0
  }
})

const emit = defineEmits(['save', 'close', 'add-category', 'remove-category', 'update-currency', 'add-tag', 'remove-tag', 'add-custom-currency', 'remove-custom-currency'])

const newCategory = ref('')
const newCurrencySymbol = ref(props.currencySymbol)
const newTag = ref('')
const newCustomCurrencySymbol = ref('')
const newCustomCurrencyName = ref('')
const activeTab = ref('general')

const currencyOptions = [
  { symbol: '$', name: 'Dólar' },
  { symbol: '€', name: 'Euro' },
  { symbol: '£', name: 'Libra' },
  { symbol: '¥', name: 'Yen' },
  { symbol: '₡', name: 'Colón' },
  { symbol: '₲', name: 'Guaraní' },
  { symbol: '₱', name: 'Peso' },
  { symbol: 'Bs', name: 'Bolívares' }
]

const addNewCategory = () => {
  const trimmed = newCategory.value.trim().toLowerCase()
  if (trimmed && !props.categories.includes(trimmed)) {
    emit('add-category', trimmed)
    newCategory.value = ''
  }
}

const removeCategory = (category) => {
  emit('remove-category', category)
}

const addNewTag = () => {
  const trimmed = newTag.value.trim().toLowerCase()
  if (trimmed && !props.allTags.includes(trimmed)) {
    emit('add-tag', trimmed)
    newTag.value = ''
  }
}

const removeTagAction = (tag) => {
  if (props.tagUsageCount(tag) === 0) {
    emit('remove-tag', tag)
  } else {
    console.warn('No se puede eliminar el tag. Hay compras asociadas.')
  }
}

const addNewCustomCurrency = () => {
  const symbol = newCustomCurrencySymbol.value.trim()
  const name = newCustomCurrencyName.value.trim()
  
  if (symbol && name) {
    emit('add-custom-currency', { symbol, name })
    newCustomCurrencySymbol.value = ''
    newCustomCurrencyName.value = ''
  }
}

const removeCustomCurrencyAction = (symbol) => {
  emit('remove-custom-currency', symbol)
}

const saveCurrency = () => {
  if (newCurrencySymbol.value !== props.currencySymbol) {
    emit('update-currency', newCurrencySymbol.value)
  }
}

const closeModal = () => {
  emit('close')
}
</script>

<template>
  <!-- Overlay/Fondo del modal -->
  <div class="settings-overlay" @click="closeModal">
    <!-- Contenedor del modal -->
    <div class="settings-content" @click.stop>
      <!-- Encabezado -->
      <div class="settings-header">
        <h2 class="settings-title">⚙️ Configuración</h2>
        <button
          @click="closeModal"
          class="btn-close"
          aria-label="Cerrar"
        >
          ✕
        </button>
      </div>

      <!-- Tabs -->
      <div class="settings-tabs">
        <button
          @click="activeTab = 'general'"
          :class="['tab-btn', { active: activeTab === 'general' }]"
        >
          🔧 General
        </button>
        <button
          @click="activeTab = 'categories'"
          :class="['tab-btn', { active: activeTab === 'categories' }]"
        >
          📁 Categorías
        </button>
        <button
          @click="activeTab = 'tags'"
          :class="['tab-btn', { active: activeTab === 'tags' }]"
        >
          🏷️ Etiquetas
        </button>
      </div>

      <!-- Contenido -->
      <div class="settings-body">
        <!-- Tab: General -->
        <section v-if="activeTab === 'general'" class="settings-section">
          <h3 class="section-title">Moneda Predeterminada</h3>
          <div class="currency-group">
            <label class="setting-label">Símbolo de Moneda</label>
            <select v-model="newCurrencySymbol" class="currency-select">
              <option v-for="curr in currencyOptions" :key="curr.symbol" :value="curr.symbol">
                {{ curr.symbol }} - {{ curr.name }}
              </option>
              <option v-for="curr in customCurrencies" :key="curr.symbol" :value="curr.symbol">
                {{ curr.symbol }} - {{ curr.name }}
              </option>
            </select>
            <button
              @click="saveCurrency"
              :disabled="newCurrencySymbol === currencySymbol"
              class="btn-save"
            >
              Guardar
            </button>
          </div>

          <!-- Monedas Personalizadas -->
          <h3 class="section-title" style="margin-top: var(--spacing-lg);">Monedas Personalizadas</h3>
          
          <!-- Agregar moneda personalizada -->
          <div class="custom-currency-group">
            <div class="add-group">
              <input
                v-model="newCustomCurrencySymbol"
                type="text"
                class="input-field"
                placeholder="Símbolo (ej: ₿, ₹)"
                maxlength="3"
              />
              <input
                v-model="newCustomCurrencyName"
                type="text"
                class="input-field"
                placeholder="Nombre (ej: Bitcoin)"
              />
              <button
                @click="addNewCustomCurrency"
                :disabled="!newCustomCurrencySymbol.trim() || !newCustomCurrencyName.trim()"
                class="btn-add"
              >
                ➕
              </button>
            </div>

            <!-- Lista de monedas personalizadas -->
            <div class="items-list">
              <div
                v-for="curr in customCurrencies"
                :key="curr.symbol"
                class="list-item"
              >
                <span class="item-name">{{ curr.symbol }} - {{ curr.name }}</span>
                <button
                  @click="removeCustomCurrencyAction(curr.symbol)"
                  class="btn-remove"
                  title="Eliminar moneda personalizada"
                >
                  🗑️
                </button>
              </div>
              <div v-if="customCurrencies.length === 0" class="empty-message">
                Sin monedas personalizadas. ¡Crea una!
              </div>
            </div>
          </div>
        </section>

        <!-- Tab: Categorías -->
        <section v-if="activeTab === 'categories'" class="settings-section">
          <h3 class="section-title">Gestionar Categorías</h3>
          
          <!-- Agregar categoría -->
          <div class="add-group">
            <input
              v-model="newCategory"
              type="text"
              class="input-field"
              placeholder="Nueva categoría..."
              @keyup.enter="addNewCategory"
            />
            <button
              @click="addNewCategory"
              :disabled="!newCategory.trim()"
              class="btn-add"
            >
              ➕
            </button>
          </div>

          <!-- Lista de categorías -->
          <div class="items-list">
            <div
              v-for="category in categories"
              :key="category"
              class="list-item"
            >
              <span class="item-name">{{ category }}</span>
              <button
                @click="removeCategory(category)"
                class="btn-remove"
                title="Eliminar categoría"
              >
                🗑️
              </button>
            </div>
            <div v-if="categories.length === 0" class="empty-message">
              No hay categorías. ¡Crea una!
            </div>
          </div>
        </section>

        <!-- Tab: Etiquetas -->
        <section v-if="activeTab === 'tags'" class="settings-section">
          <h3 class="section-title">Gestionar Etiquetas</h3>
          <p class="help-text">Las etiquetas se crean automáticamente cuando asignas una a una compra. Puedes crear nuevas o eliminar las que no tengan compras asociadas.</p>
          
          <!-- Agregar etiqueta -->
          <div class="add-group">
            <input
              v-model="newTag"
              type="text"
              class="input-field"
              placeholder="Nueva etiqueta..."
              @keyup.enter="addNewTag"
            />
            <button
              @click="addNewTag"
              :disabled="!newTag.trim()"
              class="btn-add"
            >
              ➕
            </button>
          </div>

          <!-- Lista de etiquetas -->
          <div class="items-list">
            <div
              v-for="tag in allTags"
              :key="tag"
              class="list-item"
            >
              <span class="item-name">{{ tag }}</span>
              <button
                @click="removeTagAction(tag)"
                class="btn-remove"
                title="Eliminar etiqueta (solo sin compras)"
              >
                🗑️
              </button>
            </div>
            <div v-if="allTags.length === 0" class="empty-message">
              No hay etiquetas aún. ¡Crea una al agregar una compra!
            </div>
          </div>
        </section>
      </div>

      <!-- Pie -->
      <div class="settings-footer">
        <button
          @click="closeModal"
          class="btn-close-footer"
        >
          Cerrar
        </button>
      </div>
    </div>
  </div>
</template>

<style scoped>
/* ==================== OVERLAY ==================== */
.settings-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1001;
  animation: fadeIn 0.3s ease-out;
  padding: var(--spacing-md);
}

@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

/* ==================== CONTENEDOR ==================== */
.settings-content {
  background: var(--color-surface);
  border-radius: var(--radius-xl);
  box-shadow: var(--shadow-xl);
  max-width: 600px;
  width: 100%;
  max-height: 80vh;
  display: flex;
  flex-direction: column;
  animation: slideUp 0.3s ease-out;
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

/* ==================== ENCABEZADO ==================== */
.settings-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: var(--spacing-md) var(--spacing-lg);
  border-bottom: 1px solid var(--color-border);
}

.settings-title {
  font-size: 1.1rem;
  font-weight: 700;
  color: var(--color-text-primary);
  margin: 0;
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

/* ==================== TABS ==================== */
.settings-tabs {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 0;
  border-bottom: 1px solid var(--color-border);
  background: var(--color-surface-secondary);
  padding: 0;
}

.tab-btn {
  padding: var(--spacing-sm) var(--spacing-md);
  border: none;
  background: transparent;
  color: var(--color-text-secondary);
  font-size: 0.9rem;
  font-weight: 600;
  cursor: pointer;
  transition: all var(--transition-normal);
  border-bottom: 3px solid transparent;
}

.tab-btn:hover {
  color: var(--color-text-primary);
  background: var(--color-surface);
}

.tab-btn.active {
  color: var(--color-primary);
  border-bottom-color: var(--color-primary);
  background: var(--color-surface);
}

/* ==================== CONTENIDO ==================== */
.settings-body {
  flex: 1;
  overflow-y: auto;
  padding: var(--spacing-md) var(--spacing-lg);
}

.settings-section {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-md);
}

.section-title {
  font-size: 0.95rem;
  font-weight: 600;
  color: var(--color-text-primary);
  margin: 0 0 var(--spacing-sm) 0;
  padding-bottom: var(--spacing-sm);
  border-bottom: 2px solid var(--color-primary);
}

.setting-label {
  font-size: 0.85rem;
  font-weight: 600;
  color: var(--color-text-secondary);
  text-transform: uppercase;
  letter-spacing: 0.5px;
}

/* ==================== CURRENCY ==================== */
.currency-group {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-sm);
}

.currency-select {
  padding: var(--spacing-sm);
  border: 2px solid var(--color-border);
  border-radius: var(--radius-md);
  background: var(--color-surface);
  color: var(--color-text-primary);
  font-size: 0.9rem;
  cursor: pointer;
  transition: all var(--transition-normal);
}

.currency-select:focus {
  outline: none;
  border-color: var(--color-primary);
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

.btn-save {
  padding: var(--spacing-sm) var(--spacing-md);
  border: none;
  border-radius: var(--radius-md);
  background: var(--color-primary);
  color: white;
  font-weight: 600;
  cursor: pointer;
  transition: all var(--transition-normal);
}

.btn-save:hover:not(:disabled) {
  background: var(--color-primary-dark);
  transform: translateY(-1px);
  box-shadow: var(--shadow-md);
}

.btn-save:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

/* ==================== AGREGAR ITEM ==================== */
.add-group {
  display: flex;
  gap: var(--spacing-sm);
  margin-bottom: var(--spacing-md);
}

.input-field {
  flex: 1;
  padding: var(--spacing-sm);
  border: 2px solid var(--color-border);
  border-radius: var(--radius-md);
  background: var(--color-surface);
  color: var(--color-text-primary);
  font-size: 0.9rem;
  transition: all var(--transition-normal);
}

.input-field:focus {
  outline: none;
  border-color: var(--color-primary);
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

.btn-add {
  width: 44px;
  height: 44px;
  padding: var(--spacing-xs);
  border: 2px solid var(--color-border);
  border-radius: var(--radius-md);
  background: var(--color-surface-secondary);
  color: var(--color-text-primary);
  font-size: 1.2rem;
  cursor: pointer;
  transition: all var(--transition-normal);
  display: flex;
  align-items: center;
  justify-content: center;
}

.btn-add:hover:not(:disabled) {
  background: var(--color-primary);
  color: white;
  border-color: var(--color-primary);
}

.btn-add:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

/* ==================== LISTA DE ITEMS ==================== */
.items-list {
  display: flex;
  flex-direction: column;
  gap: var(--spacing-sm);
  max-height: 300px;
  overflow-y: auto;
  padding: var(--spacing-sm);
  background: var(--color-surface-secondary);
  border-radius: var(--radius-md);
  border: 1px solid var(--color-border);
}

.list-item {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: var(--spacing-sm) var(--spacing-md);
  background: var(--color-surface);
  border-radius: var(--radius-md);
  transition: all var(--transition-normal);
}

.list-item:hover:not(.read-only) {
  background: var(--color-surface-secondary);
}

.list-item.read-only {
  cursor: default;
  opacity: 0.8;
}

.item-name {
  font-size: 0.9rem;
  color: var(--color-text-primary);
  font-weight: 500;
}

.tag-usage {
  font-size: 0.75rem;
  color: var(--color-text-secondary);
}

.btn-remove {
  background: transparent;
  border: none;
  color: #ef4444;
  font-size: 1rem;
  cursor: pointer;
  transition: all var(--transition-normal);
  padding: var(--spacing-xs);
}

.btn-remove:hover {
  transform: scale(1.2);
}

.empty-message {
  text-align: center;
  padding: var(--spacing-md);
  color: var(--color-text-secondary);
  font-size: 0.85rem;
  font-style: italic;
}

.help-text {
  font-size: 0.85rem;
  color: var(--color-text-secondary);
  margin: 0 0 var(--spacing-md) 0;
  font-style: italic;
}

/* ==================== PIE ==================== */
.settings-footer {
  padding: var(--spacing-md) var(--spacing-lg);
  border-top: 1px solid var(--color-border);
  display: flex;
  justify-content: flex-end;
}

.btn-close-footer {
  padding: var(--spacing-sm) var(--spacing-lg);
  border: none;
  border-radius: var(--radius-md);
  background: var(--color-surface-secondary);
  color: var(--color-text-primary);
  font-weight: 600;
  cursor: pointer;
  transition: all var(--transition-normal);
}

.btn-close-footer:hover {
  background: var(--color-border);
}

/* ==================== RESPONSIVE ==================== */
/* ==================== MONEDAS PERSONALIZADAS ==================== */
.custom-currency-group {
  margin-top: var(--spacing-md);
}

/* ==================== RESPONSIVE ==================== */
@media (max-width: 640px) {
  .settings-content {
    max-height: 90vh;
  }

  .settings-tabs {
    grid-template-columns: 1fr;
  }

  .tab-btn {
    border-bottom: 2px solid transparent;
    border-right: 3px solid transparent;
  }

  .tab-btn.active {
    border-bottom: none;
    border-right-color: var(--color-primary);
  }

  .add-group {
    flex-direction: column;
  }

  .input-field {
    width: 100%;
  }
}
</style>
