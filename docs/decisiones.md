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

## 12. Jellyfin visible por LAN y Tailscale

**Decisión:** el puerto 8096 se publica en todas las interfaces (`"8096:8096/tcp"`), así que Jellyfin se ve desde la LAN y desde la tailnet.
**Por qué:** los equipos de la casa sin cliente de Tailscale, como un televisor, también pueden verlo. El router no tiene puertos abiertos, así que desde internet no se llega.
**Costo:** Docker se salta `ufw` en este puerto, y cualquiera en la LAN (roommates incluidos) ve la pantalla de login. Cada cuenta tiene contraseña. Si hace falta restringir, se filtra con reglas en la cadena `DOCKER-USER`.

## 13. Multimedia montada de solo lectura

**Decisión:** `/srv/data/media` se monta en el contenedor como `/media:ro`.
**Por qué:** Jellyfin solo necesita leer los videos. Así un error de configuración o un bug no puede borrar ni modificar la biblioteca, que todavía no tiene backup.
**Costo:** Jellyfin no puede guardar imágenes ni archivos `.nfo` junto a los videos; los guarda en su carpeta de configuración.

## 14. Jellyfin corre como benji, no como root

**Decisión:** el contenedor corre con `user: "1000:1000"`, el UID y GID de `benji`.
**Por qué:** mínimo privilegio. Jellyfin está expuesto en la LAN y analiza archivos de video con ffmpeg; si alguien explota una falla, actúa como `benji` y no como root del servidor. Además, todo lo que crea queda a nombre de `benji`.
**Costo:** las carpetas `data/config` y `data/cache` deben crearse antes del primer `docker compose up`. Si no, Docker las crea como root y Jellyfin falla con `Access to the path '/config/log' is denied`. Arreglo: `sudo chown -R benji:benji data`.

## 15. Redes locales definidas a mano en network.xml

**Decisión:** se crea `services/jellyfin/data/config/config/network.xml` (con el contenedor parado) con las subredes locales:

```xml
<?xml version="1.0" encoding="utf-8"?>
<NetworkConfiguration xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema">
  <LocalNetworkSubnets>
    <string>192.168.1.0/24</string>
    <string>100.64.0.0/10</string>
  </LocalNetworkSubnets>
</NetworkConfiguration>
```

**Por qué:** dentro de Docker, Jellyfin solo detecta como local la red interna `172.x`, y trata a la LAN como si fuera internet. Eso bloqueaba el asistente inicial (`CustomAuthentication was forbidden`). Con la LAN y el rango de Tailscale como locales, el asistente funciona y los equipos de la tailnet se tratan como de casa.
**Costo:** el archivo vive en `data/`, que git ignora. Al reconstruir el servidor hay que crearlo a mano desde aquí.

## 16. Sin transcodificación de video, con audio y remux permitidos

**Decisión:** aceleración por hardware en "Ninguna" y, en cada usuario, "transcodificación de video" apagada, con "transcodificación de audio" y "conversión sin recodificar" (remux) encendidas. Trickplay y la extracción de imágenes de capítulos, apagados.
**Por qué:** el i3-550 no puede transcodificar video en tiempo real. Convertir solo el audio o cambiar el contenedor cuesta poco CPU. Probado con Cars (H.264 + DTS): Chrome no decodifica DTS, y funcionó al permitir convertir el audio.
**Costo:** un archivo con un códec de video que el cliente no soporte (HEVC, 10 bits, subtítulos PGS) no se reproduce: falla en vez de transcodificar. Por eso el estándar de la biblioteca es 1080p H.264 8 bits, audio AAC/AC3 y subtítulos SRT. Los usuarios nuevos traen la transcodificación de video activada por defecto y hay que apagarla en cada uno.
