# Runbook Técnico: Servidor Web Corporativo (Apache HTTP)

## 01 Arquitectura y Requisitos
* **Propósito:** Desplegar un servidor web Apache (`httpd`) en CentOS Stream publicando un sitio personalizado con identificación del estudiante y contenido multimedia, bajo políticas estrictas de SELinux y Firewalld.

```mermaid
graph LR
    A[Navegador Web Windows<br>http://192.168.1.Y] -- TCP/80 HTTP --> B[Servidor CentOS Stream<br>Demonio httpd]
    B --> C[/var/www/html/<br>index.html + imagen]
```

* **Requisitos previos:**
  * Paquete `httpd` instalado y en ejecución.
  * Archivo `index.html` e imagen de evidencia alojados en `/var/www/html/`.

---

## 02 Despliegue y Configuración
1. **Instalación e inicio automático de Apache:**
   ```bash
   sudo dnf install -y httpd
   sudo systemctl enable --now httpd
   ```
2. **Creación de la página personalizada `/var/www/html/index.html`:**
   ```html
   <!DOCTYPE html>
   <html lang="es">
   <head>
       <meta charset="UTF-8">
       <title>Práctica 3 - Sistemas Operativos I</title>
   </head>
   <body>
       <h1>Servidor Web Corporativo - CentOS Stream</h1>
       <p><strong>Estudiante:</strong> Nombres y Apellidos Completos</p>
       <p><strong>Asignatura:</strong> Sistemas Operativos I - UCUENCA TEC</p>
       <img src="evidencia.jpg" alt="Evidencia de laboratorio" width="450">
   </body>
   </html>
   ```
3. **Asignación de permisos estándar:**
   ```bash
   sudo chmod 644 /var/www/html/index.html /var/www/html/evidencia.jpg
   ```

---

## 03 Aseguramiento Seguridad SELinux/Firewall

| Servicio | Protocolo / Puerto | Regla Firewalld | Contexto / Booleano SELinux | Estado |
| :--- | :--- | :--- | :--- | :--- |
| **HTTP (`httpd`)** | `TCP / 80` | `--add-service=http` | `httpd_sys_content_t` | Activo |

**Comandos de seguridad aplicados:**
```bash
sudo restorecon -Rv /var/www/html/
ls -Z /var/www/html/
sudo firewall-cmd --add-service=http --permanent
sudo firewall-cmd --reload
```

---

## 04 Pruebas de Aceptación y Troubleshooting

### Casos de Prueba (QA)
1. **Validación de cabeceras HTTP mediante `curl`:**
   ```bash
   curl -I http://localhost
   ```
   *(Respuesta esperada: `HTTP/1.1 200 OK`)*
2. **Visualización desde el navegador del equipo anfitrión:** Acceso a `http://192.168.1.Y` mostrando el nombre del estudiante y la imagen cargada correctamente.
   *(Insertar aquí captura del navegador web y de la salida de `curl -I`)*

### Plan de Contingencia (Troubleshooting)
* **Error 1: `403 Forbidden` al intentar cargar `index.html` o la imagen.**
  * *Causa:* El archivo fue movido (no copiado) desde `/home` conservando el contexto SELinux `user_home_t`, o carece de permisos de lectura para otros (`644`).
  * *Solución:* Restaurar el contexto correcto con `sudo restorecon -Rv /var/www/html/` y aplicar `sudo chmod 644` a los archivos web.
* **Error 2: El sitio carga en `localhost` dentro de CentOS, pero no desde Windows.**
  * *Causa:* El servicio `http` (puerto `80/tcp`) no está habilitado en la zona activa de `firewalld`.
  * *Solución:* Ejecutar `sudo firewall-cmd --add-service=http --permanent && sudo firewall-cmd --reload`.
* **Error 3: Error de sintaxis impide iniciar `httpd`.**
  * *Causa:* Modificación incorrecta en `/etc/httpd/conf/httpd.conf`.
  * *Solución:* Auditar la configuración antes de reiniciar con `sudo apachectl configtest`.
