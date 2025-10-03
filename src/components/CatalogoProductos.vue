`<template>
    <div class="catalogo">
        <h1>Catálogo de Productos</h1>
        <button @click="eliminarProducto(1)" style="margin-bottom: 20px; padding: 10px 20px; background-color: #dc3545; color: white; border: none; border-radius: 5px; cursor: pointer;">Eliminar Producto 1</button>

        <div class="productos-grid">
            <TarjetaProducto v-for="producto in productos.filter(p => !productosEliminados.includes(p.id))" :key="producto.id" :id="producto.id"
                :nombre="producto.nombre" :precio="producto.precio" :imagen="producto.imagen" :stock="producto.stock"
                :descripcion="producto.descripcion" @agregar-al-carrito="agregarAlCarrito"
                @ver-detalle="mostrarDetalle">
                <!-- Slot para contenido personalizado -->
                <template v-if="producto.oferta" #oferta>
                    <div class="oferta-tag">¡Oferta Especial!</div>
                </template>
            </TarjetaProducto>
        </div>

        <!-- Componente dinámico para detalles -->
        <component v-if="productoSeleccionado" :is="'DetalleProducto'" :producto="productoSeleccionado"
            @cerrar="cerrarDetalle" />
    </div>
</template>

<script>
import TarjetaProducto from './TarjetaProducto.vue'
import DetalleProducto from './DetalleProducto.vue'

export default {
    name: 'CatalogoProductos',
    components: {
        TarjetaProducto,
        DetalleProducto
    },
    data() {
        return {
            productoSeleccionado: null,
            productosEliminados: [],
            productos: [
                {
                    id: 1,
                    nombre: 'Laptop Pro',
                    precio: 999990,
                    imagen: '/images/laptop.jpg',
                    stock: 5,
                    descripcion: 'Laptop de última generación',
                    oferta: true
                },
                {
                    id: 2,
                    nombre: 'Smartphone X',
                    precio: 699990,
                    imagen: '/images/smartphone.jpg',
                    stock: 0,
                    descripcion: 'Smartphone con cámara profesional',
                    oferta: false
                },
                {
                    id: 3,
                    nombre: 'Tablet Ultra',
                    precio: 499990,
                    imagen: '/images/tablet.jpg',
                    stock: 3,
                    descripcion: 'Tablet perfecta para creativos',
                    oferta: true
                }
            ]
        }
    },
    methods: {
        agregarAlCarrito(id) {
            console.log('Producto agregado al carrito:', id)
            // Aquí iría la lógica para agregar al carrito
        },
        mostrarDetalle(id) {
            this.productoSeleccionado = this.productos.find(p => p.id === id)
        },
        cerrarDetalle() {
            this.productoSeleccionado = null
        },
        eliminarProducto(id) {
            this.productosEliminados.push(id)
        }
    }
}
</script>

<style scoped>
.catalogo {
    padding: 40px 20px;
    max-width: 1200px;
    margin: 0 auto;
    background-color: #f8f9fa;
    min-height: 100vh;
}

.productos-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
    gap: 30px;
    margin-top: 30px;
    justify-items: center;
}

.oferta-tag {
    background-color: #ff4444;
    color: white;
    padding: 5px 10px;
    border-radius: 4px;
    font-weight: bold;
}
</style>`
