# Despliegue en GCP

Procedimiento completo para publicar KeyRing en la cuenta de Google Cloud del curso, desde una cuenta sin nada creado hasta la aplicación respondiendo en una IP pública.

El esquema es el del tutorial del curso: una máquina virtual de Compute Engine con Docker, sirviendo el build estático con nginx. No se usa Cloud Run ni App Engine.

---

## Antes de empezar

El repositorio ya trae todo lo necesario. **No hay que compilar nada dentro de la máquina virtual**: la imagen se construye a partir de `frontend/dist/`, que se versiona a propósito para no tener que instalar Node en la instancia.

| Archivo | Para qué |
|---|---|
| `frontend/dist/` | El build ya compilado. Se versiona. |
| `frontend/Dockerfile` | Imagen `nginx:alpine` que copia `dist/` |
| `frontend/nginx.conf` | Devuelve `index.html` para cualquier ruta del router |

Si se cambió el código desde el último build, hay que reconstruir **antes** de desplegar:

```bash
cd frontend
npm run build
git add dist && git commit -m "chore: build para el despliegue" && git push
```

---

## 1. Crear la máquina virtual

En la [consola de GCP](https://console.cloud.google.com), con el proyecto del curso seleccionado:

1. **Compute Engine → Instancias de VM → Crear instancia**
2. Nombre: `keyring-vm`
3. Región: `us-central1` (cualquiera sirve; las de EE. UU. suelen entrar en el nivel gratuito)
4. Tipo de máquina: **`e2-micro`**
5. Disco de arranque: **Debian 12** o **Debian 13**
6. En **Firewall**, marcar las dos casillas:
   - ☑ Permitir tráfico HTTP
   - ☑ Permitir tráfico HTTPS
7. **Crear**

> Las dos casillas de firewall son el paso que más se olvida. Sin la de HTTP, la instancia arranca y el contenedor corre, pero la IP no responde desde fuera y parece que el despliegue falló.

Cuando la instancia aparezca en la lista, anotar su **IP externa**.

## 2. Entrar por SSH

En la fila de la instancia, botón **SSH**. Se abre una terminal en el navegador. No hace falta llave ni cliente SSH local.

## 3. Instalar Docker

```bash
sudo apt update
sudo apt install -y docker.io git
sudo systemctl enable --now docker
```

Comprobar que quedó bien:

```bash
sudo docker --version
```

## 4. Clonar y levantar la aplicación

```bash
git clone https://github.com/Pacha-e/KeyRing.git
cd KeyRing/frontend
sudo docker image build -t vue-image .
sudo docker container run -d --name vue-container -p 80:80 vue-image
```

Verificar desde la propia máquina antes de salir:

```bash
curl -I http://localhost
```

Debe responder `HTTP/1.1 200 OK`. Si responde, el contenedor está bien y cualquier problema restante es de firewall.

## 5. Comprobar desde fuera

Abrir en el navegador `http://IP_EXTERNA` (con **http://**, no https). Debe cargar la portada de KeyRing.

Comprobaciones que hay que hacer sí o sí:

| Qué probar | Por qué |
|---|---|
| Entrar con `admin@keyring.co / admin123` | Que la siembra de datos corre en el navegador del visitante |
| Ir a `/dashboard` y **recargar con F5** | Que el fallback de nginx funciona; sin él daría 404 |
| Escribir `http://IP/reports` sin sesión | Que el guard redirige al login |

> El navegador puede intentar forzar `https://` y mostrar un error de certificado. Es esperado: la instancia no tiene certificado. Hay que escribir `http://` explícitamente.

---

## Publicar cambios más adelante

```bash
cd ~/KeyRing
git pull
cd frontend
sudo docker container stop vue-container
sudo docker container rm vue-container
sudo docker image build -t vue-image .
sudo docker container run -d --name vue-container -p 80:80 vue-image
```

Recordar que `git pull` solo trae el `dist/` que se haya commiteado: si se cambió el código y no se reconstruyó, la máquina sigue sirviendo la versión anterior.

---

## Si algo falla

| Síntoma | Causa más probable | Qué hacer |
|---|---|---|
| La IP no responde | Falta la regla de firewall HTTP | Editar la instancia y marcar «Permitir tráfico HTTP» |
| El navegador fuerza HTTPS y da error de certificado | No hay certificado, es lo esperado | Escribir `http://` explícitamente |
| `curl -I http://localhost` falla dentro de la VM | El contenedor no está corriendo | `sudo docker container ls -a` y mirar el estado; `sudo docker logs vue-container` |
| Carga la portada pero `/dashboard` da 404 al recargar | No se copió `nginx.conf` | Reconstruir la imagen; el `COPY nginx.conf` está en el Dockerfile |
| La aplicación se ve, pero con la versión vieja | `dist/` no se reconstruyó antes del commit | `npm run build`, commit, `git pull` en la VM y reconstruir |
| `docker: permission denied` | Falta `sudo` | Todos los comandos de docker van con `sudo` |

---

## Por qué así y no de otra forma

**Por qué se versiona `dist/`.** Lo habitual es no versionar artefactos de build. Aquí se hace a propósito: la `e2-micro` tiene 1 GB de RAM y compilar con Vite dentro de ella es lento y puede quedarse sin memoria. Al llevar el build ya hecho, la máquina solo necesita Docker y el despliegue baja a un par de minutos.

**Por qué nginx y no `vite preview`.** `vite preview` es un servidor de desarrollo: no está pensado para exponerse a internet. nginx sirve archivos estáticos, que es exactamente lo que una SPA compilada necesita.

**Por qué el `try_files`.** En una SPA el enrutado ocurre en el cliente. Si alguien entra directo a `http://IP/reports`, nginx busca un archivo llamado `reports`, no lo encuentra y devolvería 404. La regla `try_files $uri $uri/ /index.html` hace que entregue siempre `index.html`, y entonces el router de Vue resuelve la ruta.
