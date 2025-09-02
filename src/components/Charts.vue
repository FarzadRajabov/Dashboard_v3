<script setup>
import { Doughnut, Line } from "vue-chartjs";
import {
  Chart as ChartJS,
  Title,
  Tooltip,
  Legend,
  LineElement,
  CategoryScale,
  LinearScale,
  PointElement,
  ArcElement,
  plugins,
} from "chart.js";
import { ref, onMounted } from "vue";

ChartJS.register(
  Title,
  Tooltip,
  Legend,
  LineElement,
  CategoryScale,
  LinearScale,
  PointElement,
  ArcElement
);

const linearChartKey = ref(0);
const doughnutChartKey = ref(0);

const revenueChartData = ref({
  labels: ["Jan", "Feb", "Mar", "Apr", "May", "Jun"],
  datasets: [
    {
      label: "Revenue ($)",
      data: [12000, 19000, 3000, 5000, 32425, 49399],
      fill: false,
      borderColor: "#E82561",
      backgroundColor: "#E82561",
      tension: 0.4,
    },
  ],
});

const doughnutChartData = ref({
  labels: ["Products", "Services", "Subscriptions", "Consulting"],
  datasets: [
    {
      data: [32, 25, 20, 20],
      backgroundColor: ["#E82561", "#ECE852", "#FFA24C"],
      borderWidth: 0,
      hoverOffset: 10,
    },
  ],
});

const LineChartOptions = ref({
  responsive: true,
  maintainAspectRatio: false,
  animations: {
    tension: {
      duration: 1000,
      easing: "linear",
      from: 1,
      to: 0,
      loop: false,
    },
  },
  plugins: {
    legend: {
      labels: {
        color: "#64748b",
      },
    },
  },
  scales: {
    x: {
      grid: {
        color: "rgba(0, 0, 0, 0.1)",
      },
      ticks: {
        color: "#64748b",
      },
    },
    y: {
      grid: {
        color: "rgba(0,0,0,0.1)",
      },
      ticks: {
        color: "#64748b",
      },
    },
  },
});

const doughnutChartOptions = ref({
  responsive: true,
  maintainAspectRatio: false,
  cutout: "10%",
  animations: {
    duration: 1000,
    easing: "easeOutQuart",
    animationScale: true,
    animatedRotate: true,
  },
  plugins: {
    legend: {
      position: "right",
      labels: {
        color: "#64748b",
        boxWidth: 12,
        padding: 16,
      },
    },
  },
  tooltip: {
    callbacks: {
      label: function (context) {
        return `${context.label}:${context.raw}%`;
      },
    },
  },
});

onMounted(() => {
  linearChartKey.value++;
  doughnutChartKey.value++;
});
</script>

<template>
  <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-6">
    <div
      class="bg-base-100 p-6 rounded-xl shadow-md dark:bg-white/5 dark:backdrop-blue-md dark:[--webkit-backdrop-filter:blur(10px)] dark:border-white/20"
    >
      <h2 class="text-lg font-semibold-mb-4">Monthly Revenue</h2>
      <Line
        :data="revenueChartData"
        :options="LineChartOptions"
        class="max-h-[300px]"
        :key="lineChartKey"
      />
    </div>
    <div
      class="bg-base-100 p-6 rounded-xl shadow-md dark:bg-white/5 dark:backdrop-blur-md dark:[--webkit-backdrop-filter:blur(10px)]"
    >
      <h2 class="text-lg font-semibold-mb-4">Revenue Sources</h2>
      <Doughnut
        :data="doughnutChartData"
        :options="doughnutChartData"
        class="max-h-[300px]"
        :key="doughnutChartKey"
      />
    </div>
  </div>
</template>
