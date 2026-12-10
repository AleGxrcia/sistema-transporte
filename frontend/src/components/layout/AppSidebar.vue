<template>
  <aside class="sidebar" :class="{ collapsed: isCollapsed }">

    <!-- Logo -->
    <div class="sidebar-logo">
      <img src="/logo.svg" alt="Sistema de Transporte" class="logo-mark" />
      <div v-if="!isCollapsed" class="logo-text">
        <span class="logo-name">Transporte</span>
        <span class="logo-tagline">Sistema de gestión</span>
      </div>
    </div>

    <!-- Botón para colapsar -->
    <button class="collapse-btn" @click="isCollapsed = !isCollapsed">
      <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16"
        viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
        <path v-if="!isCollapsed" d="M15 18l-6-6 6-6"/>
        <path v-else d="M9 18l6-6-6-6"/>
      </svg>
    </button>

    <!-- Navegación -->
    <nav class="sidebar-nav">

      <div class="nav-section">
        <span class="nav-section-title" v-if="!isCollapsed">PRINCIPAL</span>
        <router-link to="/dashboard" class="nav-item">
          <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18"
            viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <rect x="3" y="3" width="7" height="7"/><rect x="14" y="3" width="7" height="7"/>
            <rect x="14" y="14" width="7" height="7"/><rect x="3" y="14" width="7" height="7"/>
          </svg>
          <span v-if="!isCollapsed">Dashboard</span>
        </router-link>

        <router-link to="/vehicles" class="nav-item">
          <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18"
            viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <rect x="1" y="3" width="15" height="13" rx="2"/>
            <path d="M16 8h4l3 3v5h-7V8z"/>
            <circle cx="5.5" cy="18.5" r="2.5"/><circle cx="18.5" cy="18.5" r="2.5"/>
          </svg>
          <span v-if="!isCollapsed">Vehículos</span>
        </router-link>

        <router-link to="/drivers" class="nav-item">
          <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18"
            viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"/>
            <circle cx="12" cy="7" r="4"/>
          </svg>
          <span v-if="!isCollapsed">Conductores</span>
        </router-link>

        <router-link to="/requests" class="nav-item">
          <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18"
            viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/>
            <polyline points="14 2 14 8 20 8"/>
          </svg>
          <span v-if="!isCollapsed">Solicitudes</span>
          <span v-if="!isCollapsed && pendingCount > 0" class="nav-badge">{{ pendingCount }}</span>
        </router-link>
      </div>

      <div class="nav-section">
        <span class="nav-section-title" v-if="!isCollapsed">OPERACIONES</span>

        <router-link to="/schedules" class="nav-item">
          <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18"
            viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <rect x="3" y="4" width="18" height="18" rx="2" ry="2"/>
            <line x1="16" y1="2" x2="16" y2="6"/><line x1="8" y1="2" x2="8" y2="6"/>
            <line x1="3" y1="10" x2="21" y2="10"/>
          </svg>
          <span v-if="!isCollapsed">Agenda</span>
        </router-link>

        <router-link to="/trips" class="nav-item">
          <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18"
            viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <polyline points="22 12 18 12 15 21 9 3 6 12 2 12"/>
          </svg>
          <span v-if="!isCollapsed">Historial de viajes</span>
        </router-link>

        <router-link to="/fuel" class="nav-item">
          <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18"
            viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M3 22V8a2 2 0 0 1 2-2h6a2 2 0 0 1 2 2v14"/>
            <path d="M3 22h10M13 8h2a2 2 0 0 1 2 2v3a2 2 0 0 0 2 2h0a2 2 0 0 0 2-2V9"/>
            <line x1="6" y1="2" x2="10" y2="2"/><line x1="8" y1="2" x2="8" y2="6"/>
          </svg>
          <span v-if="!isCollapsed">Combustible</span>
        </router-link>

        <router-link v-if="can('view', 'maintenance')" to="/maintenance" class="nav-item">
          <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18"
            viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M14.7 6.3a1 1 0 0 0 0 1.4l1.6 1.6a1 1 0 0 0 1.4 0l3.77-3.77a6 6 0 0 1-7.94 7.94l-6.91 6.91a2.12 2.12 0 0 1-3-3l6.91-6.91a6 6 0 0 1 7.94-7.94l-3.76 3.76z"/>
          </svg>
          <span v-if="!isCollapsed">Mantenimiento</span>
        </router-link>

        <router-link v-if="can('view', 'reports')" to="/reports" class="nav-item">
          <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18"
            viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <line x1="18" y1="20" x2="18" y2="10"/>
            <line x1="12" y1="20" x2="12" y2="4"/>
            <line x1="6" y1="20" x2="6" y2="14"/>
          </svg>
          <span v-if="!isCollapsed">Reportes</span>
        </router-link>
      </div>

      <div class="nav-section" v-if="can('view', 'users')">
        <span class="nav-section-title" v-if="!isCollapsed">ADMINISTRACIÓN</span>
        <router-link to="/users" class="nav-item">
          <svg xmlns="http://www.w3.org/2000/svg" width="18" height="18"
            viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M17 21v-2a4 4 0 0 0-4-4H5a4 4 0 0 0-4 4v2"/>
            <circle cx="9" cy="7" r="4"/>
            <path d="M23 21v-2a4 4 0 0 0-3-3.87"/>
            <path d="M16 3.13a4 4 0 0 1 0 7.75"/>
          </svg>
          <span v-if="!isCollapsed">Usuarios</span>
        </router-link>
      </div>

    </nav>

    <!-- Usuario en la parte inferior -->
    <div class="sidebar-user">
      <div class="sidebar-user-info" @click="$router.push('/profile')">
        <div class="user-avatar">{{ userInitials }}</div>
        <div class="user-info" v-if="!isCollapsed">
          <span class="user-name">{{ userName }}</span>
          <span class="user-role">{{ userRole }}</span>
        </div>
      </div>
      <button v-if="!isCollapsed" class="logout-btn" title="Cerrar sesión" @click="handleLogout">
        <svg xmlns="http://www.w3.org/2000/svg" width="16" height="16"
          viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4"/>
          <polyline points="16 17 21 12 16 7"/>
          <line x1="21" y1="12" x2="9" y2="12"/>
        </svg>
      </button>
    </div>

  </aside>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import { useAuthStore } from '@/stores/auth.store'
import { useAuth } from '@/composables/useAuth'
import { useRequestsStore } from '@/stores/requests.store'

const auth = useAuthStore()
const { logout, can } = useAuth()
const isCollapsed = ref(false)

function handleLogout() {
  logout()
}

// Badge de solicitudes pendientes
const requestsStore = useRequestsStore()
onMounted(() => requestsStore.fetchPending())
const pendingCount = computed(() => requestsStore.pendingCount)

const userName = computed(() => auth.user?.fullName || 'Usuario')
const userRole = computed(() => auth.currentRole || '')
const userInitials = computed(() => {
  const name = auth.user?.fullName || 'U'
  return name.split(' ').map(n => n[0]).join('').substring(0, 2).toUpperCase()
})
</script>

<style scoped>
.sidebar {
  width: 220px;
  min-width: 220px;
  background: var(--sidebar-bg);
  display: flex;
  flex-direction: column;
  height: 100vh;
  position: sticky;
  top: 0;
  transition: width 0.25s ease, min-width 0.25s ease;
  overflow: hidden;
}

.sidebar.collapsed {
  width: 64px;
  min-width: 64px;
}

/* Logo */
.sidebar-logo {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  min-height: 80px;
  margin: 0 0.75rem 0.5rem;
  padding: 1.25rem 0.5rem 1rem;
  border-bottom: 1px solid rgba(255, 255, 255, 0.07);
}

.sidebar.collapsed .sidebar-logo {
  justify-content: center;
  margin-inline: 0.5rem;
  padding-inline: 0;
}

.logo-mark {
  width: 38px;
  height: 38px;
  flex-shrink: 0;
  border-radius: 11px;
  box-shadow: 0 0 0 1px rgba(255, 255, 255, 0.08), 0 6px 18px rgba(52, 211, 153, 0.18);
}

.logo-text {
  display: flex;
  flex-direction: column;
  line-height: 1.1;
  white-space: nowrap;
}

.logo-name {
  font-family: var(--font-brand);
  font-size: 1.1rem;
  font-weight: 800;
  letter-spacing: -0.02em;
  color: var(--white);
}

.logo-tagline {
  margin-top: 4px;
  font-size: 0.6rem;
  font-weight: 700;
  letter-spacing: 0.14em;
  text-transform: uppercase;
  color: var(--mint-accent);
}

/* Botón colapsar */
.collapse-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 24px;
  height: 24px;
  background: var(--navy-hover);
  border: 1px solid var(--sidebar-border);
  border-radius: 50%;
  color: var(--sidebar-item);
  cursor: pointer;
  position: absolute;
  right: -12px;
  top: 72px;
  z-index: 10;
  transition: background 0.2s;
}

.collapse-btn:hover { background: var(--navy-active); color: var(--sidebar-item-strong); }

/* Navegación */
.sidebar-nav {
  flex: 1;
  overflow-y: auto;
  overflow-x: hidden;
  padding: 0.5rem 0;
}

.sidebar-nav::-webkit-scrollbar { width: 4px; }
.sidebar-nav::-webkit-scrollbar-thumb { background: var(--sidebar-border); border-radius: 4px; }

.nav-section {
  padding: 0.75rem 0 0.25rem;
}

.nav-section-title {
  display: block;
  font-size: 0.7rem;
  font-weight: 600;
  color: var(--sidebar-section);
  letter-spacing: 0.08em;
  padding: 0 1rem 0.5rem;
  white-space: nowrap;
}

/* Item de navegación */
.nav-item {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  padding: 0.6rem 1rem;
  color: var(--sidebar-item);
  text-decoration: none;
  font-size: 0.925rem;
  font-family: 'Inter', sans-serif;
  border-radius: 6px;
  margin: 0 0.5rem;
  transition: background 0.15s, color 0.15s;
  white-space: nowrap;
  position: relative;
}

.nav-item:hover {
  background: var(--sidebar-item-hover-bg);
  color: var(--sidebar-item-strong);
}

.nav-item.router-link-active {
  background: var(--blue);
  color: #fff;
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.18);
}

/* Acento de marca (mint) en el item activo */
.nav-item.router-link-active::before {
  content: '';
  position: absolute;
  left: 4px;
  top: 50%;
  transform: translateY(-50%);
  width: 3px;
  height: 18px;
  border-radius: 3px;
  background: var(--mint-accent);
}

.nav-item svg { flex-shrink: 0; }

/* Badge de notificaciones */
.nav-badge {
  margin-left: auto;
  background: var(--red);
  color: #fff;
  font-size: 0.75rem;
  font-weight: 700;
  padding: 1px 6px;
  border-radius: 999px;
  min-width: 18px;
  text-align: center;
}

/* Vista Usuario inferior */
.sidebar-user {
  display: flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.75rem 1rem;
  border-top: 1px solid var(--sidebar-border);
  margin-top: auto;
}

.sidebar-user-info {
  display: flex;
  align-items: center;
  gap: 0.75rem;
  flex: 1;
  min-width: 0;
  padding: 0.25rem;
  border-radius: 6px;
  cursor: pointer;
  transition: background 0.2s;
}

.sidebar-user-info:hover {
  background: var(--sidebar-item-hover-bg);
}

.logout-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  width: 32px;
  height: 32px;
  min-width: 32px;
  border-radius: 6px;
  border: none;
  background: transparent;
  color: var(--sidebar-item);
  cursor: pointer;
  transition: background 0.2s, color 0.2s;
}

.logout-btn:hover {
  background: var(--sidebar-item-hover-bg);
  color: var(--red);
}

.user-avatar {
  width: 36px;
  height: 36px;
  min-width: 36px;
  background: var(--blue);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 0.8rem;
  font-weight: 700;
  color: #fff;
}

.user-info {
  display: flex;
  flex-direction: column;
  overflow: hidden;
}

.user-name {
  font-size: 0.85rem;
  font-weight: 600;
  color: var(--sidebar-item-strong);
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

.user-role {
  font-size: 0.75rem;
  color: var(--sidebar-section);
}
</style>