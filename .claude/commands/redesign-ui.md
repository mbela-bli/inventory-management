# Redesign UI — SaaS Sidebar Layout

Redesign the Vue 3 app's UI into a modern SaaS-style interface.

## What this does
Replaces the horizontal top-nav with a vertical sidebar (240px), moves profile/language controls to the sidebar bottom, and applies consistent SaaS-style spacing and polish.

## Steps

### 1. Read current layout
Read these files first:
- `client/src/App.vue` — current nav structure and global styles
- `client/src/components/FilterBar.vue` — current sticky positioning
- `client/src/main.js` — all registered routes

### 2. Create Sidebar.vue (delegate to vue-expert)
Create `client/src/components/Sidebar.vue`:
- Fixed left sidebar, 240px wide, full viewport height
- Top: logo + app subtitle stacked vertically
- Middle: vertical nav links (one per route), each with a simple inline SVG icon, full-width, 40px height, left-border active indicator
- Bottom: LanguageSwitcher + ProfileMenu components
- Import useI18n and useAuth as App.vue currently does
- Active state: background #eff6ff, left border 3px solid #2563eb, text #2563eb
- Hover state: background #f8fafc, text #0f172a
- Nav item SVG icons: use simple 16x16 viewBox inline SVGs (no external icon library)

Routes to include:
  - / → Overview (grid icon)
  - /inventory → Inventory (box icon)
  - /orders → Orders (list icon)
  - /spending → Finance (chart bar icon)
  - /demand → Demand Forecast (trending up icon)
  - /restocking → Restocking (refresh/restock icon)
  - /reports → Reports (document icon)

### 3. Rewrite App.vue layout (delegate to vue-expert)
- Remove the entire <header class="top-nav"> block and its CSS
- New root layout: flex row, 100vh height
  ```html
  <div class="app">
    <Sidebar />
    <div class="main-wrapper">
      <FilterBar />
      <main class="main-content">
        <router-view />
      </main>
    </div>
  </div>
  ```
- .app: display flex, flex-direction row, min-height 100vh
- .main-wrapper: flex 1, display flex, flex-direction column, overflow-y auto, background #f1f5f9
- .main-content: flex 1, padding 1.5rem 2rem, max-width 1600px (keep)
- Keep all global utility classes (.card, .badge, .stats-grid, .table-container, table, th, td, .loading, .error, etc.)
- Import and register Sidebar component
- Keep ProfileDetailsModal and TasksModal in template (they're opened from Sidebar now)
- Keep loadTasks, addTask, deleteTask, toggleTask, tasks logic in setup()
- Pass @show-profile-details and @show-tasks events from Sidebar

### 4. Update FilterBar.vue (delegate to vue-expert)
Change sticky top from 70px to 0px.

### 5. Verify
Use Playwright to navigate to http://localhost:3000 and confirm:
- Sidebar is visible on the left
- All nav links work
- FilterBar sticks to top of content area
- No horizontal top bar visible
