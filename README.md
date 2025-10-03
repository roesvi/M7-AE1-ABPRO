# Catálogo de Productos - Aplicación Vue.js

Una aplicación moderna de catálogo de productos desarrollada con Vue.js 3 y Vite, que permite visualizar productos con información detallada, gestionar stock y simular funcionalidades básicas de carrito de compras.

## 🚀 Características

- **Catálogo de Productos**: Visualización en tarjetas responsivas con información completa
- **Modal de Detalle**: Vista detallada de productos con overlay elegante
- **Gestión de Stock**: Indicadores visuales de disponibilidad de productos
- **Sistema de Ofertas**: Etiquetas especiales para productos en oferta
- **Diseño Responsivo**: Adaptable a diferentes tamaños de pantalla
- **Interfaz Moderna**: Animaciones suaves y diseño atractivo con gradientes

## 📋 Funcionalidades

### Componentes Principales

- **CatalogoProductos.vue**: Componente principal que gestiona la lista de productos
- **TarjetaProducto.vue**: Tarjetas individuales con información del producto y acciones
- **DetalleProducto.vue**: Modal overlay para ver detalles completos del producto

### Características Técnicas

- **Vue 3** con Composition API y `<script setup>`
- **Vite** como herramienta de construcción
- **Componentes con Slots** para contenido personalizado
- **Props y Eventos** para comunicación entre componentes
- **Estilos CSS modernos** con gradientes y animaciones
- **Ciclos de Vida** con logs en consola para seguimiento del desarrollo

## 🛠️ Instalación y Uso

### Prerrequisitos

- Node.js (versión 16 o superior)
- npm o yarn

### Instalación

1. Clona el repositorio:
```bash
git clone <url-del-repositorio>
cd actividad_2
```

2. Instala las dependencias:
```bash
npm install
```

3. Ejecuta el servidor de desarrollo:
```bash
npm run dev
```

4. Abre tu navegador y ve a `http://localhost:5173`

### Scripts Disponibles

- `npm run dev` - Inicia el servidor de desarrollo
- `npm run build` - Construye la aplicación para producción
- `npm run preview` - Vista previa de la construcción de producción

## 📁 Estructura del Proyecto

```
actividad_2/
├── public/
│   └── images/          # Imágenes de productos
├── src/
│   ├── assets/          # Recursos estáticos
│   ├── components/      # Componentes Vue
│   │   ├── CatalogoProductos.vue
│   │   ├── DetalleProducto.vue
│   │   └── TarjetaProducto.vue
│   ├── App.vue         # Componente raíz
│   ├── main.js         # Punto de entrada
│   └── style.css       # Estilos globales
├── index.html          # Archivo HTML principal
└── package.json        # Dependencias y scripts
```

## 🎨 Características de Diseño

### Tarjeta de Producto
- Diseño moderno con gradientes y sombras
- Hover effects con animaciones suaves
- Indicadores visuales de stock disponible/agotado
- Botones de acción diferenciados por color

### Modal de Detalle
- Overlay semitransparente para enfoque en el contenido
- Layout responsivo con grid
- Información completa del producto formateada
- Formateo de precios en moneda local (CLP)

## 🔍 Características de Desarrollo y Debugging

### Logs de Ciclos de Vida

Para observar el comportamiento de los componentes durante el desarrollo, la aplicación incluye logs en consola que muestran los ciclos de vida de Vue.js:

- **Created**: Se ejecuta cuando el componente `TarjetaProducto` es creado
- **Mounted**: Se ejecuta cuando el componente es montado en el DOM
- **BeforeUnmount**: Se ejecuta antes de que el componente sea destruido
- **Unmounted**: Se ejecuta cuando el componente es destruido

Para ver estos logs:

1. Abre las herramientas de desarrollador del navegador (F12)
2. Ve a la pestaña "Console"
3. Recarga la página o interactúa con los componentes
4. Observa los mensajes que aparecen cuando se crean, montan o destruyen las tarjetas de producto

Estos logs ayudan a entender el flujo de vida de los componentes y son útiles para debugging durante el desarrollo.

## 🔧 Desarrollo

### Tecnologías Utilizadas

- **Vue 3.5.21**: Framework JavaScript progresivo
- **Vite 7.1.7**: Herramienta de construcción rápida
- **ESLint**: Linting de código (opcional)

### Estilo de Código

- Uso de la Composition API de Vue 3
- Props tipados y validados
- Eventos personalizados para comunicación padre-hijo
- CSS scoped para encapsulación de estilos
- Responsive design con media queries

## 📱 Responsive Design

La aplicación está diseñada para funcionar correctamente en:

- **Desktop**: Layout de 3 columnas en el catálogo
- **Tablet**: Layout adaptable de 2 columnas
- **Móvil**: Layout de columna única con ajustes de espaciado

## 👨‍💻 Autor

**Nombre del Estudiante**
- Curso: Desarrollo de Aplicaciones Front End
- Módulo 7: Frameworks JavaScript Modernos
- Actividad Evaluada 1

## 📄 Licencia

Este proyecto es parte de actividades académicas del curso de Desarrollo de Aplicaciones Front End.

---

**Nota**: Esta aplicación fue desarrollada como parte de actividades prácticas del curso y utiliza datos de ejemplo para fines demostrativos.