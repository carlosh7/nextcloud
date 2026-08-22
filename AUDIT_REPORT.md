# Nota de auditoría breve — nextcloud

**Tipo**: Repo vacío. **Score: 5/100**

Solo contiene un README. Sin código, sin compose, sin configuración.
Decidir: borrarlo o usarlo para alojar el stack Nextcloud real (compose + hardening).

*Generada por la auditoría integral ago-2026.*

## Ejecución ago-2026
✅ Repo poblado con stack real endurecido: `docker-compose.yml` (nextcloud:31 + MariaDB 11.4 + Redis 7, red interna, app solo `127.0.0.1:8080` para Caddy), `.env.example` con secretos obligatorios y README de despliegue/mantenimiento.

