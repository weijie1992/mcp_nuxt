<script setup lang="ts">
const route = useRoute();
</script>

<template>
  <nav
    class="bg-gradient-to-r from-indigo-600 via-purple-600 to-pink-600 shadow-xl"
  >
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
      <div class="flex justify-between items-center h-20">
        <!-- Logo/Brand -->
        <div class="flex items-center">
          <NuxtLink
            to="/"
            class="flex items-center space-x-2 group transition-transform duration-200 hover:scale-105"
          >
            <div
              class="w-10 h-10 bg-white rounded-lg flex items-center justify-center shadow-lg group-hover:shadow-xl transition-shadow"
            >
              <span
                class="text-2xl font-bold bg-gradient-to-r from-indigo-600 to-pink-600 bg-clip-text text-transparent"
              >
                N
              </span>
            </div>
            <span class="text-2xl font-bold text-white tracking-tight">
              Nuxt App
            </span>
          </NuxtLink>
        </div>

        <!-- Navigation Links -->
        <div class="hidden sm:flex sm:items-center sm:space-x-2">
          <NuxtLink
            to="/"
            :class="[
              'relative px-6 py-2.5 rounded-lg text-sm font-semibold transition-all duration-300',
              route.path === '/'
                ? 'bg-white text-indigo-600 shadow-lg transform scale-105'
                : 'text-white hover:bg-white/20 hover:backdrop-blur-sm hover:shadow-md'
            ]"
          >
            <span class="flex items-center space-x-2">
              <svg
                class="w-4 h-4"
                fill="none"
                stroke="currentColor"
                viewBox="0 0 24 24"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  stroke-width="2"
                  d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6"
                />
              </svg>
              <span>Home</span>
            </span>
          </NuxtLink>
          <NuxtLink
            to="/landing"
            :class="[
              'relative px-6 py-2.5 rounded-lg text-sm font-semibold transition-all duration-300',
              route.path === '/landing'
                ? 'bg-white text-indigo-600 shadow-lg transform scale-105'
                : 'text-white hover:bg-white/20 hover:backdrop-blur-sm hover:shadow-md'
            ]"
          >
            <span class="flex items-center space-x-2">
              <svg
                class="w-4 h-4"
                fill="none"
                stroke="currentColor"
                viewBox="0 0 24 24"
              >
                <path
                  stroke-linecap="round"
                  stroke-linejoin="round"
                  stroke-width="2"
                  d="M13 10V3L4 14h7v7l9-11h-7z"
                />
              </svg>
              <span>Landing Page</span>
            </span>
          </NuxtLink>
        </div>

        <!-- Mobile Menu Button -->
        <div class="sm:hidden">
          <button
            class="text-white p-2 rounded-lg hover:bg-white/20 transition-colors"
            aria-label="Menu"
          >
            <svg
              class="w-6 h-6"
              fill="none"
              stroke="currentColor"
              viewBox="0 0 24 24"
            >
              <path
                stroke-linecap="round"
                stroke-linejoin="round"
                stroke-width="2"
                d="M4 6h16M4 12h16M4 18h16"
              />
            </svg>
          </button>
        </div>
      </div>
    </div>
  </nav>
</template>
