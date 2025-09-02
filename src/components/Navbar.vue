<script setup>
defineProps({
  isDark: {
    type: Boolean,
    required: true,
  },
});
defineEmits(["toggle-drawer", "toggle-theme"]);
</script>

<template>
  <header class="navbar bg-base-100 border-b border-base-300 sticky top-0 z-10 shadow-sm">
    <!-- Drawer toggle -->
    <nav class="flex-none lg:hidden">
      <label @click="$emit('toggle-drawer')" class="btn btn-square btn-ghost">
        <Icon
          icon="line-md:close-to-menu-alt-transition"
          class="inline-block w-5 h-5"
        />
      </label>
    </nav>

    <!-- Search -->
    <section class="flex-1">
      <div class="form-control">
        <input
          type="text"
          placeholder="Search"
          class="input bordered w-48 ml-2 md:w-auto dark:bg-white/5 dark:backdrop-blur-md dark:border-white/10"
        />
      </div>
    </section>

    <!-- Actions -->
    <section class="flex gap-6">
      <!-- Dark/Light mode -->
      <button
        @click="$emit('toggle-theme')"
        class="btn btn-ghost btn-circle dark:bg-white/5 dark:backdrop-blur-md dark:border-white/10"
      >
        <Icon
          v-if="isDark"
          icon="line-md:moon-alt-to-sunny-outline-loop-transition"
          class="inline-block w-8 h-8"
        />
        <Icon
          v-else
          icon="line-md:sunny-outline-to-moon-alt-loop-transition"
          class="inline-block w-8 h-8"
        />
      </button>

      <!-- User dropdown -->
      <div class="dropdown dropdown-end">
        <button
          tabindex="0"
          role="button"
          class="btn btn-ghost btn-circle avatar"
        >
          <div class="w-10 rounded-full">
            <img src="../assets/user.jpg" alt="User" />
          </div>
        </button>
        <ul
          tabindex="0"
          class="mt-5 z-[1] p-2 shadow menu menu-sm dropdown-content bg-base-100 rounded-box w-56 space-y-3 dark:bg-backgroundDark font-semibold text-base"
        >
          <li><a>Profile</a></li>
          <li><a>Settings</a></li>
          <li><a>Logout</a></li>
        </ul>
      </div>
    </section>
  </header>
</template>
