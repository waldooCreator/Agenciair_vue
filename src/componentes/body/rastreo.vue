<template>
    <div class="relative w-full max-w-md mx-auto z-10 font-sans antialiased text-[15px] sm:text-base md:text-[17px] lg:text-[18px]"
        ref="root">

        <!-- Barra compacta -->
        <div
      class="flex items-center justify-between bg-white rounded-full shadow-md px-4 py-3 cursor-pointer hover:shadow-lg transition-shadow"
      @click="toggleExpanded">

            <span class="text-sm text-gray-700 font-medium text-[15px] sm:text-base md:text-[17px] lg:text-[18px]">Rastrear Envio</span>
            <svg class="w-4 h-4 text-[rgb(235,102,55)] transform transition-transform duration-200 flex-shrink-0 ml-2"
                :class="{ 'rotate-180': isExpanded }" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M19 9l-7 7-7-7" />
            </svg>
        </div>

        <!-- Panel -->
        <div v-show="isExpanded"
            class="absolute top-full left-0 w-full mt-2 transform transition-all duration-300 ease-in-out z-20"
            :class="{ 'opacity-100 translate-y-0': isExpanded, 'opacity-0 -translate-y-2': !isExpanded }">
            <div class="bg-white rounded-lg shadow-lg p-4 border-t-2 border-[rgb(235,102,55)]">

                <!-- Campo número de guía -->
                <div class="mb-3">
                    <label class="block text-sm font-medium text-gray-700 mb-2">
                        Digita el número de guía:
                    </label>

                    <input type="text" v-model="numeroGuia" placeholder="Ej: 123456789"
                        class="w-full bg-gray-50 text-gray-700 text-sm px-3 py-2 rounded-lg border 
                border-gray-200 focus:outline-none focus:ring-2 focus:ring-[rgb(235,102,55)] focus:border-transparent" />

                    <!-- Mensaje de error sin romper el estilo -->
                    <span v-if="errorGuia" class="block text-xs text-red-600 pt-1">
                        {{ errorGuia }}
                    </span>
                </div>


                <!-- Botón -->
                <button @click="irArastrearGuia"
                    class="w-full bg-[rgb(235,102,55)] hover:bg-[rgba(235,102,55,0.9)] text-white font-medium py-2 px-4 rounded-lg transition-colors duration-200">
                    Rastrear
                </button>
            </div>
        </div>
    </div>
</template>


<script setup>
    import {
        ref,
        onMounted,
        onUnmounted,
        defineEmits
    } from 'vue'
    import {
        useRouter
    } from 'vue-router'

    const router = useRouter()
    const emit = defineEmits(['abrio', 'cerro'])

    const root = ref(null)
    const isExpanded = ref(false)
    const numeroGuia = ref('')
    const errorGuia = ref('') // 👈 aquí guardamos el mensaje de error

    const toggleExpanded = () => {
        isExpanded.value = !isExpanded.value
        if (isExpanded.value) emit('abrio');
        else emit('cerro')
    }

    // Función para navegar
    const irArastrearGuia = () => {
        errorGuia.value = '' // limpiar error anterior

        if (!numeroGuia.value.trim()) {
            errorGuia.value = '⚠️ Por favor ingresa un número de guía válido'
            return
        }

        if (!/^\d+$/.test(numeroGuia.value)) {
            errorGuia.value = '⚠️ El número de guía solo debe contener dígitos'
            return
        }

        // Si pasa validación, navegar
        router.push({
            path: '/rastrear-guia',
            query: {
                guia: numeroGuia.value.trim()
            }
        })
    }

    /* 👇 Cerrar al hacer click fuera del componente */
    const onClickOutside = (e) => {
        if (!isExpanded.value) return
        if (root.value && !root.value.contains(e.target)) {
            isExpanded.value = false
            emit('cerro')
        }
    }

    onMounted(() => {
        document.addEventListener('click', onClickOutside, true)
    })
    onUnmounted(() => {
        document.removeEventListener('click', onClickOutside, true)
    })
</script>
