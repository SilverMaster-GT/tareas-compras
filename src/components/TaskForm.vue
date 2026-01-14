<script setup>
/**
 * @fileoverview Componente de formulario para agregar nuevas tareas
 * Proporciona una interfaz intuitiva y accesible para que los usuarios
 * agreguen nuevas tareas a la aplicación
 * 
 * @component TaskForm
 * @example
 * // Uso en componente padre
 * <TaskForm @add-task="handleAddTask" />
 * 
 * @emits add-task - Emitido cuando se agrega una nueva tarea con el nombre
 * 
 * @author Task Manager Development Team
 * @version 1.1.0
 */

import { ref } from 'vue'

/**
 * Define los eventos que este componente emite hacia el padre
 * add-task: Se emite con el nombre de la tarea cuando se agrega correctamente
 * @type {Array<string>}
 */
const emit = defineEmits(['add-task'])

/**
 * Almacena el valor actual del input de la tarea
 * @type {Ref<string>}
 */
const taskInput = ref('')

/**
 * Indica si el formulario está siendo enviado (para deshabilitar botón)
 * @type {Ref<boolean>}
 */
const isSubmitting = ref(false)

/**
 * Valida si el nombre de la tarea es válido
 * Requisitos:
 * - No debe estar vacío
 * - No debe ser solo espacios en blanco
 * - Debe tener al menos 1 carácter no-espacial
 * 
 * @function
 * @returns {boolean} true si el nombre es válido, false en caso contrario
 * 
 * @example
 * isValidTaskName() // true si taskInput.value tiene contenido válido
 */
const isValidTaskName = () => {
  return taskInput.value.trim().length > 0
}

/**
 * Obtiene un mensaje de error si la tarea no es válida
 * Se utiliza para proporcionar feedback al usuario
 * 
 * @function
 * @returns {string} Mensaje de error o string vacío si es válido
 */
const getValidationMessage = () => {
  if (taskInput.value.length === 0) {
    return 'Por favor, ingresa una tarea'
  }
  if (taskInput.value.trim().length === 0) {
    return 'La tarea no puede contener solo espacios'
  }
  return ''
}

/**
 * Agrega una nueva tarea
 * Valida el contenido, emite el evento y limpia el formulario
 * Incluye retroalimentación visual del usuario
 * 
 * @function
 * @async
 * @returns {Promise<void>}
 * 
 * @example
 * // Llamado por el botón "Agregar"
 * addTask()
 */
const addTask = async () => {
  // Validación del input
  if (!isValidTaskName()) {
    // Mostrar feedback visual (podría mejorar con toast notification)
    console.warn('Tarea inválida:', getValidationMessage())
    return
  }

  // Prevenir doble envío
  isSubmitting.value = true

  try {
    // Simular pequeño delay para mejor UX (opcional)
    await new Promise(resolve => setTimeout(resolve, 100))

    // Emitir evento al padre con el nombre de la tarea
    emit('add-task', taskInput.value.trim())

    // Limpiar el input
    taskInput.value = ''

    // Log para debugging
    console.log('Tarea agregada exitosamente')
  } catch (error) {
    console.error('Error al agregar tarea:', error)
  } finally {
    isSubmitting.value = false
  }
}

/**
 * Maneja el evento de presionar una tecla en el input
 * Si se presiona Enter, agrega la tarea
 * 
 * @function
 * @param {KeyboardEvent} event - Evento de teclado
 * @returns {void}
 * 
 * @example
 * // Llamado automáticamente por el input
 * @keypress="handleKeypress"
 */
const handleKeypress = (event) => {
  // Agregar tarea si se presiona Enter
  if (event.key === 'Enter' && !isSubmitting.value) {
    event.preventDefault() // Evitar comportamiento por defecto
    addTask()
  }
}

/**
 * Limpia el formulario
 * Útil si el usuario quiere cancelar y empezar de nuevo
 * 
 * @function
 * @returns {void}
 */
const clearForm = () => {
  taskInput.value = ''
}

/**
 * Enfoca automáticamente el input para mejor UX
 * Llamado cuando se monta el componente
 * 
 * @function
 * @returns {void}
 */
const focusInput = () => {
  const input = document.querySelector('.task-input')
  if (input) {
    input.focus()
  }
}
</script>

<template>
  <!-- Contenedor del formulario de tareas -->
  <div class="form-container">
    <!-- Tarjeta del formulario con estilos Material Design -->
    <div class="form-card">
      <!-- Encabezado del formulario -->
      <div class="form-header">
        <h2 class="form-title">Agregar Nueva Tarea</h2>
        <p class="form-description">Escribe tu tarea y presiona Enter o haz clic en Agregar</p>
      </div>

      <!-- Grupo de input con validación visual -->
      <form class="input-group" @submit.prevent="addTask">
        <!-- Input principal para escribir la tarea -->
        <div class="input-wrapper">
          <input 
            v-model="taskInput"
            @keypress="handleKeypress"
            @blur="taskInput = taskInput"
            type="text" 
            class="task-input"
            placeholder="¿Qué necesitas hacer hoy?"
            aria-label="Nombre de la nueva tarea"
            aria-describedby="task-hint"
            :disabled="isSubmitting"
            maxlength="100"
          />
          
          <!-- Mensaje de validación si existe error -->
          <div 
            v-if="taskInput.length > 0 && !isValidTaskName()"
            class="validation-message error"
            role="alert"
          >
            ⚠️ {{ getValidationMessage() }}
          </div>

          <!-- Hint/ayuda para el usuario -->
          <div id="task-hint" class="input-hint">
            {{ taskInput.length }}/100 caracteres
          </div>
        </div>

        <!-- Botón para agregar la tarea -->
        <button 
          @click="addTask" 
          class="btn-add"
          type="button"
          :disabled="isSubmitting || !isValidTaskName()"
          aria-label="Agregar nueva tarea"
          title="Click para agregar o presiona Enter"
        >
          <span class="btn-icon">➕</span>
          <span class="btn-text">Agregar</span>
        </button>

        <!-- Botón para limpiar el formulario -->
        <button 
          v-if="taskInput.length > 0"
          @click="clearForm" 
          class="btn-clear"
          type="button"
          :disabled="isSubmitting"
          aria-label="Limpiar formulario"
          title="Limpiar el texto ingresado"
        >
          <span class="btn-icon">❌</span>
        </button>
      </form>
    </div>
  </div>
</template>

<style scoped>
/**
 * Estilos del Componente TaskForm
 * Basados en Material Design 3 con enfoque Mobile First
 * Incluye soporte para modo oscuro automático
 */

/* ==================== CONTENEDOR PRINCIPAL ==================== */

.form-container {
  margin-bottom: var(--spacing-2xl);
  animation: slideDown 0.4s ease-out;
}

/* ==================== TARJETA DEL FORMULARIO ==================== */

.form-card {
  background: var(--color-surface);
  padding: var(--spacing-lg) var(--spacing-md);
  border-radius: var(--radius-lg);
  box-shadow: var(--shadow-md);
  border: 1px solid var(--color-border);
}

.form-header {
  margin-bottom: var(--spacing-lg);
}

.form-title {
  font-size: 1.25rem;
  font-weight: 700;
  color: var(--color-text-primary);
  margin-bottom: var(--spacing-sm);
}

.form-description {
  font-size: 0.875rem;
  color: var(--color-text-secondary);
  margin: 0;
}

/* ==================== GRUPO DE INPUT ==================== */

.input-group {
  display: flex;
  gap: var(--spacing-sm);
  flex-wrap: wrap;
}

.input-wrapper {
  flex: 1;
  min-width: 200px;
  display: flex;
  flex-direction: column;
  gap: var(--spacing-xs);
}

/* ==================== INPUT PRINCIPAL ==================== */

.task-input {
  width: 100%;
  padding: var(--spacing-md) var(--spacing-md);
  border: 2px solid var(--color-border);
  border-radius: var(--radius-md);
  font-size: 1rem;
  min-height: 48px;
  background: var(--color-surface);
  color: var(--color-text-primary);
  transition: all var(--transition-normal);
  -webkit-appearance: none;
  appearance: none;
  line-height: 1.5;
}

.task-input::placeholder {
  color: var(--color-text-tertiary);
  opacity: 0.8;
}

.task-input:focus {
  border-color: var(--color-primary);
  box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
}

.task-input:disabled {
  opacity: 0.6;
  cursor: not-allowed;
  background: var(--color-surface-secondary);
}

/* Indicador visual para modo oscuro */
:root.dark-mode .task-input {
  background: var(--color-surface-secondary);
}

/* ==================== RESPONSIVE - MOBILE ==================== */
@media (max-width: 640px) {
  .task-input {
    font-size: 16px; /* Previene zoom en Safari iOS */
    padding: var(--spacing-md) var(--spacing-md);
    min-height: 52px;
  }

  .form-card {
    padding: var(--spacing-md) var(--spacing-md);
  }

  .input-group {
    gap: var(--spacing-xs);
    flex-direction: column;
  }

  .btn-add {
    width: 100%;
    font-size: 1rem;
  }

  .btn-clear {
    width: 100%;
  }
}

/* ==================== VALIDACIÓN ==================== */

.validation-message {
  font-size: 0.75rem;
  padding: var(--spacing-sm) var(--spacing-md);
  border-radius: var(--radius-sm);
  display: flex;
  align-items: center;
  gap: var(--spacing-sm);
}

.validation-message.error {
  background: rgba(239, 68, 68, 0.1);
  color: #dc2626;
  border: 1px solid rgba(239, 68, 68, 0.3);
}

/* ==================== HINT/AYUDA ==================== */

.input-hint {
  font-size: 0.65rem;
  color: var(--color-text-secondary);
  text-align: right;
}

/* ==================== BOTONES ==================== */

.btn-add,
.btn-clear {
  border: none;
  border-radius: var(--radius-md);
  font-weight: 600;
  cursor: pointer;
  transition: all var(--transition-fast);
  font-family: inherit;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: var(--spacing-sm);
  white-space: nowrap;
  min-height: 44px; /* WCAG accesibilidad */
}

/* Botón Agregar */
.btn-add {
  padding: var(--spacing-md) var(--spacing-lg);
  background: linear-gradient(135deg, var(--color-primary) 0%, var(--color-primary-dark) 100%);
  color: white;
  font-size: 0.95rem;
}

.btn-add:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: var(--shadow-lg);
}

.btn-add:active:not(:disabled) {
  transform: translateY(0);
}

.btn-add:disabled {
  opacity: 0.5;
  cursor: not-allowed;
  transform: none;
}

.btn-icon {
  font-size: 1.1rem;
}

.btn-text {
  font-weight: 600;
}

/* Botón Limpiar */
.btn-clear {
  padding: var(--spacing-md);
  background: var(--color-surface-secondary);
  color: var(--color-text-secondary);
  min-width: 44px;
  font-size: 1rem;
}

.btn-clear:hover:not(:disabled) {
  background: var(--color-border);
  color: var(--color-text-primary);
  transform: translateY(-2px);
}

.btn-clear:active:not(:disabled) {
  transform: translateY(0);
}

.btn-clear:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

/* ==================== ANIMACIONES ==================== */

@keyframes slideDown {
  from {
    opacity: 0;
    transform: translateY(-10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* ==================== RESPONSIVE DESIGN (MOBILE FIRST) ==================== */

/* Base: Mobile (320px) */
@media (max-width: 640px) {
  .form-card {
    padding: var(--spacing-md);
  }

  .form-title {
    font-size: 1.125rem;
  }

  .form-description {
    font-size: 0.8rem;
  }

  .input-group {
    gap: var(--spacing-xs);
  }

  .input-wrapper {
    min-width: 150px;
  }

  .btn-add {
    flex: 1;
    min-width: auto;
  }

  .btn-clear {
    margin-left: auto;
  }
}

/* Tablet (640px and up) */
@media (min-width: 640px) {
  .form-card {
    padding: var(--spacing-lg);
  }

  .input-group {
    gap: var(--spacing-md);
  }

  .input-wrapper {
    min-width: 250px;
  }

  .btn-add {
    flex-shrink: 0;
  }
}

/* Desktop (1024px and up) */
@media (min-width: 1024px) {
  .form-card {
    padding: var(--spacing-xl) var(--spacing-lg);
  }

  .form-title {
    font-size: 1.375rem;
  }

  .input-group {
    gap: var(--spacing-lg);
  }

  .input-wrapper {
    min-width: 300px;
  }

  .btn-add {
    min-width: 140px;
  }
}

/* Accesibilidad: Prefers Reduced Motion */
@media (prefers-reduced-motion: reduce) {
  .form-container {
    animation: none;
  }

  .task-input,
  .btn-add,
  .btn-clear {
    transition: none;
  }
}

/* Foco visible para navegación por teclado */
.task-input:focus-visible,
.btn-add:focus-visible,
.btn-clear:focus-visible {
  outline: 2px solid var(--color-primary);
  outline-offset: 2px;
}

/* Modo de impresión */
@media print {
  .form-container {
    display: none;
  }
}
</style>
