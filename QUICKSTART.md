# 🚀 Quick Start - Task Manager

## ¿Listo para comenzar? 🎉

### 1️⃣ Instalación (2 minutos)

```bash
# Ya está listo - solo abre el proyecto en VS Code
# Las dependencias ya están instaladas en node_modules/
```

### 2️⃣ Desarrollar Localmente

```bash
npm run dev
```

Abre tu navegador en: **http://localhost:5173/**

### 3️⃣ Compilar para Producción

```bash
npm run build
```

Los archivos compilados estarán en la carpeta `dist/`

### 4️⃣ Vista Previa del Build

```bash
npm run preview
```

---

## 📋 Funcionalidades Principales

### ✅ Agregar una Tarea
1. Escribe el nombre de la tarea
2. Presiona **Enter** o haz clic en **➕ Agregar**

### ✅ Cambiar Estado
- **Completar**: Haz clic en **✓ Completar**
- **Cancelar**: Haz clic en **✕ Cancelar**
- **Reactivar**: Haz clic en **↺ Reactivar**

### ✅ Eliminar
- Haz clic en **🗑️ Eliminar** para eliminar individual
- O usa los botones de **Limpiar** para limpiar en lote

### ✅ Cambiar Tema
- Haz clic en **🌙/☀️** en la esquina superior derecha
- El tema se guarda automáticamente

---

## 📂 Estructura Rápida

```
src/
├── App.vue              ← Componente principal
├── components/
│   ├── TaskForm.vue     ← Formulario
│   └── TaskList.vue     ← Lista de tareas
└── style.css            ← Estilos globales
```

---

## 🎨 Personalización

### Cambiar Colores
Edita `/src/style.css` en las variables CSS:

```css
:root {
  --color-primary: #667eea;      /* Color principal */
  --color-pending: #f59e0b;      /* Tareas pendientes */
  --color-completed: #10b981;    /* Tareas completadas */
  --color-cancelled: #ef4444;    /* Tareas canceladas */
}
```

### Cambiar Texto
Edita `/src/App.vue` y `/src/components/TaskForm.vue`

---

## 🌐 Navegadores Soportados

- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+

---

## 💡 Consejos

1. **Datos Persistentes**: Las tareas se guardan automáticamente
2. **Sin Servidor**: Funciona completamente en el navegador
3. **Responsivo**: Abre en móvil, tablet o escritorio
4. **Accesible**: Compatible con lectores de pantalla
5. **Modo Oscuro**: Perfecto para la noche

---

## 📱 Atajos de Teclado

| Tecla | Acción |
|---|---|
| **Enter** | Agregar tarea |
| **Tab** | Navegar elementos |
| **Space** | Activar botón |

---

## 🐛 Troubleshooting

### Problema: "npm: command not found"
**Solución**: Instala Node.js desde [nodejs.org](https://nodejs.org/)

### Problema: "Port 5173 already in use"
**Solución**: Cierra otras instancias o usa:
```bash
npm run dev -- --port 3000
```

### Problema: "Los datos no se guardan"
**Solución**: Activa JavaScript en el navegador

---

## 📚 Documentación Completa

Para documentación detallada, consulta:
- [README.md](README.md) - Guía completa
- [CHANGELOG.md](CHANGELOG.md) - Historial de versiones
- [.github/copilot-instructions.md](.github/copilot-instructions.md) - Instrucciones técnicas

---

## 🚀 Próximos Pasos

### Fácil (1-2 horas)
- [ ] Agregar búsqueda de tareas
- [ ] Agregar categorías
- [ ] Agregar filtro por fecha

### Intermedio (2-4 horas)
- [ ] Guardar en base de datos
- [ ] Agregar autenticación
- [ ] Sincronizar en la nube

### Avanzado (4+ horas)
- [ ] Backend REST API
- [ ] Base de datos SQL
- [ ] Hosting en servidor
- [ ] Notificaciones push

---

## 🎉 ¡Listo para Usar!

Tu aplicación Task Manager está completamente funcional y lista para:
- ✅ Usar en producción
- ✅ Extender con nuevas características
- ✅ Compartir con otros
- ✅ Personalizar según necesites

**¡Happy Task Managing!** 📋🚀

---

**Versión**: 1.1.0  
**Última actualización**: 12 de enero de 2026
