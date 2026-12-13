# Registro de decisiones

Decisiones de diseño del servidor, con su contexto y su porqué. Las nuevas van al final.

## 1. Un contenedor por servicio, con Docker Compose

**Decisión:** cada servicio vive en `services/<servicio>/` con su propio `compose.yml`.
**Por qué:** cada servicio se levanta, actualiza o borra sin tocar los demás, y la configuración completa queda versionada en el repo.

## 2. El repo público es la fuente de verdad

**Decisión:** todo cambio de configuración pasa por este repo. Lo que no está aquí no existe.
**Por qué:** permite reconstruir el servidor desde cero, deja historial de cada cambio y sirve como portafolio.

## 3. Secretos con SOPS + age en un repo privado

**Decisión:** los `.env` reales se cifran con SOPS + age y viven en el repo privado `home-server-secrets`. El repo público solo lleva `.env.example`.
**Por qué:** los secretos quedan versionados y respaldados sin exponerse. age es simple, sin servidor de llaves. Tener dos repos evita que un error de `.gitignore` filtre algo al público.
**Riesgo:** si se pierde la llave de age se pierden los secretos. Por eso hay un respaldo de la llave fuera del servidor.

## 4. Versiones de imágenes fijadas

**Decisión:** nunca usar `:latest`. Cada `compose.yml` fija una versión exacta.
**Por qué:** las actualizaciones son explícitas, quedan en el historial y se pueden revertir.

## 5. Disco: LVM con raíz pequeña y volumen de datos aparte

**Decisión:** `/` en un volumen de 100 GB y los datos en `data-lv` de 2.4 TB montado en `/srv/data`, dejando unos 230 GB sin asignar.
**Por qué:** si los datos llenan su volumen, el sistema sigue funcionando. La reserva sin asignar permite crecer cualquiera de los dos volúmenes sin reparticionar.

## 6. IP fija por reserva en el router

**Decisión:** la IP LAN del servidor se fija con una reserva DHCP en el router, no con configuración estática en el servidor.
**Por qué:** un solo lugar para administrar las IPs de la casa y menos riesgo de conflictos.

## 7. Pi-hole como DNS de la tailnet, no de la LAN

**Contexto:** el router del ISP (AT&T BGW320-500) no permite cambiar el DNS que entrega por DHCP.
**Opciones consideradas:**
- Pi-hole como servidor DHCP de la casa.
- Poner un router propio detrás del del ISP.
- Pi-hole como DNS global de la tailnet.

**Decisión:** Pi-hole es el nameserver global de Tailscale, con "Override DNS" activo.
**Por qué:** en la casa viven roommates, y las dos primeras opciones ponen en riesgo el internet de todos si el servidor falla. Con Tailscale, los equipos propios bloquean anuncios en casa y fuera, y nadie más depende del servidor.
**Futuro:** un router propio sigue siendo una opción.

## 8. Panel de Pi-hole en el puerto 8080

**Decisión:** el panel web de Pi-hole se publica en 8080 y no en 80.
**Por qué:** el puerto 80 queda libre para un reverse proxy que agrupe todos los servicios más adelante.

## 9. Firewall: denegar entrante, SSH solo por LAN, Tailscale abierto

**Decisión:** `ufw` deniega todo lo entrante por defecto, permite SSH solo desde la subred de la LAN y todo en la interfaz `tailscale0`.
**Por qué:** el acceso remoto pasa por Tailscale, que ya autentica cada equipo. No se abre ningún puerto al internet.
**Pendiente:** Docker se salta `ufw` en los puertos que publica. Hay que resolverlo antes de abrir servicios a la familia.

## 10. Jellyfin con reproducción directa

**Decisión:** Jellyfin servirá video sin transcodificar, con películas en 1080p.
**Por qué:** el i3-550 y la GPU del iMac no tienen transcodificación útil. Con reproducción directa el servidor solo entrega el archivo.

## 11. Despliegue manual por ahora

**Decisión:** Benjamin despliega cada cambio a mano en el servidor. Claude propone los comandos pero no ejecuta nada sin permiso.
**Por qué:** el objetivo es aprender. La automatización (CI/CD, GitOps) puede llegar en una fase posterior.

## 12. Jellyfin publicado solo en la IP de Tailscale

**Contexto:** Docker se salta `ufw` en los puertos que publica, y en la casa viven roommates.
**Opciones consideradas:**
- Publicar en `0.0.0.0` (LAN + Tailscale) y confiar en el login de Jellyfin.
- Publicar en `0.0.0.0` y filtrar con reglas en la cadena `DOCKER-USER`.
- Publicar solo en la IP de Tailscale del servidor.

**Decisión:** el puerto 8096 se publica solo en la IP de Tailscale, definida en `JELLYFIN_BIND_IP` dentro del `.env`.
**Por qué:** es la opción más simple que no depende de `ufw`: desde la LAN el puerto ni siquiera existe, y por Tailscale cada equipo ya está autenticado. Sigue el mismo criterio que Pi-hole (servicios propios por la tailnet).
**Costo:** un televisor o equipo sin cliente de Tailscale no puede ver Jellyfin. Si hace falta, se revisa con reglas en `DOCKER-USER`.

## 13. Multimedia montada de solo lectura

**Decisión:** `/srv/data/media` se monta en Jellyfin con `:ro`, y los metadatos e imágenes se guardan en su carpeta de configuración.
**Por qué:** Jellyfin solo necesita leer los archivos. Así un error de configuración o un bug no puede borrar ni modificar la biblioteca, que todavía no tiene backup.
