<script setup>
import { ref, computed, onMounted, watch } from 'vue'

const STORAGE_KEY = 'love-jars-used-messages'

const activeModal = ref(null)
const currentMessage = ref(null)
const usedMessages = ref({
  sad: [],
  happy: [],
  miss: []
})

// Cargar estado desde localStorage
const loadUsedMessages = () => {
  try {
    const saved = localStorage.getItem(STORAGE_KEY)
    if (saved) {
      const parsed = JSON.parse(saved)
      usedMessages.value = {
        sad: parsed.sad || [],
        happy: parsed.happy || [],
        miss: parsed.miss || []
      }
    }
  } catch (error) {
    console.error('Error al cargar mensajes usados:', error)
  }
}

// Guardar estado en localStorage
const saveUsedMessages = () => {
  try {
    localStorage.setItem(STORAGE_KEY, JSON.stringify(usedMessages.value))
  } catch (error) {
    console.error('Error al guardar mensajes usados:', error)
  }
}

// Cargar al montar el componente
onMounted(() => {
  loadUsedMessages()
})

// Guardar automáticamente cuando cambie usedMessages
watch(usedMessages, () => {
  saveUsedMessages()
}, { deep: true })

const jars = [
  {
    id: 'sad',
    emoji: '😢',
    title: 'Cuando estés triste',
    messages: [
      'Estoy contigo incluso cuando todo parece pesado 💛',
      'No olvides lo fuerte que eres',
      'Nada es para siempre, esto también pasará'
    ]
  },
  {
    id: 'happy',
    emoji: '😄',
    title: 'Cuando estés feliz',
    messages: [
      'Me encanta imaginar tu sonrisa 😍',
      'Tu felicidad también es mía',
      'Guárdame un poquito de esa alegría'
    ]
  },
  {
    id: 'miss',
    emoji: '💭',
    title: 'Cuando me extrañes',
    messages: [
      'Si lees esto, seguro yo también te extraño',
      'La distancia no cambia lo que siento por ti',
      'Te llevo conmigo siempre'
    ]
  }
]

const getCurrentJar = computed(() => {
  return jars.find(j => j.id === activeModal.value)
})

const getRemainingMessages = (jarId) => {
  const jar = jars.find(j => j.id === jarId)
  if (!jar) return 0
  return jar.messages.length - usedMessages.value[jarId].length
}

const openModal = (jarId) => {
  const jar = jars.find(j => j.id === jarId)
  if (!jar) return

  // Obtener índices de mensajes no usados
  const allIndices = jar.messages.map((_, index) => index)
  const unusedIndices = allIndices.filter(index => !usedMessages.value[jarId].includes(index))

  // Si ya se mostraron todos, reiniciar
  if (unusedIndices.length === 0) {
    usedMessages.value[jarId] = []
    unusedIndices.push(...allIndices)
  }

  // Seleccionar un mensaje aleatorio de los no usados
  const randomIndex = unusedIndices[Math.floor(Math.random() * unusedIndices.length)]
  currentMessage.value = jar.messages[randomIndex]

  // Marcar como usado
  usedMessages.value[jarId].push(randomIndex)

  activeModal.value = jarId
}

const closeModal = () => {
  activeModal.value = null
  currentMessage.value = null
}
</script>

<template>
  <div class="app">
    <div class="container">
      <h1 class="title">Para ti 💖</h1>
      <p class="subtitle">Ábreme cuando lo necesites</p>
      
      <div class="jars-grid">
        <div
          v-for="jar in jars"
          :key="jar.id"
          class="jar-card"
          :class="`jar-${jar.id}`"
          @click="openModal(jar.id)"
        >
          <div class="jar-container">
            <!-- Tapa del frasco -->
            <div class="jar-lid"></div>
            <!-- Cuerpo del frasco -->
            <div class="jar-body">
              <!-- Efecto de brillo/reflejo -->
              <div class="jar-shine"></div>
              <!-- Partículas flotantes -->
              <div class="jar-particles">
                <span class="particle" v-for="n in 8" :key="n" :style="{ animationDelay: `${n * 0.2}s` }"></span>
              </div>
              <!-- Contenido decorativo -->
              <div class="jar-content">
                <span class="jar-icon">{{ jar.emoji }}</span>
              </div>
            </div>
          </div>
          <p class="jar-title">{{ jar.title }}</p>
        </div>
      </div>
    </div>

    <!-- Modal -->
    <Transition name="modal">
      <div v-if="activeModal" class="modal-overlay" @click="closeModal">
        <div class="modal-content" @click.stop>
          <button class="close-btn" @click="closeModal">×</button>
          <div class="modal-header">
            <h2>{{ getCurrentJar?.emoji }} {{ getCurrentJar?.title }}</h2>
            <p class="remaining-indicator" v-if="getRemainingMessages(activeModal) > 0">
              Te quedan {{ getRemainingMessages(activeModal) }} mensaje{{ getRemainingMessages(activeModal) > 1 ? 's' : '' }} por descubrir 💕
            </p>
            <p class="remaining-indicator completed" v-else>
              ¡Has leído todos los mensajes! Vuelve a abrir para verlos de nuevo 🔄
            </p>
          </div>
          <div class="messages-container">
            <div class="message-paper" v-if="currentMessage">
              {{ currentMessage }}
            </div>
          </div>
        </div>
      </div>
    </Transition>
  </div>
</template>

<style scoped>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

.app {
  min-height: 100vh;
  background: linear-gradient(135deg, #ff9ec4 0%, #ffc0d9 50%, #ffe0ec 100%);
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem;
  font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
  animation: fadeIn 0.8s ease-in;
}

@keyframes fadeIn {
  from {
    opacity: 0;
  }
  to {
    opacity: 1;
  }
}

.container {
  text-align: center;
  max-width: 900px;
  width: 100%;
}

.title {
  font-size: 3.5rem;
  color: #fff;
  text-shadow: 2px 2px 8px rgba(0, 0, 0, 0.2);
  margin-bottom: 1rem;
  animation: slideDown 0.6s ease-out;
}

@keyframes slideDown {
  from {
    transform: translateY(-30px);
    opacity: 0;
  }
  to {
    transform: translateY(0);
    opacity: 1;
  }
}

.subtitle {
  font-size: 1.5rem;
  color: #fff;
  text-shadow: 1px 1px 4px rgba(0, 0, 0, 0.15);
  margin-bottom: 3rem;
  animation: slideDown 0.8s ease-out;
}

.jars-grid {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
  gap: 2rem;
  margin-top: 2rem;
}

.jar-card {
  background: rgba(255, 255, 255, 0.95);
  border-radius: 20px;
  padding: 2rem 1.5rem;
  cursor: pointer;
  transition: all 0.4s ease;
  box-shadow: 0 8px 20px rgba(0, 0, 0, 0.1);
  animation: scaleIn 0.5s ease-out;
  animation-fill-mode: both;
  display: flex;
  flex-direction: column;
  align-items: center;
  position: relative;
  overflow: visible;
}

.jar-card:nth-child(1) {
  animation-delay: 0.2s;
}

.jar-card:nth-child(2) {
  animation-delay: 0.4s;
}

.jar-card:nth-child(3) {
  animation-delay: 0.6s;
}

@keyframes scaleIn {
  from {
    transform: scale(0.8);
    opacity: 0;
  }
  to {
    transform: scale(1);
    opacity: 1;
  }
}

.jar-card:hover {
  transform: translateY(-10px) scale(1.05);
  box-shadow: 0 15px 35px rgba(0, 0, 0, 0.2);
  background: rgba(255, 255, 255, 1);
}

.jar-card:hover .jar-container {
  transform: scale(1.1);
}

.jar-card:hover .jar-lid {
  transform: translateY(-3px) rotate(5deg);
}

/* Contenedor del frasco */
.jar-container {
  position: relative;
  width: 120px;
  height: 160px;
  margin-bottom: 1.5rem;
  transition: transform 0.4s ease;
}

/* Tapa del frasco */
.jar-lid {
  width: 100%;
  height: 25px;
  background: linear-gradient(135deg, #d4a574 0%, #c8965f 100%);
  border-radius: 8px 8px 2px 2px;
  position: relative;
  z-index: 3;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.2);
  transition: transform 0.4s ease;
}

.jar-lid::before {
  content: '';
  position: absolute;
  top: 0;
  left: 50%;
  transform: translateX(-50%);
  width: 30px;
  height: 8px;
  background: rgba(255, 255, 255, 0.3);
  border-radius: 4px;
}

/* Cuerpo del frasco */
.jar-body {
  width: 100%;
  height: 135px;
  background: linear-gradient(135deg, rgba(255, 255, 255, 0.9) 0%, rgba(255, 255, 255, 0.7) 100%);
  border-radius: 0 0 15px 15px;
  position: relative;
  overflow: hidden;
  border: 3px solid rgba(255, 255, 255, 0.8);
  box-shadow: inset 0 0 20px rgba(0, 0, 0, 0.1), 0 4px 15px rgba(0, 0, 0, 0.2);
  backdrop-filter: blur(10px);
}

/* Efecto de brillo */
.jar-shine {
  position: absolute;
  top: 10px;
  left: 15px;
  width: 40px;
  height: 60px;
  background: linear-gradient(135deg, rgba(255, 255, 255, 0.6) 0%, transparent 100%);
  border-radius: 50%;
  transform: rotate(-20deg);
  animation: shine 3s ease-in-out infinite;
}

@keyframes shine {
  0%, 100% {
    opacity: 0.3;
    transform: rotate(-20deg) scale(1);
  }
  50% {
    opacity: 0.6;
    transform: rotate(-20deg) scale(1.2);
  }
}

/* Partículas flotantes */
.jar-particles {
  position: absolute;
  width: 100%;
  height: 100%;
  top: 0;
  left: 0;
}

.particle {
  position: absolute;
  width: 6px;
  height: 6px;
  background: rgba(255, 182, 193, 0.6);
  border-radius: 50%;
  animation: float 4s ease-in-out infinite;
}

.particle:nth-child(1) { top: 20%; left: 20%; }
.particle:nth-child(2) { top: 30%; left: 70%; animation-delay: 0.5s; }
.particle:nth-child(3) { top: 50%; left: 30%; animation-delay: 1s; }
.particle:nth-child(4) { top: 60%; left: 80%; animation-delay: 1.5s; }
.particle:nth-child(5) { top: 70%; left: 15%; animation-delay: 2s; }
.particle:nth-child(6) { top: 40%; left: 50%; animation-delay: 2.5s; }
.particle:nth-child(7) { top: 80%; left: 60%; animation-delay: 3s; }
.particle:nth-child(8) { top: 25%; left: 45%; animation-delay: 3.5s; }

@keyframes float {
  0%, 100% {
    transform: translateY(0) translateX(0);
    opacity: 0.4;
  }
  25% {
    transform: translateY(-10px) translateX(5px);
    opacity: 0.8;
  }
  50% {
    transform: translateY(-5px) translateX(-5px);
    opacity: 0.6;
  }
  75% {
    transform: translateY(-15px) translateX(3px);
    opacity: 0.9;
  }
}

/* Contenido del frasco */
.jar-content {
  position: absolute;
  top: 50%;
  left: 50%;
  transform: translate(-50%, -50%);
  z-index: 2;
}

.jar-icon {
  font-size: 3.5rem;
  display: block;
  filter: drop-shadow(0 2px 4px rgba(0, 0, 0, 0.2));
  animation: pulse 2s ease-in-out infinite;
}

@keyframes pulse {
  0%, 100% {
    transform: scale(1);
  }
  50% {
    transform: scale(1.1);
  }
}

/* Colores temáticos por tipo de frasco */
.jar-sad .jar-body {
  background: linear-gradient(135deg, rgba(173, 216, 230, 0.9) 0%, rgba(176, 224, 230, 0.7) 100%);
  border-color: rgba(173, 216, 230, 0.8);
}

.jar-sad .particle {
  background: rgba(135, 206, 250, 0.6);
}

.jar-happy .jar-body {
  background: linear-gradient(135deg, rgba(255, 218, 185, 0.9) 0%, rgba(255, 228, 196, 0.7) 100%);
  border-color: rgba(255, 218, 185, 0.8);
}

.jar-happy .particle {
  background: rgba(255, 182, 193, 0.6);
}

.jar-miss .jar-body {
  background: linear-gradient(135deg, rgba(221, 160, 221, 0.9) 0%, rgba(238, 130, 238, 0.7) 100%);
  border-color: rgba(221, 160, 221, 0.8);
}

.jar-miss .particle {
  background: rgba(255, 182, 193, 0.6);
}

.jar-title {
  font-size: 1.2rem;
  color: #d63384;
  font-weight: 600;
  margin-top: 0.5rem;
  text-align: center;
}

/* Modal Styles */
.modal-overlay {
  position: fixed;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
  background: rgba(0, 0, 0, 0.6);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
  backdrop-filter: blur(5px);
}

.modal-content {
  background: linear-gradient(135deg, #fff 0%, #ffe0ec 100%);
  border-radius: 25px;
  padding: 2.5rem;
  max-width: 600px;
  width: 90%;
  max-height: 80vh;
  overflow-y: auto;
  box-shadow: 0 20px 60px rgba(0, 0, 0, 0.3);
  position: relative;
  animation: modalSlideIn 0.3s ease-out;
}

@keyframes modalSlideIn {
  from {
    transform: scale(0.8) translateY(-20px);
    opacity: 0;
  }
  to {
    transform: scale(1) translateY(0);
    opacity: 1;
  }
}

.close-btn {
  position: absolute;
  top: 1rem;
  right: 1rem;
  background: rgba(255, 255, 255, 0.8);
  border: none;
  width: 40px;
  height: 40px;
  border-radius: 50%;
  font-size: 2rem;
  cursor: pointer;
  color: #d63384;
  transition: all 0.3s ease;
  display: flex;
  align-items: center;
  justify-content: center;
  line-height: 1;
}

.close-btn:hover {
  background: #d63384;
  color: #fff;
  transform: rotate(90deg);
}

.modal-header {
  margin-bottom: 2rem;
  text-align: center;
}

.modal-header h2 {
  font-size: 2rem;
  color: #d63384;
  text-shadow: 1px 1px 3px rgba(0, 0, 0, 0.1);
  margin-bottom: 0.5rem;
}

.remaining-indicator {
  font-size: 0.9rem;
  color: #ff6b9d;
  margin-top: 0.5rem;
  font-style: italic;
}

.remaining-indicator.completed {
  color: #42b883;
  font-weight: 600;
}

.messages-container {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
  align-items: center;
}

.message-paper {
  background: rgba(255, 255, 255, 0.9);
  padding: 2rem;
  border-radius: 15px;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
  border-left: 4px solid #ff9ec4;
  font-size: 1.2rem;
  color: #333;
  line-height: 1.8;
  animation: paperFadeIn 0.5s ease-out;
  animation-fill-mode: both;
  transition: transform 0.2s ease;
  text-align: center;
  width: 100%;
  max-width: 500px;
}

.message-paper:hover {
  transform: translateX(5px) scale(1.02);
  box-shadow: 0 6px 20px rgba(0, 0, 0, 0.15);
}

@keyframes paperFadeIn {
  from {
    opacity: 0;
    transform: translateY(10px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

/* Modal Transition */
.modal-enter-active,
.modal-leave-active {
  transition: opacity 0.3s ease;
}

.modal-enter-from,
.modal-leave-to {
  opacity: 0;
}

.modal-enter-active .modal-content,
.modal-leave-active .modal-content {
  transition: transform 0.3s ease, opacity 0.3s ease;
}

.modal-enter-from .modal-content,
.modal-leave-to .modal-content {
  transform: scale(0.8) translateY(-20px);
  opacity: 0;
}

/* Responsive */
@media (max-width: 768px) {
  .title {
    font-size: 2.5rem;
  }
  
  .subtitle {
    font-size: 1.2rem;
  }
  
  .jars-grid {
    grid-template-columns: 1fr;
    gap: 1.5rem;
  }
  
  .jar-card {
    padding: 2rem 1rem;
  }
  
  .jar-container {
    width: 100px;
    height: 135px;
  }
  
  .jar-icon {
    font-size: 3rem;
  }
  
  .modal-content {
    padding: 2rem 1.5rem;
  }
  
  .modal-header h2 {
    font-size: 1.5rem;
  }
}
</style>
