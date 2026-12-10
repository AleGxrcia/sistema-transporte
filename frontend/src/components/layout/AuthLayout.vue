<template>
  <div class="auth-layout">
    <aside class="brand-panel">
      <div class="brand-lockup">
        <img src="/logo.svg" alt="" class="brand-mark" />
        <div class="brand-text">
          <span class="brand-name">Transporte</span>
          <span class="brand-tagline">Sistema de gestión</span>
        </div>
      </div>

      <div class="brand-pitch">
        <h2>Tu flota, <span>bajo control</span>.</h2>
        <p>Solicitudes, vehículos, conductores y costos de operación en un solo lugar.</p>
        <ul>
          <li>Asignación de vehículos y conductores sin conflictos de horario</li>
          <li>Alertas de mantenimiento y licencias por vencer</li>
          <li>Reportes mensuales exportables a PDF y Excel</li>
        </ul>
      </div>

      <p class="brand-footer">© {{ year }} · Sistema de Gestión de Transporte</p>
    </aside>

    <main class="auth-main">
      <div class="brand-lockup brand-lockup--compact">
        <img src="/logo.svg" alt="" class="brand-mark" />
        <div class="brand-text">
          <span class="brand-name">Transporte</span>
          <span class="brand-tagline">Sistema de gestión</span>
        </div>
      </div>
      <slot />
    </main>
  </div>
</template>

<script setup>
const year = new Date().getFullYear()
</script>

<style scoped>
.auth-layout {
  min-height: 100vh;
  display: grid;
  grid-template-columns: minmax(0, 45fr) minmax(0, 55fr);
  background: var(--bg);
}

/* Panel de marca */
.brand-panel {
  position: sticky;
  top: 0;
  height: 100vh;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  padding: 3.5rem 4rem;
  color: var(--white);
  background:
    radial-gradient(120% 80% at 0% 100%, rgba(52, 211, 153, 0.16), transparent 60%),
    radial-gradient(90% 70% at 100% 0%, rgba(59, 130, 246, 0.22), transparent 60%),
    var(--navy);
  overflow: hidden;
}

.brand-lockup {
  display: flex;
  align-items: center;
  gap: 0.875rem;
}

.brand-mark {
  width: 48px;
  height: 48px;
  border-radius: 14px;
  box-shadow: 0 0 0 1px rgba(255, 255, 255, 0.08), 0 8px 24px rgba(52, 211, 153, 0.2);
}

.brand-text {
  display: flex;
  flex-direction: column;
  line-height: 1.05;
}

.brand-name {
  font-family: var(--font-brand);
  font-weight: 800;
  font-size: 1.45rem;
  letter-spacing: -0.02em;
}

.brand-tagline {
  margin-top: 5px;
  font-size: 0.66rem;
  font-weight: 700;
  letter-spacing: 0.16em;
  text-transform: uppercase;
  color: var(--mint-accent);
}

.brand-pitch h2 {
  font-family: var(--font-brand);
  font-weight: 800;
  font-size: 2.4rem;
  line-height: 1.15;
  letter-spacing: -0.03em;
  max-width: 440px;
}

.brand-pitch h2 span {
  background: linear-gradient(90deg, var(--mint-accent), var(--blue));
  -webkit-background-clip: text;
  background-clip: text;
  color: transparent;
}

.brand-pitch p {
  margin-top: 1rem;
  max-width: 420px;
  line-height: 1.6;
  color: #9ca3af;
}

.brand-pitch ul {
  list-style: none;
  margin-top: 1.75rem;
  display: grid;
  gap: 0.75rem;
  font-size: 0.92rem;
  color: #d1d5db;
}

.brand-pitch li {
  display: flex;
  align-items: center;
  gap: 0.75rem;
}

.brand-pitch li::before {
  content: '';
  flex-shrink: 0;
  width: 7px;
  height: 7px;
  border-radius: 50%;
  background: var(--mint-accent);
}

.brand-footer {
  font-size: 0.78rem;
  color: #6b7280;
}

/* Contenido (formulario) */
.auth-main {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  padding: 2rem 1.5rem;
}

.brand-lockup--compact {
  display: none;
  margin-bottom: 1.75rem;
}

.brand-lockup--compact .brand-name { color: var(--text); }
.brand-lockup--compact .brand-tagline { color: var(--mint-dark); }

/* En pantallas pequeñas el panel se oculta y el logo pasa sobre el formulario */
@media (max-width: 900px) {
  .auth-layout { grid-template-columns: 1fr; }
  .brand-panel { display: none; }
  .brand-lockup--compact { display: flex; }
}
</style>
