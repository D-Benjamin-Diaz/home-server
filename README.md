# home-server

Servidor casero en un iMac de 2010 con Ubuntu Server 24.04. Cada servicio corre en su propio contenedor Docker, definido con Docker Compose, y este repositorio es la fuente de verdad de toda la configuración.

El objetivo es aprender a operar infraestructura de verdad a pequeña escala: red, almacenamiento, secretos, contenedores y, más adelante, servicios para la familia y un sandbox tipo nube propia.

## Hardware

| Componente | Detalle |
| --- | --- |
| Equipo | iMac11,3 (finales de 2010) |
| CPU | Intel Core i3-550, 2 núcleos / 4 hilos |
| RAM | 12 GB |
| GPU | AMD Radeon HD 5730/6570M (sin transcodificación de video útil) |
| Disco | 2.7 TB, con LVM |
| SO | Ubuntu 24.04.5 LTS, kernel 6.8 |

Es hardware limitado, así que se prefieren servicios livianos y la reproducción de video directa, sin transcodificar.

Más detalle en [docs/inventario.md](docs/inventario.md).

## Servicios activos

| Servicio | Carpeta | Imagen | Puertos | Uso |
| --- | --- | --- | --- | --- |
| Pi-hole | [services/pihole](services/pihole) | `pihole/pihole:2026.11.0` | 53 tcp/udp, panel en 8080 | DNS con bloqueo de anuncios para toda la tailnet |
| Jellyfin | [services/jellyfin](services/jellyfin) | `jellyfin/jellyfin:12.4` | 8096, por LAN y Tailscale | Películas y series con reproducción directa |

El puerto 80 queda libre a propósito para un reverse proxy futuro.

## Estructura del repo

```
home-server/
├── README.md            # Este archivo
├── CLAUDE.md            # Contexto y reglas para Claude Code en el servidor
├── docs/
│   ├── inventario.md    # Hardware, red, almacenamiento, servicios y accesos
│   └── decisiones.md    # Registro de decisiones y su porqué
└── services/
    └── <servicio>/
        ├── compose.yml   # Definición del contenedor
        ├── .env.example  # Variables necesarias, sin valores reales
        └── data/         # Datos persistentes (ignorado por git)
```

## Secretos

Este repo es público y nunca lleva secretos. Cada servicio trae un `.env.example` con los nombres de las variables. Los valores reales viven cifrados con [SOPS](https://github.com/getsops/sops) + [age](https://github.com/FiloSottile/age) en un repo privado aparte (`home-server-secrets`), clonado en `~/home-server-secrets`. El `.env` descifrado solo existe en el servidor y está en `.gitignore`.

## Cómo desplegar un servicio

```bash
cd ~/home-server
git pull

# Descifrar el .env del servicio desde el repo privado
sops -d ~/home-server-secrets/<servicio>.env > services/<servicio>/.env

# Levantar el contenedor
cd services/<servicio>
docker compose up -d
docker compose ps
```

Para actualizar un servicio se cambia la versión fijada de la imagen en su `compose.yml`, se hace commit y luego `docker compose pull && docker compose up -d` en el servidor. Nunca se usa `:latest`.

## Roadmap

- [x] **Fase 0, limpieza:** se borraron proyectos, repos y configuración vieja.
- [x] **Fase 1, base:** repos público y privado, secretos con SOPS + age, IP fija, firewall, disco de datos.
- [x] **Fase 2, Pi-hole:** DNS con bloqueo de anuncios para la tailnet (adelantada).
- [ ] **Fase 3, multimedia:** Jellyfin (en curso) y luego el stack *arr.
- [ ] **Fase 4, nube familiar:** Nextcloud y backups (hoy no hay ningún backup).
- [ ] **Fase 5, acceso externo:** dominio propio y acceso para la familia fuera de casa.
- [ ] **Fase 6, sandbox:** mini nube propia con bases de datos, APIs y funciones.
- [ ] **Futuro:** más máquinas en el cluster.

Las decisiones de diseño y su porqué están en [docs/decisiones.md](docs/decisiones.md).
