<script setup>
import { ref } from 'vue';

const statsData = ref([
    {title: 'Total Users', value: '$13,023', desc:'↗ 14% from last month'},
    {title: 'Revenue', value: '$123,415', desc:'↗ 26% from last month'},
    {title: 'New Orders', value: '123', desc:'↗ 5% from last month'},
    {title: 'Active Objects', value: '567', desc:'↗ 2% from last year'},
])

const isPositiveChange = (desc) => {
    return desc.includes('↗')
}
</script>

<template>
    <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 mb-6">
        <div v-for="(stat, index) in statsData" :key="index" class="stats bg-base-100 shadow dark:bg-white/5 dark:backdrop-blur-md dark:[--webkit-backdrop-filter:blur(10px)] dark:border-white/20">
        <div class="stat-title">{{ stat.title }}</div>
        <div class="stat-value">{{ stat.value }}</div>
        <div class="stat-desc" :class="{
            'text-green-500':isPositiveChange(stat.desc),
            'text-red-500':!isPositiveChange(stat.desc)
        }">{{ stat.desc }}</div>
        </div>
    </div>
</template>