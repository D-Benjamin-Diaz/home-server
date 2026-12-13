# Inventario del servidor

Estado al cerrar la fase 1 (diciembre 2026).

## Hardware y sistema operativo

| Elemento | Valor |
| --- | --- |
| Equipo | iMac11,3 (finales de 2010) |
| CPU | Intel Core i3-550, 2 núcleos / 4 hilos |
| RAM | 12 GB |
| GPU | AMD Radeon HD 5730/6570M, sin transcodificación de video útil |
| Disco | 2.7 TB |
| SO | Ubuntu 24.04.5 LTS, kernel 6.8 |
| Host | `home` |
| Usuario | `benji` |
| Contenedores | Docker 29.10 + Docker Compose v5 |
| Otros | Claude Code instalado para asistir en la administración |

## Almacenamiento

Todo el disco está en LVM, con un volume group `ubuntu-vg` de 2.73 TB.

| Volumen lógico | Tamaño | Sistema de archivos | Montaje | Uso |
| --- | --- | --- | --- | --- |
| `ubuntu-lv` | 100 GB | ext4 | `/` | Sistema, Docker y configuración de servicios |
| `data-lv` | 2.4 TB | ext4 (etiqueta `data`) | `/srv/data` | Datos grandes: multimedia, archivos de la familia |

- `/srv/data` se monta al arrancar desde `/etc/fstab` y su dueño es `benji`.
- Multimedia en `/srv/data/media/peliculas` y `/srv/data/media/series`.
- Quedan unos 230 GB libres en el VG como reserva para crecer cualquiera de los dos volúmenes con `lvextend`.
- **No hay backups todavía.** Se resuelve en la fase 4.

## Red

- El servidor está conectado a la LAN de la casa, detrás del router del ISP (AT&T BGW320-500).
- Tiene una IP LAN fija, reservada por DHCP en el router.
- El router no permite cambiar el DNS que entrega por DHCP, por eso Pi-hole no es el DNS de la LAN completa (ver [decisiones](decisiones.md)).
- Tailscale está instalado. Pi-hole es el DNS global de la tailnet: nameserver personalizado con "Override DNS" activo en la consola de Tailscale. Los equipos de la tailnet bloquean anuncios estén en casa o fuera.

## Firewall

`ufw` activo con esta política:

| Regla | Detalle |
| --- | --- |
| Entrante por defecto | Denegado |
| SSH (22/tcp) | Solo desde la subred de la LAN |
| Interfaz `tailscale0` | Todo permitido |

**Pendiente:** los puertos que publica Docker se saltan las reglas de `ufw` (Docker escribe sus propias reglas de iptables). Hay que resolverlo antes de exponer servicios a la familia, por ejemplo publicando puertos solo en la IP de Tailscale o usando la cadena `DOCKER-USER`.

## Servicios

| Servicio | Imagen | Puertos en el host | Datos | Estado |
| --- | --- | --- | --- | --- |
| Pi-hole | `pihole/pihole:2026.11.0` | 53/tcp, 53/udp, 8080 → 80 (panel web) | `services/pihole/data/etc-pihole` | Activo. Probado: bloquea `doubleclick.net` y resuelve `google.com` |
| Jellyfin | `jellyfin/jellyfin:12.4` | 8096, en todas las interfaces (LAN y Tailscale) | `services/jellyfin/data/` (config y caché); multimedia en `/srv/data/media` (solo lectura) | En despliegue (fase 3) |

## Accesos

| Medio | Desde dónde |
| --- | --- |
| SSH | LAN de la casa |
| Tailscale (SSH y servicios) | Cualquier lugar, desde equipos de la tailnet |
| Panel de Pi-hole | Puerto 8080 por LAN o Tailscale |
| Jellyfin | Puerto 8096 por LAN o Tailscale |

## Repositorios

| Repo | Visibilidad | Ubicación en el servidor | Contenido |
| --- | --- | --- | --- |
| `home-server` | Público | `~/home-server` | Configuración, documentación y `.env.example` |
| `home-server-secrets` | Privado | `~/home-server-secrets` | Archivos `.env` cifrados con SOPS + age |

- La regla de `.sops.yaml` cifra todo archivo que termine en `.env`.
- La llave privada de age está en `~/.config/sops/age/keys.txt`, con un respaldo fuera del servidor.
