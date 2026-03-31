# Infrastructure Gateway (Caddy)

Este proyecto gestiona el punto de entrada único (Reverse Proxy) para todos los servicios web alojados en este servidor. Utiliza **Caddy** para el enrutado de dominios y la gestión automática de certificados SSL (HTTPS).

## 🌍 Arquitectura
Este Gateway actúa como una "recepción" que escucha en los puertos 80 (HTTP) y 443 (HTTPS) y redirige el tráfico a diferentes contenedores Docker basándose en el nombre de dominio solicitado.

## 🔗 Red Compartida (CRÍTICO)
Para que este Gateway pueda comunicarse con otros proyectos (como LSV o la Pruebas de Concepto), utiliza una red de Docker compartida llamada:

**`web-proxy`**

### ¿Cómo funciona?
1. Este Gateway **declara** y crea la red `web-proxy`.
2. Los otros proyectos se conectan a ella marcándola como `external: true` en sus archivos `docker-compose.yml`.

### Si la red no existe:
Si por alguna razón borras este contenedor y la red desaparece, tus otros proyectos **no podrán arrancar**. Si necesitas crearla manualmente por fuera de este Compose, puedes usar:
```bash
docker network create web-proxy
```

## 🛠️ Cómo añadir un nuevo sitio
1. Asegúrate de que tu nuevo proyecto esté conectado a la red `web-proxy`.
2. Añade un nuevo bloque al archivo `Caddyfile` de esta carpeta:
   ```caddy
   nuevo-sitio.duckdns.org {
       reverse_proxy nombre-del-servicio:puerto
   }
   ```
3. Reinicia el Gateway: `docker-compose up -d`.

