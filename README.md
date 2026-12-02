# Acceso a datos · We-Are

Página pública de consentimiento del login OAuth del núcleo de datos de We-Are (Supabase).
Cuando alguien conecta su asistente de IA (Claude Code, Codex) al MCP de datos, Supabase lo manda
a `oauth/consent/` para entrar con su mail de We-Are y aprobar o rechazar el acceso.

- Solo HTML, CSS y JS estáticos, publicados con GitHub Pages.
- No tiene secretos: `config.js` lleva la URL del proyecto y la clave **pública** (sola no abre nada).
- La sesión de la página vive solo en la pestaña (`sessionStorage`).
- Lo que el asistente puede ver después lo decide la RLS del núcleo, con el login de la persona.

Plataforma: `Murph-We-Are/plataforma-datos-prueba` (Edge Function `mcp`).
