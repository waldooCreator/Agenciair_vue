<template>
  <main class="min-h-screen bg-[rgb(241,234,218)]">
    <!-- HERO SECTION -->
    <section class="relative overflow-hidden">
      <div class="container mx-auto px-6 md:px-10 lg:px-16 py-4 md:py-8 relative">
        <!-- Badge -->
        <div class="flex justify-center mb-8">
          <div class="group relative">
            <div
              class="absolute -inset-0.5 bg-[rgb(248,112,62)] rounded-full blur opacity-75 group-hover:opacity-100 transition"
            ></div>
            <div
              class="relative inline-flex items-center gap-3 bg-white px-6 py-3 rounded-full shadow-lg"
            >
              <div
                class="w-3 h-3 bg-[rgb(248,112,62)] rounded-full animate-pulse"
              ></div>
              <span
                class="text-sm font-bold text-[rgb(58,26,29)] tracking-wider uppercase"
              >
                Política de Privacidad
              </span>
            </div>
          </div>
        </div>

        <!-- Título principal -->
        <div class="text-center max-w-4xl mx-auto">
          <h1
            class="text-4xl md:text-6xl lg:text-7xl font-black bg-gradient-to-r from-[rgb(248,112,62)] to-[rgb(248,112,62)] bg-clip-text text-transparent leading-tight mb-6"
          >
            Protección y Uso de Datos Personales
          </h1>

          <p
            class="text-lg md:text-xl text-[rgb(58,26,29)] leading-relaxed max-w-2xl mx-auto"
          >
            En este documento explicamos cómo recopilamos, utilizamos y
            protegemos tu información personal. Al utilizar nuestros servicios,
            <span class="font-semibold text-[rgb(248,112,62)]"
              >aceptas nuestra política de privacidad</span
            >.
          </p>

          <!-- Scroll indicator -->
          <div class="mt-12 flex justify-center">
            <div class="animate-bounce">
              <svg
                class="w-6 h-6 text-[rgb(248,112,62)]"
                fill="none"
                stroke="currentColor"
                viewBox="0 0 24 24"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  stroke-width="2"
                  d="M19 14l-7 7m0 0l-7-7m7 7V3"
                />
              </svg>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- CONTENT SECTION -->
    <section class="container mx-auto px-6 md:px-10 lg:px-16 pb-24">
      <div class="grid lg:grid-cols-12 gap-12">
        <!-- Índice lateral -->
        <aside class="lg:col-span-4">
          <div class="sticky top-8">
            <div class="relative group">
              <div
                class="absolute -inset-1 bg-[rgb(248,112,62)] rounded-2xl blur opacity-25 group-hover:opacity-75 transition duration-1000"
              ></div>

              <div
                class="relative bg-white/95 backdrop-blur-sm rounded-2xl p-6 shadow-xl border border-white/20"
              >
                <div class="flex items-center gap-3 mb-6">
                  <div
                    class="w-8 h-8 bg-[rgb(248,112,62)] rounded-lg flex items-center justify-center"
                  >
                    <svg
                      class="w-4 h-4 text-white"
                      fill="none"
                      stroke="currentColor"
                      viewBox="0 0 24 24"
                    >
                      <path
                        stroke-linecap="round"
                        stroke-linejoin="round"
                        stroke-width="2"
                        d="M4 6h16M4 10h16M4 14h16M4 18h16"
                      />
                    </svg>
                  </div>
                  <h3
                    class="text-lg font-bold text-[rgb(58,26,29)]"
                  >
                    Contenido
                  </h3>
                </div>

                <nav class="space-y-2">
                  <a
                    v-for="(item, index) in toc"
                    :key="item.id"
                    href="#"
                    @click.prevent="scrollToSection(item.id)"
                    class="group flex items-center gap-3 px-4 py-3 rounded-xl hover:bg-[rgb(248,112,62)]/10 text-[rgb(58,26,29)] hover:text-[rgb(248,112,62)] transition-all duration-300 border border-transparent hover:border-[rgb(248,112,62)]/20"
                  >
                    <div
                      class="w-6 h-6 rounded-full bg-[rgb(248,112,62)]/20 flex items-center justify-center text-xs font-bold text-[rgb(248,112,62)] group-hover:bg-[rgb(248,112,62)] group-hover:text-white transition-all"
                    >
                      {{ index + 1 }}
                    </div>
                    <span
                      class="font-medium group-hover:font-semibold transition-all"
                      >{{ item.label }}</span
                    >
                  </a>
                </nav>
              </div>
            </div>
          </div>
        </aside>

        <!-- Contenido principal -->
        <article class="lg:col-span-8 space-y-8">
          <div
            v-for="(sec, index) in sections"
            :key="sec.id"
            :id="sec.id"
            class="group relative"
          >
            <div
              class="absolute -inset-1 bg-[rgb(248,112,62)] rounded-2xl blur opacity-0 group-hover:opacity-30 transition duration-500"
            ></div>

            <div
              class="relative bg-white/95 backdrop-blur-sm rounded-2xl p-6 md:p-8 lg:p-10 shadow-lg border border-white/50 hover:shadow-xl transition-all duration-500"
            >
              <div
                class="absolute -top-4 -left-4 w-12 h-12 bg-[rgb(248,112,62)] rounded-xl flex items-center justify-center shadow-lg"
              >
                <span class="text-white font-black text-lg"
                  >{{ index + 1 }}</span
                >
              </div>

              <div class="ml-4">
                <h2
                  class="text-xl md:text-2xl lg:text-3xl font-bold text-[rgb(58,26,29)] mb-4 md:mb-6 leading-tight"
                >
                  {{ sec.title }}
                </h2>

                <div
                  class="space-y-4 text-[rgb(58,26,29)] leading-relaxed"
                >
                  <p
                    v-for="(p, i) in sec.paragraphs"
                    :key="i"
                    class="text-base md:text-lg leading-relaxed"
                  >
                    {{ p }}
                  </p>

                  <ul
                    v-if="sec.bullets?.length"
                    class="space-y-3 mt-6"
                  >
                    <li
                      v-for="(b, i) in sec.bullets"
                      :key="i"
                      class="flex items-start gap-3"
                    >
                      <div
                        class="w-2 h-2 bg-[rgb(248,112,62)] rounded-full mt-3 flex-shrink-0"
                      ></div>
                      <span class="text-base md:text-lg">{{
                        b
                      }}</span>
                    </li>
                  </ul>
                </div>
              </div>
            </div>
          </div>

          <!-- Sección de aceptación -->
          <div class="relative group mt-16">
            <div
              class="relative bg-white rounded-3xl p-8 md:p-10 lg:p-12 shadow-md border border-gray-200"
            >
              <div class="text-center">
                <div
                  class="w-16 h-16 md:w-20 md:h-20 bg-[rgb(248,112,62)] rounded-full flex items-center justify-center mx-auto mb-6 shadow-sm"
                >
                  <svg
                    class="w-8 h-8 md:w-10 md:h-10 text-white"
                    fill="none"
                    stroke="currentColor"
                    viewBox="0 0 24 24"
                  >
                    <path
                      stroke-linecap="round"
                      stroke-linejoin="round"
                      stroke-width="2"
                      d="M9 12l2 2 4-4m6 2a9 9 0 11-18 0 9 9 0 0118 0z"
                    />
                  </svg>
                </div>

                <h3
                  class="text-2xl md:text-3xl font-black text-[rgb(58,26,29)] mb-4"
                >
                  ¿Aceptas nuestra Política de Privacidad?
                </h3>

                <p
                  class="text-base md:text-lg text-[rgb(58,26,29)] mb-8 max-w-lg mx-auto"
                >
                  Para continuar utilizando nuestros servicios, debes
                  confirmar que has leído y aceptado nuestra Política de
                  Privacidad.
                </p>

                <h3 class="text-2xl md:text-3xl font-black text-[rgb(58,26,29)] mb-4">
                  ¿Aceptas la politica de provacidad?
                </h3>
                
                <p class="text-base md:text-lg text-[rgb(58,26,29)] mb-8 max-w-lg mx-auto">
                  Deberas aceptar la politica de privacidad para continuar creando tu cuenta y utilizar nuestros servicios.
                </p>

                <div class="flex flex-col sm:flex-row gap-4 justify-center items-center">
                  <button
                    @click="aceptarPolitica" 
                    class="group relative overflow-hidden bg-[rgb(248,112,62)] hover:bg-[rgb(248,112,62)]/90 text-white font-bold px-6 md:px-8 py-3 md:py-4 rounded-2xl shadow-sm hover:shadow-md transform hover:scale-105 transition-all duration-300 flex items-center gap-3 text-sm md:text-base"
                  >
                    <span class="relative z-10">Acepto los Términos y Condiciones</span>
                   <svg class="w-4 h-4 md:w-5 md:h-5 group-hover:-translate-x-1 transition-transform" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M10 19l-7-7m0 0l7-7m-7 7h18"/>
                    </svg>
                  </button>

                  <router-link
                    to="/"
                    class="group font-bold text-[rgb(248,112,62)] hover:text-[rgb(248,112,62)]/80 px-6 md:px-8 py-3 md:py-4 rounded-2xl bg-[rgb(248,112,62)]/10 hover:bg-[rgb(248,112,62)]/20 transition-all duration-300 flex items-center gap-3 border-2 border-[rgb(248,112,62)]/20 hover:border-[rgb(248,112,62)]/40 text-sm md:text-base"
                  >
                    <svg
                      class="w-4 h-4 md:w-5 md:h-5 group-hover:-translate-x-1 transition-transform"
                      fill="none"
                      stroke="currentColor"
                      viewBox="0 0 24 24"
                    >
                      <path
                        stroke-linecap="round"
                        stroke-linejoin="round"
                        stroke-width="2"
                        d="M10 19l-7-7m0 0l7-7m-7 7h18"
                      />
                    </svg>
                    <span>Volver al inicio</span>
                  </router-link>
                </div>
              </div>
            </div>
          </div>
        </article>
      </div>
    </section>
  </main>
</template>

<script setup>
import { useRouter } from "vue-router";

const router = useRouter();

const toc = [
  { id: "datos", label: "Datos que recopilamos" },
  { id: "uso", label: "Uso de la información" },
  { id: "cookies", label: "Cookies y tecnologías" },
  { id: "seguridad", label: "Seguridad de los datos" },
  { id: "terceros", label: "Compartir con terceros" },
  { id: "derechos", label: "Derechos del usuario" },
  { id: "cambios", label: "Cambios a esta política" },
  { id: "contacto", label: "Contacto" },
];

const sections = [
  {
    id: "datos",
    title: "1. Datos que recopilamos",
    paragraphs: [
      "Podemos recopilar información personal como nombre, correo electrónico, teléfono y datos de navegación.",
      "Estos datos se obtienen cuando te registras, interactúas con nuestros servicios o nos contactas directamente.",
    ],
  },
  {
    id: "uso",
    title: "2. Uso de la información",
    paragraphs: [
      "La información recopilada se utiliza para ofrecer, mejorar y personalizar nuestros servicios.",
      "También podemos usarla para enviarte notificaciones, responder a solicitudes o fines estadísticos internos.",
    ],
  },
  {
    id: "cookies",
    title: "3. Cookies y tecnologías",
    paragraphs: [
      "Utilizamos cookies y tecnologías similares para mejorar tu experiencia, analizar tendencias y administrar el sitio.",
      "Puedes configurar tu navegador para rechazar cookies, pero algunas funciones podrían verse limitadas.",
    ],
  },
  {
    id: "seguridad",
    title: "4. Seguridad de los datos",
    paragraphs: [
      "Aplicamos medidas técnicas y organizativas para proteger tu información personal.",
      "Sin embargo, ningún sistema es completamente seguro y no podemos garantizar la seguridad absoluta.",
    ],
  },
  {
    id: "terceros",
    title: "5. Compartir con terceros",
    paragraphs: [
      "No compartimos tu información personal con terceros, salvo cuando sea necesario para prestar el servicio o por obligación legal.",
      "En caso de alianzas o proveedores externos, garantizamos que cumplan con estándares de seguridad y confidencialidad.",
    ],
  },
  {
    id: "derechos",
    title: "6. Derechos del usuario",
    paragraphs: [
      "Tienes derecho a acceder, rectificar, eliminar y limitar el uso de tus datos personales.",
      "Puedes ejercer estos derechos contactándonos a través de los medios indicados en este documento.",
    ],
    bullets: ["Acceso a tus datos", "Rectificación y actualización", "Eliminación de información", "Oposición al tratamiento"],
  },
  {
    id: "cambios",
    title: "7. Cambios a esta política",
    paragraphs: [
      "Podemos actualizar esta Política de Privacidad en cualquier momento.",
      "La versión más reciente siempre estará disponible en nuestro sitio web.",
    ],
  },
  {
    id: "contacto",
    title: "8. Contacto",
    paragraphs: [
      "Si tienes preguntas o inquietudes sobre esta Política de Privacidad, puedes comunicarte con nosotros.",
      "Atenderemos tus solicitudes en el menor tiempo posible.",
    ],
  },
];

function aceptarPolitica() {
  router.push({ name: "Register", query: { aceptaPolitica: "1" } });
}

function scrollToSection(sectionId) {
  const element = document.getElementById(sectionId);
  if (element) {
    element.scrollIntoView({
      behavior: "smooth",
      block: "start",
    });
  }
}
</script>
