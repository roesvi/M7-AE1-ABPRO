`<template>
    <div class="detalle-producto-overlay" @click.self="cerrar">
        <div class="detalle-producto">
            <button class="btn-cerrar" @click="cerrar">&times;</button>

            <div class="detalle-contenido">
                <img :src="producto.imagen" :alt="producto.nombre" class="detalle-imagen">
                <div class="detalle-info">
                    <h2>{{ producto.nombre }}</h2>
                    <p class="detalle-descripcion">{{ producto.descripcion }}</p>
                    <p class="detalle-precio">${{ formatearPrecio(producto.precio) }}</p>
                    <p class="detalle-stock" :class="{ 'sin-stock': !producto.stock }">
                        Stock disponible: {{ producto.stock }}
                    </p>
                </div>
            </div>
        </div>
    </div>
</template>

<script>
export default {
    name: 'DetalleProducto',
    props: {
        producto: {
            type: Object,
            required: true
        }
    },
    methods: {
        formatearPrecio(precio) {
            return precio.toLocaleString('es-CL');
        },
        cerrar() {
            this.$emit('cerrar')
        }
    }
}
</script>

<style scoped>
.detalle-producto-overlay {
    position: fixed;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background-color: rgba(0, 0, 0, 0.7);
    display: flex;
    justify-content: center;
    align-items: center;
    z-index: 1000;
}

.detalle-producto {
    background: white;
    padding: 20px;
    border-radius: 8px;
    width: 90%;
    max-width: 800px;
    max-height: 90vh;
    overflow-y: auto;
    position: relative;
}

.btn-cerrar {
    position: absolute;
    top: 10px;
    right: 10px;
    border: none;
    background: none;
    font-size: 24px;
    cursor: pointer;
    padding: 5px 10px;
}

.detalle-contenido {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 20px;
    margin-top: 20px;
}

.detalle-imagen {
    width: 100%;
    height: auto;
    border-radius: 8px;
}

.detalle-info {
    padding: 20px;
}

.detalle-descripcion {
    margin: 15px 0;
    line-height: 1.6;
}

.detalle-precio {
    font-size: 24px;
    font-weight: bold;
    color: #2c3e50;
    margin: 15px 0;
}

.detalle-stock {
    color: #28a745;
}

.detalle-stock.sin-stock {
    color: #dc3545;
}

@media (max-width: 768px) {
    .detalle-contenido {
        grid-template-columns: 1fr;
    }
}
</style>`
