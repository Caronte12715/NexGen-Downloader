<template>
  <div class="video-result glass-panel" :class="{ 'is-visible': visible }">
    <div class="result-layout">
      <div class="thumbnail-container">
        <!-- Placeholder for thumbnail, futuristic style -->
        <div class="thumbnail-placeholder">
          <div class="play-icon">▶</div>
        </div>
      </div>
      <div class="info-container">
        <h3 class="video-title">Vídeo intergaláctico interceptado.mp4</h3>
        <p class="video-meta">Duración: 14:02 • Origen: Desconocido</p>
        
        <div class="download-options">
          <button class="btn-quality" :class="{ active: selectedQuality === '4k' }" @click="selectedQuality = '4k'">
            <span class="quality">4K</span>
            <span class="size">1.2 GB</span>
          </button>
          <button class="btn-quality" :class="{ active: selectedQuality === '1080p' }" @click="selectedQuality = '1080p'">
            <span class="quality">1080p</span>
            <span class="size">450 MB</span>
          </button>
          <button class="btn-quality" :class="{ active: selectedQuality === 'audio' }" @click="selectedQuality = 'audio'">
            <span class="quality">Audio</span>
            <span class="size">12 MB</span>
          </button>
        </div>
        
        <button class="btn-download" @click="download" :disabled="!selectedQuality || disableDownload">
          <span v-if="!disableDownload" style="display: flex; align-items: center; gap: 0.5rem;">
            <svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path><polyline points="7 10 12 15 17 10"></polyline><line x1="12" y1="15" x2="12" y2="3"></line></svg>
            Iniciar Descarga
          </span>
          <span v-else style="display: flex; align-items: center; gap: 0.5rem;">
            Descargando...
          </span>
        </button>
      </div>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref } from 'vue';

const props = defineProps<{
  visible: boolean;
  disableDownload?: boolean;
}>();

const emit = defineEmits(['trigger-download']);
const selectedQuality = ref('1080p');

const download = () => {
  emit('trigger-download', selectedQuality.value);
}
</script>

<style scoped>
.video-result {
  margin-top: 2rem;
  width: 100%;
  max-width: 800px;
  padding: 1.5rem;
  opacity: 0;
  transform: translateY(20px);
  transition: all 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.275);
  pointer-events: none;
}

.video-result.is-visible {
  opacity: 1;
  transform: translateY(0);
  pointer-events: auto;
}

.result-layout {
  display: flex;
  gap: 1.5rem;
  align-items: stretch;
}

@media (max-width: 600px) {
  .result-layout {
    flex-direction: column;
  }
}

.thumbnail-container {
  flex: 0 0 240px;
  border-radius: var(--border-radius-md);
  overflow: hidden;
  position: relative;
  border: 1px solid rgba(0, 243, 255, 0.2);
}

.thumbnail-placeholder {
  width: 100%;
  aspect-ratio: 16 / 9;
  background: linear-gradient(45deg, #111, #1a1a2e);
  display: flex;
  align-items: center;
  justify-content: center;
  position: relative;
}

.thumbnail-placeholder::after {
  content: '';
  position: absolute;
  top: 0; left: 0; right: 0; bottom: 0;
  background: repeating-linear-gradient(
    transparent,
    transparent 2px,
    rgba(0, 243, 255, 0.05) 2px,
    rgba(0, 243, 255, 0.05) 4px
  );
  pointer-events: none;
}

.play-icon {
  width: 48px;
  height: 48px;
  background: rgba(0, 243, 255, 0.1);
  border: 1px solid var(--color-accent-1);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: var(--color-accent-1);
  font-size: 1.2rem;
  box-shadow: 0 0 15px rgba(0, 243, 255, 0.3);
}

.info-container {
  flex: 1;
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.video-title {
  margin: 0 0 0.5rem 0;
  font-size: 1.25rem;
  color: var(--color-text);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.video-meta {
  margin: 0 0 1.5rem 0;
  font-size: 0.875rem;
  color: var(--color-text-muted);
}

.download-options {
  display: flex;
  gap: 0.75rem;
  flex-wrap: wrap;
}

.btn-quality {
  background: rgba(255, 255, 255, 0.03);
  border: 1px solid rgba(255, 255, 255, 0.1);
  padding: 0.5rem 1rem;
  border-radius: var(--border-radius-sm);
  color: var(--color-text);
  cursor: pointer;
  display: flex;
  flex-direction: column;
  align-items: flex-start;
  transition: all 0.3s ease;
}

.btn-quality:hover {
  background: rgba(255, 255, 255, 0.08);
  border-color: rgba(255, 255, 255, 0.3);
}

.btn-quality.active, .btn-quality:hover.active {
  background: rgba(188, 19, 254, 0.1);
  border-color: var(--color-accent-2);
  box-shadow: 0 0 15px rgba(188, 19, 254, 0.2);
}

.btn-quality .quality {
  font-weight: 600;
  font-size: 0.9rem;
}

.btn-quality.active .quality {
  color: var(--color-accent-2);
}

.btn-quality .size {
  font-size: 0.75rem;
  color: var(--color-text-muted);
}

.btn-download {
  margin-top: 1.5rem;
  width: 100%;
  background: var(--gradient-neon);
  border: none;
  padding: 0.8rem 1rem;
  border-radius: var(--border-radius-sm);
  color: white;
  font-weight: 700;
  font-size: 1.1rem;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  transition: all 0.3s ease;
  box-shadow: 0 4px 15px rgba(0, 243, 255, 0.2);
}

.btn-download:hover:not(:disabled) {
  transform: translateY(-2px);
  box-shadow: 0 6px 20px rgba(188, 19, 254, 0.4);
}

.btn-download:disabled {
  opacity: 0.5;
  cursor: not-allowed;
  filter: grayscale(100%);
}
</style>
