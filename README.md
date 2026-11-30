# Trabajo Final · Corte 3 - Sistemas Operativos

**Universidad Autónoma de Manizales**  
**Docente:** Cristian David Gutiérrez Bedoya  
**Integrantes:** Felipe Tarapues

---

## 🌐 URLs del Proyecto
* **Frontend (AWS EC2):** [https://tarapues.scaleautomatization.tech](https://tarapues.scaleautomatization.tech)
* **Backend (Azure VM):** [https://api-tarapues.scaleautomatization.tech](https://api-tarapues.scaleautomatization.tech)
* **Imagen Docker Hub:** [https://hub.docker.com/r/chinozz/so-backend](https://hub.docker.com/r/chinozz/so-backend) (`chinozz/so-backend:1.0`)

---

## 🛠️ Arquitectura y Despliegue

### 1. Frontend en AWS EC2 (Sin Docker)
* **SO:** Ubuntu Server 24.04 LTS (t3.micro).
* **Servidor Web:** Nginx instalado de forma nativa.
* **Archivos servidos:** `frontend/index.html` y `frontend/config.js` desplegados en `/var/www/tarapues`.
* **Certificado SSL:** HTTPS gestionado mediante Certbot Let's Encrypt para `tarapues.scaleautomatization.tech`.

### 2. Backend + Base de Datos en Azure (Con Docker y Compose)
* **SO:** Ubuntu Server 24.04 LTS.
* **Base de Datos:** Contenedor `db` con PostgreSQL 16 Alpine, volumen persistente `pgdata` e inicialización automática de esquema y datos mediante `db/init.sql`. Puerto de PostgreSQL no expuesto públicamente a internet por seguridad.
* **API Backend:** Contenedor `backend` basado en Python 3.12 y Gunicorn en el puerto 8000, consumiendo la imagen `chinozz/so-backend:1.0`. Conectado a la base de datos a través de la red interna de Docker (`db:5432`).
* **Reverse Proxy:** Nginx instalado en la VM redirigiendo tráfico seguro HTTPS (Certbot) desde `api-tarapues.scaleautomatization.tech` hacia el puerto local `127.0.0.1:8000`.

### 3. Integración
* Se configuró `ORIGEN_PERMITIDO=https://tarapues.scaleautomatization.tech` en el backend para habilitar CORS.
* El frontend realiza solicitudes HTTP asíncronas desde el navegador del usuario hacia el backend sin errores de contenido mixto ni restricciones de origen cruzado.
