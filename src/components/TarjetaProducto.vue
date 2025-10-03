`<template>
    <div class="tarjeta-producto" :class="{ 'sin-stock': !stock }">
        <img :src="imagen" :alt="nombre" class="producto-imagen">
        <div class="producto-info">
            <h3>{{ nombre }}</h3>
            <p class="descripcion">{{ descripcion }}</p>
            <p class="precio">${{ formatearPrecio(precio) }}</p>
            <p class="stock" :style="{ color: stockColor }">
                {{ stock > 0 ? 'Stock disponible: ' + stock : 'Sin stock' }}
            </p>

            <button @click="agregarAlCarrito" :disabled="!stock" class="btn-agregar">
                Agregar al carrito
            </button>

            <button @click="verDetalle" class="btn-detalle">
                Ver detalles
            </button>
        </div>

        <!-- Slot para contenido personalizado -->
        <div class="slot-personalizado">
            <slot name="oferta"></slot>
        </div>
    </div>
</template>

<script>
export default {
    name: 'TarjetaProducto',
    props: {
        id: {
            type: Number,
            required: true
        },
        nombre: {
            type: String,
            required: true
        },
        precio: {
            type: Number,
            required: true
        },
        imagen: {
            type: String,
            required: true
        },
        stock: {
            type: Number,
            default: 0
        },
        descripcion: {
            type: String,
            required: true
        }
    },
    computed: {
        stockColor() {
            return this.stock > 0 ? '#28a745' : '#dc3545'
        }
    },
    methods: {
        formatearPrecio(precio) {
            return precio.toLocaleString('es-CL');
        },
        agregarAlCarrito() {
            this.$emit('agregar-al-carrito', this.id)
        },
        verDetalle() {
            this.$emit('ver-detalle', this.id)
        }
    },
    created() {
        console.log(`Componente TarjetaProducto creado para ${this.nombre}`)
    },
    mounted() {
        console.log(`Componente TarjetaProducto montado para ${this.nombre}`)
    },
    beforeUnmount() {
        console.log('🔥 beforeUnmount ejecutado para:', this.nombre);
    },
    unmounted() {
        console.log('💀 unmounted ejecutado para:', this.nombre);
    }
}
</script>

<style scoped>
.tarjeta-producto {
    border: none;
    border-radius: 16px;
    padding: 0;
    background: linear-gradient(145deg, #ffffff, #f8f9fa);
    box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08), 0 2px 8px rgba(0, 0, 0, 0.06);
    transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
    overflow: hidden;
    max-width: 350px;
    width: 100%;
}

.tarjeta-producto:hover {
    transform: translateY(-8px) scale(1.02);
    box-shadow: 0 12px 40px rgba(0, 0, 0, 0.15), 0 4px 16px rgba(0, 0, 0, 0.1);
}

.sin-stock {
    opacity: 0.6;
    filter: grayscale(20%);
}

.producto-imagen {
    width: 100%;
    height: 220px;
    object-fit: cover;
    border-radius: 0;
    transition: transform 0.3s ease;
}

.tarjeta-producto:hover .producto-imagen {
    transform: scale(1.05);
}

.producto-info {
    padding: 24px;
    background: linear-gradient(to bottom, #ffffff, #fafbfc);
}

.producto-info h3 {
    margin: 0 0 12px 0;
    font-size: 1.4em;
    font-weight: 600;
    color: #2c3e50;
    line-height: 1.3;
}

.descripcion {
    color: #64748b;
    margin: 0 0 16px 0;
    font-size: 0.95em;
    line-height: 1.5;
    min-height: 3em;
}

.precio {
    font-size: 1.5em;
    font-weight: 700;
    color: #1e40af;
    margin: 0 0 12px 0;
    text-shadow: 0 1px 2px rgba(30, 64, 175, 0.1);
}

.stock {
    margin: 0 0 20px 0;
    font-weight: 500;
    padding: 6px 12px;
    border-radius: 20px;
    display: inline-block;
    font-size: 0.85em;
}

.btn-agregar,
.btn-detalle {
    width: 100%;
    padding: 12px 16px;
    margin: 6px 0 0 0;
    border: none;
    border-radius: 8px;
    cursor: pointer;
    font-weight: 600;
    font-size: 0.9em;
    transition: all 0.3s ease;
    text-transform: uppercase;
    letter-spacing: 0.5px;
}

.btn-agregar {
    background: linear-gradient(135deg, #10b981, #059669);
    color: white;
}

.btn-agregar:hover:not(:disabled) {
    background: linear-gradient(135deg, #059669, #047857);
    transform: translateY(-2px);
    box-shadow: 0 4px 12px rgba(16, 185, 129, 0.4);
}

.btn-agregar:disabled {
    background: linear-gradient(135deg, #9ca3af, #6b7280);
    cursor: not-allowed;
    transform: none;
    box-shadow: none;
}

.btn-detalle {
    background: linear-gradient(135deg, #3b82f6, #2563eb);
    color: white;
}

.btn-detalle:hover {
    background: linear-gradient(135deg, #2563eb, #1d4ed8);
    transform: translateY(-2px);
    box-shadow: 0 4px 12px rgba(59, 130, 246, 0.4);
}

.slot-personalizado {
    margin-top: 0;
    padding: 0 24px 20px 24px;
}
</style>`
