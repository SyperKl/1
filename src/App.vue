<script setup lang="ts">
import { computed, ref, watch } from 'vue'

type Task = {
  id: string
  title: string
  completed: boolean
}

type Filter = 'all' | 'active' | 'completed'

const storageKey = 'daily-list-tasks'
const storageError = ref('')

function isTask(value: unknown): value is Task {
  if (typeof value !== 'object' || value === null) return false
  const task = value as Record<string, unknown>
  return typeof task.id === 'string'
    && typeof task.title === 'string'
    && typeof task.completed === 'boolean'
}

function loadTasks(): Task[] {
  try {
    const saved = localStorage.getItem(storageKey)
    if (!saved) return []

    const parsed: unknown = JSON.parse(saved)
    if (!Array.isArray(parsed) || !parsed.every(isTask)) {
      throw new Error('Сохранённые задачи имеют неверный формат.')
    }

    return parsed
  } catch (error) {
    console.error('Не удалось загрузить список задач.', error)
    storageError.value = 'Не удалось прочитать сохранённые задачи. Можно продолжить, но список не будет восстановлен.'
    return []
  }
}

const tasks = ref<Task[]>(loadTasks())
const newTaskTitle = ref('')
const selectedFilter = ref<Filter>('all')

const completedCount = computed(() => tasks.value.filter((task) => task.completed).length)
const activeCount = computed(() => tasks.value.length - completedCount.value)
const activeCountLabel = computed(() => {
  const count = activeCount.value
  const lastTwoDigits = count % 100
  if (lastTwoDigits >= 11 && lastTwoDigits <= 14) return 'задач'
  const lastDigit = count % 10
  if (lastDigit === 1) return 'задача'
  if (lastDigit >= 2 && lastDigit <= 4) return 'задачи'
  return 'задач'
})
const progress = computed(() => tasks.value.length
  ? Math.round((completedCount.value / tasks.value.length) * 100)
  : 0)
const visibleTasks = computed(() => tasks.value.filter((task) => {
  if (selectedFilter.value === 'active') return !task.completed
  if (selectedFilter.value === 'completed') return task.completed
  return true
}))

watch(tasks, (value) => {
  try {
    localStorage.setItem(storageKey, JSON.stringify(value))
    storageError.value = ''
  } catch (error) {
    console.error('Не удалось сохранить список задач.', error)
    storageError.value = 'Не удалось сохранить изменения. Проверьте настройки хранилища браузера.'
  }
}, { deep: true })

function addTask() {
  const title = newTaskTitle.value.trim()
  if (!title) return

  tasks.value.unshift({
    id: `${Date.now()}-${Math.random().toString(36).slice(2)}`,
    title,
    completed: false,
  })
  newTaskTitle.value = ''
  selectedFilter.value = 'all'
}

function deleteTask(id: string) {
  tasks.value = tasks.value.filter((task) => task.id !== id)
}

function clearCompleted() {
  tasks.value = tasks.value.filter((task) => !task.completed)
}

const today = new Intl.DateTimeFormat('ru-RU', {
  weekday: 'long',
  day: 'numeric',
  month: 'long',
}).format(new Date())
</script>

<template>
  <main class="page-shell">
    <div class="ambient ambient-one"></div>
    <div class="ambient ambient-two"></div>

    <section class="todo-app" aria-label="Список задач">
      <header class="topbar">
        <a class="brand" href="#" aria-label="День за днем — главная">
          <span class="brand-icon" aria-hidden="true">
            <svg viewBox="0 0 24 24"><path d="m5 12 4 4L19 6" /></svg>
          </span>
          <span>день за <b>днем</b></span>
        </a>
        <span class="date-label">{{ today }}</span>
      </header>

      <section class="welcome">
        <div>
          <p class="eyebrow">ПРОСТРАНСТВО ДЛЯ ТВОИХ ИДЕЙ</p>
          <h1>Планы на сегодня<span>.</span></h1>
          <p class="welcome-copy">Большие дела начинаются с маленьких шагов.</p>
        </div>
        <div class="progress-card" aria-label="Прогресс выполнения задач">
          <div class="progress-ring" :style="{ '--progress': `${progress}%` }">
            <span>{{ progress }}<small>%</small></span>
          </div>
          <div class="progress-copy">
            <strong>Твой прогресс</strong>
            <span>{{ completedCount }} из {{ tasks.length }} задач</span>
          </div>
        </div>
      </section>

      <form class="add-form" @submit.prevent="addTask">
        <span class="add-icon" aria-hidden="true">+</span>
        <input
          v-model="newTaskTitle"
          type="text"
          maxlength="160"
          placeholder="Что нужно сделать?"
          aria-label="Новая задача"
        >
        <button type="submit" :disabled="!newTaskTitle.trim()">Добавить задачу</button>
      </form>

      <div v-if="storageError" class="storage-warning" role="alert">
        <span aria-hidden="true">!</span>
        {{ storageError }}
      </div>

      <div class="list-toolbar">
        <div>
          <h2>Мои задачи</h2>
          <span class="task-count">{{ activeCount }} {{ activeCountLabel }} осталось</span>
        </div>
        <div class="filters" aria-label="Фильтр задач">
          <button
            v-for="filter in (['all', 'active', 'completed'] as const)"
            :key="filter"
            type="button"
            :class="{ selected: selectedFilter === filter }"
            @click="selectedFilter = filter"
          >
            {{ filter === 'all' ? 'Все' : filter === 'active' ? 'Активные' : 'Готово' }}
          </button>
        </div>
      </div>

      <ul v-if="visibleTasks.length" class="task-list">
        <li v-for="task in visibleTasks" :key="task.id" class="task-row" :class="{ done: task.completed }">
          <label class="task-label">
            <input v-model="task.completed" type="checkbox" :aria-label="`Отметить «${task.title}» выполненной`">
            <span class="custom-checkbox" aria-hidden="true">
              <svg viewBox="0 0 16 16"><path d="m3.5 8 3 3 6-6" /></svg>
            </span>
            <span class="task-title">{{ task.title }}</span>
          </label>
          <button
            class="delete-button"
            type="button"
            :aria-label="`Удалить задачу «${task.title}»`"
            @click="deleteTask(task.id)"
          >
            <svg viewBox="0 0 24 24" aria-hidden="true">
              <path d="M4 7h16M10 11v6m4-6v6M5 7l1 14h12l1-14M9 7V4h6v3" />
            </svg>
          </button>
        </li>
      </ul>

      <div v-else class="empty-state">
        <span class="empty-illustration" aria-hidden="true">
          <svg viewBox="0 0 64 64">
            <path d="M19 11h26a4 4 0 0 1 4 4v38H15V15a4 4 0 0 1 4-4Z" />
            <path d="M24 24h16M24 32h16M24 40h8m7-36v14m-7-7 7 7 7-7" />
          </svg>
        </span>
        <strong>{{ selectedFilter === 'completed' ? 'Пока ничего не выполнено' : selectedFilter === 'active' ? 'Все задачи выполнены!' : 'Список пока пуст' }}</strong>
        <span>{{ selectedFilter === 'all' ? 'Добавь первую задачу — и начни свой список.' : 'Здесь появятся задачи из этой категории.' }}</span>
      </div>

      <footer v-if="completedCount > 0" class="list-footer">
        <span>Отличная работа! Выполнено: {{ completedCount }}</span>
        <button type="button" @click="clearCompleted">Очистить выполненные</button>
      </footer>
      <footer v-else class="bottom-note">
        <span class="sparkle" aria-hidden="true">✦</span>
        Один шаг за раз — у тебя всё получится
      </footer>
    </section>
  </main>
</template>
