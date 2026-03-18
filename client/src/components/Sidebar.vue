<template>
  <aside class="sidebar" :class="{ collapsed }">
    <div class="logo-area">
      <div class="logo-text" v-show="!collapsed">
        <h1>{{ t('nav.companyName') }}</h1>
        <span class="subtitle">{{ t('nav.subtitle') }}</span>
      </div>
      <button class="toggle-btn" @click="toggleCollapsed" :title="collapsed ? 'Expand sidebar' : 'Collapse sidebar'">
        <!-- Left-pointing chevron; rotates 180deg when collapsed -->
        <svg width="14" height="14" viewBox="0 0 14 14" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="chevron-icon" :class="{ rotated: collapsed }">
          <polyline points="9,2 4,7 9,12"/>
        </svg>
      </button>
    </div>

    <nav class="nav-section">
      <router-link
        to="/"
        :class="{ active: route.path === '/' }"
        :title="collapsed ? t('nav.overview') : undefined"
      >
        <svg width="16" height="16" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.5">
          <rect x="1" y="1" width="6" height="6" rx="1"/>
          <rect x="9" y="1" width="6" height="6" rx="1"/>
          <rect x="1" y="9" width="6" height="6" rx="1"/>
          <rect x="9" y="9" width="6" height="6" rx="1"/>
        </svg>
        <span v-show="!collapsed" class="nav-label">{{ t('nav.overview') }}</span>
      </router-link>

      <router-link
        to="/inventory"
        :class="{ active: route.path.startsWith('/inventory') }"
        :title="collapsed ? t('nav.inventory') : undefined"
      >
        <svg width="16" height="16" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.5">
          <path d="M8 1L14 4.5V11.5L8 15L2 11.5V4.5L8 1Z"/>
          <path d="M8 1V15"/>
          <path d="M2 4.5L8 8L14 4.5"/>
        </svg>
        <span v-show="!collapsed" class="nav-label">{{ t('nav.inventory') }}</span>
      </router-link>

      <router-link
        to="/orders"
        :class="{ active: route.path.startsWith('/orders') }"
        :title="collapsed ? t('nav.orders') : undefined"
      >
        <svg width="16" height="16" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.5">
          <rect x="2" y="1" width="12" height="14" rx="1"/>
          <line x1="5" y1="5" x2="11" y2="5"/>
          <line x1="5" y1="8" x2="11" y2="8"/>
          <line x1="5" y1="11" x2="9" y2="11"/>
        </svg>
        <span v-show="!collapsed" class="nav-label">{{ t('nav.orders') }}</span>
      </router-link>

      <router-link
        to="/spending"
        :class="{ active: route.path.startsWith('/spending') }"
        :title="collapsed ? t('nav.finance') : undefined"
      >
        <svg width="16" height="16" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.5">
          <line x1="1" y1="14" x2="15" y2="14"/>
          <rect x="2" y="8" width="3" height="6"/>
          <rect x="6.5" y="5" width="3" height="9"/>
          <rect x="11" y="2" width="3" height="12"/>
        </svg>
        <span v-show="!collapsed" class="nav-label">{{ t('nav.finance') }}</span>
      </router-link>

      <router-link
        to="/demand"
        :class="{ active: route.path.startsWith('/demand') }"
        :title="collapsed ? t('nav.demandForecast') : undefined"
      >
        <svg width="16" height="16" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.5">
          <polyline points="1,12 5,7 9,9 15,3"/>
          <polyline points="11,3 15,3 15,7"/>
        </svg>
        <span v-show="!collapsed" class="nav-label">{{ t('nav.demandForecast') }}</span>
      </router-link>

      <router-link
        to="/restocking"
        :class="{ active: route.path.startsWith('/restocking') }"
        :title="collapsed ? 'Restocking' : undefined"
      >
        <svg width="16" height="16" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.5">
          <path d="M13.5 8A5.5 5.5 0 1 1 8 2.5"/>
          <polyline points="11,1 14,4 11,7"/>
          <line x1="14" y1="4" x2="8" y2="4"/>
        </svg>
        <span v-show="!collapsed" class="nav-label">Restocking</span>
      </router-link>

      <router-link
        to="/reports"
        :class="{ active: route.path.startsWith('/reports') }"
        :title="collapsed ? 'Reports' : undefined"
      >
        <svg width="16" height="16" viewBox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="1.5">
          <rect x="3" y="1" width="10" height="14" rx="1"/>
          <line x1="6" y1="5" x2="10" y2="5"/>
          <line x1="6" y1="8" x2="10" y2="8"/>
          <line x1="6" y1="11" x2="9" y2="11"/>
        </svg>
        <span v-show="!collapsed" class="nav-label">Reports</span>
      </router-link>
    </nav>

    <div class="bottom-section">
      <LanguageSwitcher v-show="!collapsed" />
      <ProfileMenu
        v-show="!collapsed"
        @show-profile-details="$emit('show-profile-details')"
        @show-tasks="$emit('show-tasks')"
      />
    </div>
  </aside>
</template>

<script>
import { ref, onMounted, onUnmounted } from 'vue'
import { useRoute } from 'vue-router'
import { useI18n } from '../composables/useI18n'
import LanguageSwitcher from './LanguageSwitcher.vue'
import ProfileMenu from './ProfileMenu.vue'

export default {
  name: 'Sidebar',
  components: {
    LanguageSwitcher,
    ProfileMenu
  },
  emits: ['show-profile-details', 'show-tasks', 'update:collapsed'],
  setup(props, { emit }) {
    const route = useRoute()
    const { t } = useI18n()

    const collapsed = ref(false)

    const toggleCollapsed = () => {
      collapsed.value = !collapsed.value
      emit('update:collapsed', collapsed.value)
    }

    // Auto-collapse on narrow screens
    const resizeHandler = () => {
      const shouldCollapse = window.innerWidth < 768
      if (collapsed.value !== shouldCollapse) {
        collapsed.value = shouldCollapse
        emit('update:collapsed', collapsed.value)
      }
    }

    onMounted(() => {
      resizeHandler()
      window.addEventListener('resize', resizeHandler)
    })

    onUnmounted(() => {
      window.removeEventListener('resize', resizeHandler)
    })

    return {
      route,
      t,
      collapsed,
      toggleCollapsed
    }
  }
}
</script>

<style scoped>
.sidebar {
  position: fixed;
  top: 0;
  left: 0;
  width: 240px;
  height: 100vh;
  background: #ffffff;
  border-right: 1px solid #e2e8f0;
  box-shadow: 2px 0 8px rgba(0, 0, 0, 0.04);
  z-index: 100;
  display: flex;
  flex-direction: column;
  /* Animate width between expanded and collapsed */
  transition: width 0.2s ease;
  overflow: hidden;
}

.sidebar.collapsed {
  width: 56px;
}

.logo-area {
  padding: 1.5rem 1.25rem 1rem;
  border-bottom: 1px solid #e2e8f0;
  display: flex;
  align-items: center;
  justify-content: space-between;
  min-height: 72px;
  /* Prevent content from being clipped during transition */
  overflow: hidden;
}

.sidebar.collapsed .logo-area {
  justify-content: center;
  padding: 1rem 0;
}

.logo-text {
  display: flex;
  flex-direction: column;
  overflow: hidden;
  white-space: nowrap;
}

.logo-area h1 {
  font-size: 1rem;
  font-weight: 700;
  color: #0f172a;
  letter-spacing: -0.025em;
}

.logo-area .subtitle {
  font-size: 0.75rem;
  color: #64748b;
  margin-top: 0.125rem;
}

.toggle-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 24px;
  height: 24px;
  flex-shrink: 0;
  background: transparent;
  border: 1px solid #e2e8f0;
  border-radius: 6px;
  cursor: pointer;
  color: #64748b;
  transition: background 0.15s ease, color 0.15s ease, border-color 0.15s ease;
}

.toggle-btn:hover {
  background: #f8fafc;
  color: #0f172a;
  border-color: #cbd5e1;
}

.chevron-icon {
  transition: transform 0.2s ease;
}

/* When collapsed, chevron points right (flip 180deg) */
.chevron-icon.rotated {
  transform: rotate(180deg);
}

.nav-section {
  padding: 0.75rem 0;
  flex: 1;
  overflow-y: auto;
  overflow-x: hidden;
  display: flex;
  flex-direction: column;
}

.nav-section a {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  height: 40px;
  padding: 0 1.25rem;
  font-size: 0.875rem;
  font-weight: 500;
  color: #64748b;
  text-decoration: none;
  transition: background 0.15s ease, color 0.15s ease;
  white-space: nowrap;
}

.nav-section a:hover {
  background: #f8fafc;
  color: #0f172a;
}

/* Active state uses border-left, so we adjust padding-left to prevent text shift */
.nav-section a.active {
  background: #eff6ff;
  color: #2563eb;
  border-left: 3px solid #2563eb;
  padding-left: 1rem;
}

/* When sidebar is collapsed, center icons and remove gap/padding */
.sidebar.collapsed .nav-section a {
  justify-content: center;
  padding: 0;
  gap: 0;
}

/* Active border-left adjustment is not needed in collapsed mode */
.sidebar.collapsed .nav-section a.active {
  padding-left: 0;
  border-left: none;
  /* Use a left border on the sidebar edge via box-shadow instead */
  box-shadow: inset 3px 0 0 #2563eb;
}

.nav-label {
  overflow: hidden;
  white-space: nowrap;
}

.bottom-section {
  margin-top: auto;
  border-top: 1px solid #e2e8f0;
  padding: 0.75rem 1rem;
  display: flex;
  align-items: center;
  justify-content: space-between;
}
</style>
