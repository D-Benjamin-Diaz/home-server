# CLAUDE.md

Contexto para Claude Code cuando trabaja en este repo, sobre todo en el propio servidor.

## Reglas

- Responder siempre en español.
- Cada servicio corre en su propio contenedor Docker, definido con Docker Compose en `services/<servicio>/compose.yml`.
- Este repo es público y es la fuente de verdad: todo cambio queda aquí. Es parte del portafolio de Benjamin, así que debe estar limpio y documentado.
- Nunca subir secretos a este repo: ni contraseñas, ni llaves, ni tokens, ni números de serie, ni IPs públicas. Solo `.env.example` con valores de ejemplo.
- Los secretos viven cifrados con SOPS + age en el repo privado `home-server-secrets`.
- Por ahora Benjamin despliega a mano para aprender. Claude propone los comandos y no ejecuta nada en el servidor sin permiso.
- Pedir confirmación antes de borrar datos o de cambiar red, firewall o router.
- Fijar versiones de imágenes Docker. Nunca `:latest`.
- Hardware limitado: preferir servicios livianos. Jellyfin debe reproducir directo, sin transcodificar, con películas en 1080p.

## Estructura

```
README.md            # Descripción, servicios, despliegue y roadmap
CLAUDE.md            # Este archivo
docs/inventario.md   # Hardware, red, almacenamiento, servicios y accesos
docs/decisiones.md   # Registro de decisiones con su porqué
services/<servicio>/ # compose.yml + .env.example; data/ y .env ignorados por git
```

## Flujo de secretos

1. Agregar o cambiar una variable en `services/<servicio>/.env.example` (con valor de ejemplo) y hacer commit aquí.
2. Editar el secreto real en el repo privado: `sops ~/home-server-secrets/<servicio>.env`, y hacer commit allá.
3. Descifrar en el servidor: `sops -d ~/home-server-secrets/<servicio>.env > services/<servicio>/.env`.
4. Levantar: `cd services/<servicio> && docker compose up -d`.

La llave de age está en `~/.config/sops/age/keys.txt`. Nunca leerla, copiarla ni mostrarla.

## Datos del servidor

- iMac 2010, i3-550 (4 hilos), 12 GB RAM, GPU sin transcodificación útil.
- Ubuntu 24.04.5 LTS, host `home`, usuario `benji`. Docker 29.10 + Compose v5.
- `/` en 100 GB. Datos grandes en `/srv/data` (2.4 TB, ext4, LVM). Unos 230 GB libres en el VG.
- IP LAN fija por reserva en el router. Acceso por SSH en la LAN y por Tailscale desde fuera.
- `ufw`: entrante denegado, SSH solo desde la LAN, todo permitido en `tailscale0`. Ojo: Docker se salta `ufw` en los puertos publicados.

## Estado actual

- Fase 0 (limpieza), fase 1 (base) y fase 2 (Pi-hole) terminadas.
- Pi-hole `2026.11.0` activo en `services/pihole`, DNS global de la tailnet. Panel en 8080; el 80 queda libre para un reverse proxy.
- Jellyfin `12.4` en `services/jellyfin`, en despliegue. Puerto 8096 por LAN y Tailscale (Docker se salta ufw ahí); multimedia en `/srv/data/media` de solo lectura.
- No hay backups todavía.

## Próxima fase

Fase 3: Jellyfin y luego el stack *arr.

- Multimedia en `/srv/data` (por ejemplo `/srv/data/media`), montado en los contenedores.
- Sin transcodificación: no configurar aceleración por hardware; ajustar clientes para reproducción directa.
- Definir cómo exponer los puertos sin saltarse el firewall (publicar en la IP de Tailscale o reglas en `DOCKER-USER`).

Después: fase 4 Nextcloud familiar + backups, fase 5 dominio propio y acceso para familia, fase 6 sandbox tipo mini nube. Ver el roadmap en `README.md`.
