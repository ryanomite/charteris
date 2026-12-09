<script setup lang="ts">
import { computed } from 'vue';
import { useTaskStore } from '../stores/taskStore';
import TaskCard from './TaskCard.vue';
import type { ICard } from '../types';

const emit = defineEmits<{
  (e: 'openCard', card: ICard): void;
}>();

const store = useTaskStore();

// Synthetic card objects so TaskCard can render orphaned tasks (they have no real card).
const orphanCards = computed<ICard[]>(() =>
  store.orphanedTasks.map(t => ({
    _id: `orphaned-${t._id}`,
    taskId: t._id,
    listId: '',
    order: 0,
  }))
);
</script>

<template>
  <div class="list list--orphaned">
    <div class="list__header">
      <span class="list__title">Orphaned</span>
      <span class="list__count">{{ orphanCards.length }}</span>
    </div>
    <div class="list__cards">
      <div :data-card-id="card._id" v-for="card in orphanCards" :key="card._id">
        <TaskCard
          :card="card"
          section-slug="board"
          :draggable="false"
          @open="(c: ICard) => emit('openCard', c)"
        />
      </div>
    </div>
  </div>
</template>

<style scoped>
.list {
  width: 280px;
  min-width: 280px;
  max-height: 100%;
  display: flex;
  flex-direction: column;
  background: var(--bg-list);
  border-radius: var(--radius-list);
  overflow: visible;
  box-shadow: 0 4px 13px #0006, 0 0 40px #0003;
  scroll-snap-align: start;
  border: 1px dashed rgba(255, 170, 60, 0.45);
}

.list__header {
  display: flex;
  align-items: center;
  padding: 10px 12px;
  flex-shrink: 0;
  user-select: none;
  -webkit-user-select: none;
}

.list__title {
  font-weight: 600;
  font-size: 0.875rem;
  flex: 1;
  min-width: 0;
  color: #f5a623;
}

.list__count {
  flex-shrink: 0;
  margin-left: 8px;
  font-size: 0.75rem;
  color: var(--text-secondary);
}

.list__cards {
  flex: 1;
  overflow-y: auto;
  padding: 0 8px 8px;
  display: flex;
  flex-direction: column;
  gap: 8px;
  min-height: 24px;
}

@media (max-width: 640px) {
  .list {
    width: calc(100vw - calc(var(--gap-main) * 2 + 32px));
    min-width: calc(100vw - calc(var(--gap-main) * 2 + 32px));
  }
}
</style>
