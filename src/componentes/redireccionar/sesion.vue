<template>
  <div class="pb-8">
    <div class="max-w-xl mx-auto p-6 bg-white rounded-2xl shadow-lg mb-8">
      <!-- Título -->
      <div class="text-center mb-8">
        <h2 class="text-2xl md:text-3xl font-bold text-gray-800 mb-2">Iniciar Sesión</h2>
        <p class="text-gray-600">Ingresa tus credenciales para acceder</p>
      </div>

      <form @submit.prevent="handleSubmit" class="space-y-6">
        <!-- Usuario -->
        <div>
          <label class="block text-sm font-medium text-gray-700 mb-2">Correo electrónico o documento</label>
          <input
            v-model="formData.usuario"
            type="text"
            placeholder="correo@ejemplo.com o número de documento"
            class="w-full px-4 py-4 border rounded-xl focus:ring-2 focus:ring-[rgba(235,102,55,255)] focus:border-transparent transition-all duration-300 text-gray-700 placeholder-gray-400"
            :class="{ 'border-red-400': errores.usuario }"
          />
          <p v-if="errores.usuario" class="mt-1 text-sm text-red-600">{{ errores.usuario }}</p>
        </div>

        <!-- Contraseña -->
        <div>
          <label class="block text-sm font-medium text-gray-700 mb-2">Contraseña</label>
          <div class="relative">
            <input
              v-model="formData.password"
              :type="mostrarPassword ? 'text' : 'password'"
              placeholder="Ingresa tu contraseña"
              class="w-full px-4 py-4 pr-12 border rounded-xl focus:ring-2 focus:ring-[rgba(235,102,55,255)] focus:border-transparent transition-all duration-300 text-gray-700 placeholder-gray-400"
              :class="{ 'border-red-400': errores.password }"
            />
            <button
              @click="mostrarPassword = !mostrarPassword"
              type="button"
              class="absolute right-4 top-1/2 transform -translate-y-1/2 text-gray-400 hover:text-gray-600"
            >
              <svg v-if="!mostrarPassword" class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                  d="M15 12a3 3 0 11-6 0 3 3 0 016 0z"/>
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                  d="M2.458 12C3.732 7.943 7.523 5 12 5c4.478 0 8.268 2.943 9.542 7-1.274 4.057-5.064 7-9.542 7-4.477 0-8.268-2.943-9.542-7z"/>
              </svg>
              <svg v-else class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                  d="M13.875 18.825A10.05 10.05 0 0112 19c-4.478 0-8.268-2.943-9.543-7a9.97 9.97 0 011.563-3.029m5.858.908a3 3 0 114.243 4.243M9.878 9.878l4.242 4.242M9.878 9.878L3 3m6.878 6.878L21 21"/>
              </svg>
            </button>
          </div>
          <p v-if="errores.password" class="mt-1 text-sm text-red-600">{{ errores.password }}</p>
        </div>

        <!-- Recordarme -->
        <div class="flex items-center justify-between">
          <div class="flex items-center space-x-2">
            <input v-model="formData.recordarme" type="checkbox" id="recordarme"
              class="w-4 h-4 text-[rgba(235,102,55,255)] bg-gray-100 border-gray-300 rounded focus:ring-2 focus:ring-[rgba(235,102,55,255)]">
            <label for="recordarme" class="text-sm text-gray-700">Recordarme</label>
          </div>
          <a href="#" @click="recuperarPassword" class="text-sm text-[rgba(235,102,55,255)] hover:underline font-medium">
            ¿Olvidaste tu contraseña?
          </a>
        </div>

        <!-- Error global -->
        <div v-if="error" class="p-4 bg-red-50 border border-red-200 rounded-lg">
          <div class="flex items-center">
            <svg class="w-5 h-5 text-red-400 mr-2" fill="none" stroke="currentColor" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                d="M12 8v4m0 4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/>
            </svg>
            <p class="text-sm text-red-700">{{ error }}</p>
          </div>
        </div>

        <!-- Botón -->
        <div class="pt-4">
          <button type="submit" :disabled="isSubmitting"
            class="w-full bg-[rgba(235,102,55,255)] hover:bg-orange-600 text-white font-semibold py-4 px-6 rounded-xl transition-all duration-300 disabled:opacity-50">
            <span v-if="!isSubmitting" class="flex items-center justify-center space-x-2">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2"
                  d="M11 16l-4-4m0 0l4-4m-4 4h14m-5 4v1a3 3 0 01-3 3H6a3 3 0 01-3-3V7a3 3 0 013-3h7a3 3 0 013 3v1"/>
              </svg>
              <span>Iniciar Sesión</span>
            </span>
            <span v-else>Iniciando sesión...</span>
          </button>
        </div>
      </form>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      formData: {
        usuario: '',
        password: '',
        recordarme: false
      },
      error: '',
      errores: {
        usuario: '',
        password: ''
      },
      isSubmitting: false
    }
  },
  mounted() {
    // Revisar si ya había un usuario guardado
    const usuarioGuardado = localStorage.getItem('usuario')
    const recordarGuardado = localStorage.getItem('recordarme') === 'true'

    if (usuarioGuardado && recordarGuardado) {
      this.formData.usuario = usuarioGuardado
      this.formData.recordarme = true
    }
  },
  methods: {
    async handleSubmit() {
      this.error = ''
      this.errores = { usuario: '', password: '' }
      let valido = true

      if (!this.formData.usuario.trim()) {
        this.errores.usuario = 'El usuario es obligatorio'
        valido = false
      }
      if (!this.formData.password.trim()) {
        this.errores.password = 'La contraseña es obligatoria'
        valido = false
      } else if (this.formData.password.length < 6) {
        this.errores.password = 'La contraseña debe tener al menos 6 caracteres'
        valido = false
      }

      if (!valido) return

      this.isSubmitting = true
      try {
        await new Promise(r => setTimeout(r, 2000)) // simulación
        const loginExitoso = Math.random() > 0.3

        if (loginExitoso) {
          if (this.formData.recordarme) {
            // Guardar usuario y estado de recordarme
            localStorage.setItem('usuario', this.formData.usuario)
            localStorage.setItem('recordarme', true)
          } else {
            localStorage.removeItem('usuario')
            localStorage.setItem('recordarme', false)
          }

          alert('¡Inicio de sesión exitoso!')
          this.resetForm()
        } else {
          this.error = 'Credenciales incorrectas. Verifica tu usuario y contraseña.'
        }
      } catch (err) {
        this.error = 'Error inesperado al iniciar sesión.'
      } finally {
        this.isSubmitting = false
      }
    },
    resetForm() {
      this.formData.password = '' // no guardamos contraseñas
    }
  }
}
</script>

