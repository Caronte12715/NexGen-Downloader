<template>
  <div class="downloader-container">
    <div class="header-section text-center">
      <h1 class="title">
        <span class="text-gradient">NexGen</span> Downloader
      </h1>
      <p class="subtitle">Descarga videos de cualquier sector del ciberespacio.</p>
    </div>

    <form @submit.prevent="processUrl" class="search-form glass-panel">
      <div class="input-wrapper" :class="{ 'is-focused': isFocused }">
        <div class="glow-effect"></div>
        <input 
          type="url" 
          v-model="url" 
          placeholder="Pega la URL del enlace hiperespacial aquí..."
          required
          @focus="isFocused = true"
          @blur="isFocused = false"
          class="url-input"
        />
      </div>

      <button type="submit" class="btn-primary" :disabled="status === 'processing'">
        <span v-if="status === 'idle'">Analizar Enlace</span>
        <span v-else-if="status === 'processing'" class="processing-text">
          <span class="spinner"></span> Procesando...
        </span>
        <span v-else-if="status === 'error'" style="color: #ff4757;">Error en Enlace</span>
        <span v-else>Interceptar Nuevo</span>
      </button>
    </form>

    <div v-if="status === 'error'" class="error-message glass-panel">
      <p style="color: #ff4757; margin: 0; text-align: center;">{{ errorMessage }}</p>
    </div>

    <VideoResult 
      :visible="status === 'success' || status === 'downloading'" 
      @trigger-download="startDownload"
      :disable-download="status === 'downloading'"
    />

    <div class="progress-container glass-panel" :class="{ 'is-visible': status === 'downloading' || status === 'downloaded' }">
      <div v-if="status === 'downloading'">
        <div class="progress-header">
          <h3 class="progress-status">Descargando secuencia de datos...</h3>
          <span class="progress-percentage">{{ downloadProgress }}%</span>
        </div>
        <div class="progress-track">
          <div class="progress-fill" :style="{ width: downloadProgress + '%' }">
            <div class="progress-glow"></div>
          </div>
        </div>
      </div>
      <div v-else-if="status === 'downloaded'" class="success-message text-center">
        <svg xmlns="http://www.w3.org/2000/svg" width="48" height="48" viewBox="0 0 24 24" fill="none" stroke="var(--color-accent-2)" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="success-icon"><path d="M22 11.08V12a10 10 0 1 1-5.93-9.14"></path><polyline points="22 4 12 14.01 9 11.01"></polyline></svg>
        <h3 class="text-gradient">¡Video Descargado!</h3>
        <p>Revisa la carpeta de descargas de tu navegador.</p>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';
import VideoResult from './VideoResult.vue';

const url = ref('');
const isFocused = ref(false);
const status = ref<'idle' | 'processing' | 'success' | 'downloading' | 'downloaded' | 'error'>('idle');
const downloadProgress = ref(0);
const errorMessage = ref('');

// Datos reales del video obtenidos del API
const videoDownloadUrl = ref('');

const processUrl = async () => {
  if (!url.value) return;
  
  status.value = 'processing';
  errorMessage.value = '';
  
  try {
    // Usaremos Cobalt API, una herramienta open-source y gratuita para procesar videos
    // Soporta YouTube, TikTok, Instagram, Twitter, etc.
    const response = await fetch('https://api.cobalt.tools/api/json', {
      method: 'POST',
      headers: {
        'Accept': 'application/json',
        'Content-Type': 'application/json'
      },
      body: JSON.stringify({
        url: url.value,
        vCodec: "h264",
        vQuality: "1080"
      })
    });

    if (!response.ok) {
      throw new Error('El enlace no es válido o la API está saturada.');
    }

    const data = await response.json();
    
    if (data.status === 'error') {
      throw new Error(data.text || 'No se pudo desencriptar el video.');
    }

    // Guardamos la URL de descarga directa que nos provee Cobalt
    videoDownloadUrl.value = data.url;
    status.value = 'success';

  } catch (error: any) {
    status.value = 'error';
    errorMessage.value = error.message || 'Error de red o de API.';
    setTimeout(() => {
      status.value = 'idle';
    }, 5000);
  }
};

const startDownload = (quality: string) => {
  status.value = 'downloading';
  downloadProgress.value = 0;
  
  // Simulamos rápido la barra de progreso para mantener la estética Futurista
  // y al final ejecutamos la descarga del archivo REAL de Cobalt.
  const interval = setInterval(() => {
    downloadProgress.value += Math.floor(Math.random() * 15) + 10;
    
    if (downloadProgress.value >= 100) {
      downloadProgress.value = 100;
      clearInterval(interval);
      
      setTimeout(() => {
        status.value = 'downloaded';
        
        // --- DESCARGA DEL ARCHIVO REAL ---
        // Abrimos la URL directa que nos dio Cobalt en una nueva pestaña 
        // para que el navegador inicie la descarga real del MP4
        if (videoDownloadUrl.value) {
           const a = document.createElement("a");
           a.href = videoDownloadUrl.value;
           a.target = "_blank"; // Opens in new tab effectively downloading or playing it
           document.body.appendChild(a);
           a.click();
           document.body.removeChild(a);
        }

        // Volver al estado inicial después de unos segundos
        setTimeout(() => {
          url.value = '';
          videoDownloadUrl.value = '';
          status.value = 'idle';
        }, 8000);
      }, 500);
    }
  }, 200);
};
</script>

<style scoped>
.downloader-container {
  width: 100%;
  max-width: 800px;
  display: flex;
  flex-direction: column;
  align-items: center;
  z-index: 10;
  position: relative;
}

.header-section {
  text-align: center;
  margin-bottom: 3rem;
}

.title {
  font-size: 3.5rem;
  letter-spacing: -0.02em;
  margin-bottom: 0.5rem;
}

.subtitle {
  color: var(--color-text-muted);
  font-size: 1.1rem;
  margin-top: 0;
}

.search-form {
  width: 100%;
  padding: 0.5rem;
  display: flex;
  flex-direction: row;
  align-items: center;
  gap: 0.5rem;
  transition: all 0.3s ease;
  border-radius: 99px;
  position: relative;
}

@media (max-width: 600px) {
  .search-form {
    flex-direction: column;
    border-radius: var(--border-radius-lg);
    padding: 1rem;
    gap: 1rem;
  }
}

.input-wrapper {
  flex: 1;
  position: relative;
  width: 100%;
  height: 60px;
}

.glow-effect {
  position: absolute;
  top: 0; left: 0; right: 0; bottom: 0;
  border-radius: 99px;
  background: var(--gradient-neon);
  filter: blur(8px);
  opacity: 0;
  transition: opacity 0.4s ease;
  z-index: -1;
}

.input-wrapper.is-focused .glow-effect {
  opacity: 0.5;
}

@media (max-width: 600px) {
  .glow-effect {
    border-radius: var(--border-radius-sm);
  }
}

.url-input {
  width: 100%;
  height: 100%;
  background: transparent;
  border: none;
  outline: none;
  color: var(--color-text);
  font-size: 1.1rem;
  padding: 0 1.5rem;
  font-family: inherit;
}

.url-input::placeholder {
  color: rgba(255, 255, 255, 0.3);
}

.btn-primary {
  height: 60px;
  padding: 0 2rem;
  border-radius: 99px;
  background: var(--gradient-neon);
  border: none;
  color: white;
  font-weight: 700;
  font-size: 1.1rem;
  font-family: inherit;
  cursor: pointer;
  transition: all 0.3s ease;
  box-shadow: 0 4px 15px rgba(0, 243, 255, 0.3);
  position: relative;
  overflow: hidden;
  display: flex;
  align-items: center;
  justify-content: center;
  white-space: nowrap;
}

@media (max-width: 600px) {
  .btn-primary {
    width: 100%;
    border-radius: var(--border-radius-sm);
  }
}

.btn-primary::before {
  content: '';
  position: absolute;
  top: 0; left: -100%;
  width: 100%; height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.2), transparent);
  transition: all 0.5s ease;
}

.btn-primary:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 8px 25px rgba(188, 19, 254, 0.5);
}

.btn-primary:hover:not(:disabled)::before {
  left: 100%;
}

.btn-primary:disabled {
  opacity: 0.8;
  cursor: not-allowed;
  filter: grayscale(0.2);
}

.processing-text {
  display: flex;
  align-items: center;
  gap: 0.5rem;
}

.spinner {
  width: 20px;
  height: 20px;
  border: 2px solid rgba(255, 255, 255, 0.3);
  border-top-color: white;
  border-radius: 50%;
  animation: spin 1s linear infinite;
}

@keyframes spin {
  to { transform: rotate(360deg); }
}

.progress-container {
  width: 100%;
  max-width: 800px;
  margin-top: 2rem;
  padding: 1.5rem;
  opacity: 0;
  transform: translateY(20px);
  transition: all 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  pointer-events: none;
  display: none;
}

.progress-container.is-visible {
  opacity: 1;
  transform: translateY(0);
  pointer-events: auto;
  display: block;
}

.progress-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 1rem;
}

.progress-status {
  margin: 0;
  font-size: 1.1rem;
  color: var(--color-accent-1);
  font-weight: 600;
}

.progress-percentage {
  font-size: 1.2rem;
  font-weight: 700;
  color: white;
  text-shadow: 0 0 10px rgba(255, 255, 255, 0.5);
}

.progress-track {
  width: 100%;
  height: 12px;
  background: rgba(0, 0, 0, 0.5);
  border-radius: 99px;
  overflow: hidden;
  border: 1px solid rgba(0, 243, 255, 0.1);
  box-shadow: inset 0 0 10px rgba(0, 0, 0, 0.8);
}

.progress-fill {
  height: 100%;
  background: var(--gradient-neon);
  border-radius: 99px;
  transition: width 0.4s ease-out;
  position: relative;
  overflow: hidden;
}

.progress-glow {
  position: absolute;
  top: 0; left: 0; right: 0; bottom: 0;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.6), transparent);
  animation: scanning 1.5s infinite linear;
}

@keyframes scanning {
  0% { transform: translateX(-100%); }
  100% { transform: translateX(100%); }
}

.success-message {
  animation: fadeIn 0.5s ease-out;
  padding: 1rem;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
}

.success-icon {
  margin-bottom: 1rem;
  filter: drop-shadow(0 0 10px var(--color-accent-2));
}

.error-message {
  width: 100%;
  max-width: 800px;
  margin-top: 1rem;
  padding: 1rem;
  border-color: rgba(255, 71, 87, 0.3);
  background: rgba(255, 71, 87, 0.05);
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10px); }
  to { opacity: 1; transform: translateY(0); }
}
</style>
