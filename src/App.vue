<template>
  <div class="app" :class="{ 'spinning': isSpinning }">
    <!-- Noise texture overlay -->
    <div class="noise-overlay"></div>
    
    <!-- Header -->
    <header class="header">
      <h1 class="title">
        <span class="title-main">TRICK</span>
        <span class="title-sub">ROULETTE</span>
      </h1>
      <p class="tagline">SPIN THE WHEEL. LAND THE TRICK.</p>
    </header>

    <!-- Main content -->
    <main class="main">
      <!-- Trick Display -->
      <div class="trick-display" v-if="currentTrick">
        <div class="trick-card">
          <div class="trick-stance" v-if="currentStance && currentStance !== 'regular'">
            {{ currentStance.toUpperCase() }}
          </div>
          <div class="trick-name">{{ currentTrick.name }}</div>
          <div class="trick-obstacle" v-if="currentObstacle">
            {{ currentObstacle }}
          </div>
          <div class="trick-meta">
            <span class="trick-difficulty" :class="`difficulty-${currentTrick.difficulty}`">
              {{ currentTrick.difficulty.toUpperCase() }}
            </span>
            <span class="trick-category">{{ getCategoryIcon(currentTrick.category) }}</span>
          </div>
        </div>
      </div>

      <!-- Generate Button -->
      <button 
        class="generate-btn" 
        @click="generateTrick"
        :disabled="isSpinning"
      >
        <span class="btn-text">{{ isSpinning ? 'ROLLING...' : 'SPIN IT' }}</span>
        <span class="btn-icon">🎲</span>
      </button>

      <!-- Filters -->
      <div class="filters">
        <div class="filter-group">
          <label class="filter-label">DIFFICULTY</label>
          <div class="filter-buttons">
            <button
              v-for="diff in difficulties"
              :key="diff"
              class="filter-btn"
              :class="{ active: selectedDifficulties.includes(diff) }"
              @click="toggleDifficulty(diff)"
            >
              {{ diff }}
            </button>
          </div>
        </div>

        <div class="filter-group">
          <label class="filter-label">CATEGORY</label>
          <div class="filter-buttons">
            <button
              v-for="cat in categories"
              :key="cat.value"
              class="filter-btn"
              :class="{ active: selectedCategories.includes(cat.value) }"
              @click="toggleCategory(cat.value)"
            >
              {{ cat.label }}
            </button>
          </div>
        </div>

        <div class="filter-group">
          <label class="filter-toggle">
            <input type="checkbox" v-model="includeStanceVariations">
            <span>Include Stance Variations (Switch/Nollie/Fakie)</span>
          </label>
        </div>

        <div class="filter-group">
          <label class="filter-toggle">
            <input type="checkbox" v-model="includeObstacles">
            <span>Add Random Obstacles</span>
          </label>
        </div>
      </div>

      <!-- History -->
      <div class="history" v-if="history.length > 0">
        <h3 class="history-title">SESSION HISTORY</h3>
        <div class="history-list">
          <div 
            v-for="(item, index) in history" 
            :key="index"
            class="history-item"
          >
            <span class="history-number">{{ history.length - index }}.</span>
            <span class="history-stance" v-if="item.stance && item.stance !== 'regular'">
              {{ item.stance }}
            </span>
            <span class="history-trick">{{ item.trick.name }}</span>
            <span class="history-obstacle" v-if="item.obstacle">{{ item.obstacle }}</span>
            <button 
              class="history-landed"
              :class="{ active: item.landed }"
              @click="toggleLanded(index)"
            >
              {{ item.landed ? '✓ LANDED' : 'LAND IT?' }}
            </button>
          </div>
        </div>
        <button class="clear-history-btn" @click="clearHistory">CLEAR HISTORY</button>
      </div>
    </main>

    <!-- Footer -->
    <footer class="footer">
      <p>Built for skaters by skaters 🛹</p>
      <p class="footer-count">{{ tricks.length }} tricks loaded</p>
    </footer>
  </div>
</template>

<script setup lang="ts">
import { ref, computed } from 'vue';
import { tricks, obstacles, type Trick, type Difficulty, type Category, type Stance } from './data/tricks';

const difficulties: Difficulty[] = ['beginner', 'intermediate', 'advanced', 'expert', 'insane'];
const categories = [
  { value: 'flip' as Category, label: 'FLIP' },
  { value: 'grind' as Category, label: 'GRIND' },
  { value: 'grab' as Category, label: 'GRAB' },
  { value: 'ramp' as Category, label: 'RAMP' },
  { value: 'misc' as Category, label: 'MISC' },
];

const selectedDifficulties = ref<Difficulty[]>([...difficulties]);
const selectedCategories = ref<Category[]>(categories.map(c => c.value));
const includeStanceVariations = ref(true);
const includeObstacles = ref(true);
const isSpinning = ref(false);

const currentTrick = ref<Trick | null>(null);
const currentStance = ref<Stance>('regular');
const currentObstacle = ref<string>('');

interface HistoryItem {
  trick: Trick;
  stance?: Stance;
  obstacle?: string;
  landed: boolean;
}

const history = ref<HistoryItem[]>([]);

const filteredTricks = computed(() => {
  return tricks.filter(trick => 
    selectedDifficulties.value.includes(trick.difficulty) &&
    selectedCategories.value.includes(trick.category)
  );
});

const toggleDifficulty = (diff: Difficulty) => {
  const index = selectedDifficulties.value.indexOf(diff);
  if (index > -1) {
    if (selectedDifficulties.value.length > 1) {
      selectedDifficulties.value.splice(index, 1);
    }
  } else {
    selectedDifficulties.value.push(diff);
  }
};

const toggleCategory = (cat: Category) => {
  const index = selectedCategories.value.indexOf(cat);
  if (index > -1) {
    if (selectedCategories.value.length > 1) {
      selectedCategories.value.splice(index, 1);
    }
  } else {
    selectedCategories.value.push(cat);
  }
};

const generateTrick = () => {
  if (filteredTricks.value.length === 0) return;
  
  isSpinning.value = true;
  
  // Simulate spinning animation
  setTimeout(() => {
    const randomIndex = Math.floor(Math.random() * filteredTricks.value.length);
    const trick = filteredTricks.value[randomIndex];
    
    currentTrick.value = trick;
    
    // Randomly assign stance if variations enabled
    if (includeStanceVariations.value && trick.stanceVariants) {
      const stances: Stance[] = ['regular', 'switch', 'nollie', 'fakie'];
      currentStance.value = stances[Math.floor(Math.random() * stances.length)];
    } else {
      currentStance.value = 'regular';
    }
    
    // Randomly assign obstacle
    if (includeObstacles.value) {
      currentObstacle.value = obstacles[Math.floor(Math.random() * obstacles.length)];
    } else {
      currentObstacle.value = '';
    }
    
    // Add to history
    history.value.unshift({
      trick,
      stance: currentStance.value !== 'regular' ? currentStance.value : undefined,
      obstacle: currentObstacle.value || undefined,
      landed: false,
    });
    
    // Keep history to last 20 tricks
    if (history.value.length > 20) {
      history.value = history.value.slice(0, 20);
    }
    
    isSpinning.value = false;
  }, 800);
};

const toggleLanded = (index: number) => {
  history.value[index].landed = !history.value[index].landed;
};

const clearHistory = () => {
  if (confirm('Clear your session history?')) {
    history.value = [];
  }
};

const getCategoryIcon = (category: Category): string => {
  const icons = {
    flip: '↻',
    grind: '═',
    grab: '✋',
    ramp: '⌢',
    misc: '★',
  };
  return icons[category];
};

// Generate initial trick
generateTrick();
</script>

<style>
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

:root {
  --black: #0a0a0a;
  --dark-gray: #1a1a1a;
  --gray: #2a2a2a;
  --light-gray: #444;
  --white: #f5f5f5;
  --cream: #fefae0;
  --red: #ff1744;
  --yellow: #ffeb3b;
  --cyan: #00e5ff;
  --purple: #b388ff;
  --green: #00ff88;
}

body {
  font-family: 'Space Mono', monospace;
  background: var(--black);
  color: var(--white);
  overflow-x: hidden;
  -webkit-tap-highlight-color: transparent;
  touch-action: manipulation;
}

.app {
  min-height: 100vh;
  position: relative;
  background: 
    linear-gradient(135deg, var(--black) 0%, var(--dark-gray) 100%);
}

/* Noise texture */
.noise-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  opacity: 0.03;
  background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 400 400' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noiseFilter'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noiseFilter)'/%3E%3C/svg%3E");
  z-index: 1;
}

/* Header */
.header {
  text-align: center;
  padding: 2rem 1rem 1rem;
  position: relative;
  z-index: 2;
  border-bottom: 3px solid var(--red);
  background: linear-gradient(180deg, var(--dark-gray) 0%, transparent 100%);
}

.title {
  font-family: 'Bebas Neue', sans-serif;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0;
  line-height: 0.85;
}

.title-main {
  font-size: clamp(3rem, 15vw, 6rem);
  letter-spacing: 0.1em;
  color: var(--white);
  text-shadow: 
    3px 3px 0 var(--red),
    6px 6px 0 var(--black);
  transform: skewY(-2deg);
  animation: titlePulse 3s ease-in-out infinite;
}

.title-sub {
  font-size: clamp(2rem, 10vw, 4rem);
  letter-spacing: 0.2em;
  color: var(--yellow);
  text-shadow: 
    2px 2px 0 var(--black),
    4px 4px 0 var(--red);
  transform: skewY(2deg);
}

@keyframes titlePulse {
  0%, 100% { transform: skewY(-2deg) scale(1); }
  50% { transform: skewY(-2deg) scale(1.02); }
}

.tagline {
  font-family: 'Space Mono', monospace;
  font-size: clamp(0.7rem, 2vw, 0.9rem);
  letter-spacing: 0.3em;
  color: var(--cyan);
  margin-top: 1rem;
  font-weight: 700;
}

/* Main */
.main {
  position: relative;
  z-index: 2;
  padding: 2rem 1rem;
  max-width: 600px;
  margin: 0 auto;
}

/* Trick Display */
.trick-display {
  margin-bottom: 2rem;
  animation: slideIn 0.5s ease-out;
}

@keyframes slideIn {
  from {
    opacity: 0;
    transform: translateY(-20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

.trick-card {
  background: linear-gradient(135deg, var(--gray) 0%, var(--dark-gray) 100%);
  border: 4px solid var(--red);
  border-radius: 0;
  padding: 2rem;
  position: relative;
  box-shadow: 
    8px 8px 0 var(--black),
    inset 0 0 0 2px var(--yellow);
  transform: rotate(-1deg);
  transition: transform 0.3s ease;
}

.trick-card:hover {
  transform: rotate(0deg) scale(1.02);
}

.trick-stance {
  font-family: 'Archivo Black', sans-serif;
  font-size: 0.9rem;
  letter-spacing: 0.2em;
  color: var(--yellow);
  margin-bottom: 0.5rem;
  text-shadow: 2px 2px 0 var(--black);
}

.trick-name {
  font-family: 'Bebas Neue', sans-serif;
  font-size: clamp(2.5rem, 8vw, 4rem);
  letter-spacing: 0.05em;
  color: var(--white);
  text-shadow: 
    3px 3px 0 var(--red),
    6px 6px 0 var(--black);
  line-height: 1;
  margin-bottom: 1rem;
  word-break: break-word;
}

.trick-obstacle {
  font-family: 'Space Mono', monospace;
  font-size: 1.1rem;
  color: var(--cyan);
  margin-bottom: 1rem;
  font-weight: 700;
}

.trick-meta {
  display: flex;
  gap: 1rem;
  align-items: center;
  flex-wrap: wrap;
}

.trick-difficulty {
  font-family: 'Archivo Black', sans-serif;
  font-size: 0.8rem;
  padding: 0.4rem 0.8rem;
  border: 2px solid currentColor;
  letter-spacing: 0.1em;
}

.difficulty-beginner { color: var(--green); }
.difficulty-intermediate { color: var(--yellow); }
.difficulty-advanced { color: var(--cyan); }
.difficulty-expert { color: var(--purple); }
.difficulty-insane { color: var(--red); }

.trick-category {
  font-size: 1.5rem;
}

/* Generate Button */
.generate-btn {
  width: 100%;
  background: linear-gradient(135deg, var(--red) 0%, #d50032 100%);
  border: 4px solid var(--yellow);
  color: var(--white);
  font-family: 'Bebas Neue', sans-serif;
  font-size: 2rem;
  letter-spacing: 0.2em;
  padding: 1.5rem;
  cursor: pointer;
  position: relative;
  box-shadow: 
    6px 6px 0 var(--black),
    inset 0 0 0 2px var(--red);
  transition: all 0.2s ease;
  margin-bottom: 2rem;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 1rem;
  transform: rotate(-1deg);
}

.generate-btn:hover:not(:disabled) {
  transform: rotate(0deg) scale(1.02);
  box-shadow: 
    8px 8px 0 var(--black),
    inset 0 0 0 2px var(--red);
}

.generate-btn:active:not(:disabled) {
  transform: rotate(0deg) scale(0.98);
  box-shadow: 
    4px 4px 0 var(--black),
    inset 0 0 0 2px var(--red);
}

.generate-btn:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.btn-icon {
  font-size: 2.5rem;
  animation: spin 2s linear infinite;
}

.spinning .btn-icon {
  animation: spin 0.5s linear infinite;
}

@keyframes spin {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

/* Filters */
.filters {
  background: var(--dark-gray);
  border: 3px solid var(--light-gray);
  padding: 1.5rem;
  margin-bottom: 2rem;
  box-shadow: 4px 4px 0 var(--black);
}

.filter-group {
  margin-bottom: 1.5rem;
}

.filter-group:last-child {
  margin-bottom: 0;
}

.filter-label {
  font-family: 'Archivo Black', sans-serif;
  font-size: 0.8rem;
  letter-spacing: 0.2em;
  color: var(--yellow);
  display: block;
  margin-bottom: 0.75rem;
}

.filter-buttons {
  display: flex;
  gap: 0.5rem;
  flex-wrap: wrap;
}

.filter-btn {
  font-family: 'Space Mono', monospace;
  font-size: 0.7rem;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  padding: 0.6rem 1rem;
  background: var(--gray);
  border: 2px solid var(--light-gray);
  color: var(--white);
  cursor: pointer;
  transition: all 0.2s ease;
  font-weight: 700;
}

.filter-btn:hover {
  background: var(--light-gray);
  border-color: var(--white);
}

.filter-btn.active {
  background: var(--cyan);
  border-color: var(--cyan);
  color: var(--black);
}

.filter-toggle {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  cursor: pointer;
  font-size: 0.9rem;
  color: var(--white);
}

.filter-toggle input[type="checkbox"] {
  width: 20px;
  height: 20px;
  cursor: pointer;
  accent-color: var(--cyan);
}

/* History */
.history {
  background: var(--dark-gray);
  border: 3px solid var(--light-gray);
  padding: 1.5rem;
  margin-bottom: 2rem;
  box-shadow: 4px 4px 0 var(--black);
}

.history-title {
  font-family: 'Archivo Black', sans-serif;
  font-size: 0.9rem;
  letter-spacing: 0.2em;
  color: var(--yellow);
  margin-bottom: 1rem;
}

.history-list {
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  margin-bottom: 1rem;
}

.history-item {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 0.75rem;
  background: var(--gray);
  border-left: 3px solid var(--cyan);
  flex-wrap: wrap;
  font-size: 0.85rem;
}

.history-number {
  font-weight: 700;
  color: var(--light-gray);
  min-width: 2rem;
}

.history-stance {
  font-weight: 700;
  color: var(--yellow);
  text-transform: uppercase;
}

.history-trick {
  font-weight: 700;
  color: var(--white);
  flex: 1;
}

.history-obstacle {
  color: var(--cyan);
  font-style: italic;
}

.history-landed {
  font-family: 'Space Mono', monospace;
  font-size: 0.7rem;
  padding: 0.4rem 0.8rem;
  background: transparent;
  border: 2px solid var(--light-gray);
  color: var(--light-gray);
  cursor: pointer;
  transition: all 0.2s ease;
  font-weight: 700;
  letter-spacing: 0.05em;
}

.history-landed:hover {
  border-color: var(--green);
  color: var(--green);
}

.history-landed.active {
  background: var(--green);
  border-color: var(--green);
  color: var(--black);
}

.clear-history-btn {
  width: 100%;
  font-family: 'Space Mono', monospace;
  font-size: 0.8rem;
  padding: 0.75rem;
  background: transparent;
  border: 2px solid var(--red);
  color: var(--red);
  cursor: pointer;
  transition: all 0.2s ease;
  font-weight: 700;
  letter-spacing: 0.1em;
}

.clear-history-btn:hover {
  background: var(--red);
  color: var(--white);
}

/* Footer */
.footer {
  text-align: center;
  padding: 2rem 1rem;
  border-top: 3px solid var(--red);
  position: relative;
  z-index: 2;
  font-size: 0.8rem;
  color: var(--light-gray);
  background: linear-gradient(0deg, var(--dark-gray) 0%, transparent 100%);
}

.footer p {
  margin-bottom: 0.5rem;
}

.footer-count {
  color: var(--cyan);
  font-weight: 700;
}

/* Responsive */
@media (max-width: 480px) {
  .header {
    padding: 1.5rem 1rem 1rem;
  }
  
  .main {
    padding: 1.5rem 1rem;
  }
  
  .trick-card {
    padding: 1.5rem;
  }
  
  .filters,
  .history {
    padding: 1rem;
  }
  
  .filter-btn {
    font-size: 0.65rem;
    padding: 0.5rem 0.8rem;
  }
}

/* PWA enhancements */
@media (display-mode: standalone) {
  .header {
    padding-top: calc(2rem + env(safe-area-inset-top));
  }
}

/* Prevent text selection on buttons */
button {
  -webkit-user-select: none;
  user-select: none;
  -webkit-touch-callout: none;
}
</style>
