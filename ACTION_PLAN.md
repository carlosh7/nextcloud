# Plan de acción — nextcloud
- [x] Poblado con stack real endurecido (ago-2026): compose `nextcloud:31` + MariaDB 11.4 + Redis 7, red interna sin puertos BD expuestos, app solo en `127.0.0.1:8080` para proxear por Caddy, `.env.example` con secretos obligatorios, README con despliegue/mantenimiento/HTTPS. (P3 → completado)
- [ ] Desplegar realmente en el host homelab y conectar al Caddyfile (requiere servidor destino). (S)

