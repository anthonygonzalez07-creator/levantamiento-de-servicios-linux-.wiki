# Runbook Técnico: Infraestructura Integrada (FTP/FTPS, Web HTTP y NTP)

## 01 Arquitectura y Requisitos
* **Propósito:** Proveer un entorno de servicios empresariales en CentOS Stream que integra transferencia segura de archivos mediante FTPS (`vsftpd` + SSL/TLS) con usuarios enjaulados (`chroot`) sin acceso a consola (`/sbin/nologin`), publicación de contenido web (`httpd`) y sincronización horaria centralizada (`chronyd`).

```mermaid
graph LR
    subgraph Cliente ["Estación de Administración"]
        A["Cliente MobaXterm / Navegador"]
    end

    subgraph Servidor ["Servidor CentOS Stream"]
        direction TB
        B["Demonio vsftpd<br>FTPS / Almacenamiento"]
        C["Servicio httpd<br>Servidor Web Apache"]
        D["Servicio chronyd<br>Sincronización Horaria"]
        E["/sbin/nologin<br>Usuario: ftp_estudiante"]
    end

    subgraph Externo ["Infraestructura Red"]
        F(("Servidores NTP<br>pool.ntp.org"))
    end

    A -- "TCP/21 (Control + TLS)<br>TCP/40000-40100 (Datos Pasivos)" --> B
    A -- "TCP/80 (HTTP)" --> C
    B -. "Bloqueo Shell" .-> E
    B -. "Despliegue / Archivos" .-> C
    D <-- "UDP/123 (NTP)" --> F
```


## 02 Despliegue y Configuración

### A. Sincronización Horaria (NTP - Chrony)
1. **Instalación y activación de `chrony`:**
   ```bash
   sudo dnf install -y chrony
   sudo systemctl enable --now chronyd
   sudo timedatectl set-ntp true
   ```
2. **Verificación de fuentes horarias:**
   ```bash
   chronyc sources -v
   timedatectl status
   ```

### B. Servidor Web (HTTP - Apache)
1. **Instalación y despliegue de página de prueba:**
   ```bash
   sudo dnf install -y httpd
   sudo systemctl enable --now httpd
   echo "<h1>Servidor Web CentOS Stream - Operativo</h1>" | sudo tee /var/www/html/index.html
   ```

### C. Transferencia Segura de Archivos (FTPS - vsftpd)
1. **Instalación de `vsftpd` y `openssl`:**
   ```bash
   sudo dnf install -y vsftpd openssl
   sudo systemctl enable --now vsftpd
   ```
2. **Generación de certificado autofirmado SSL/TLS:**
   ```bash
   sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
     -keyout /etc/pki/tls/private/vsftpd.key \
     -out /etc/pki/tls/certs/vsftpd.crt \
     -subj "/C=EC/ST=Azuay/L=Cuenca/O=Infraestructura/CN=centos-ftp.local"
   ```
3. **Creación de usuario restringido sin shell y registro en `/etc/shells`:**
   ```bash
   sudo useradd -s /sbin/nologin ftp_estudiante
   sudo passwd ftp_estudiante
   grep -qxF '/sbin/nologin' /etc/shells || echo '/sbin/nologin' | sudo tee -a /etc/shells
   ```
4. **Configuración de `/etc/vsftpd/vsftpd.conf` (Modo Pasivo + TLS):**
   ```ini
   anonymous_enable=NO
   local_enable=YES
   write_enable=YES
   local_umask=022
   chroot_local_user=YES
   allow_writeable_chroot=YES

   # Configuración Modo Pasivo
   pasv_enable=YES
   pasv_min_port=40000
   pasv_max_port=40100

   # Aseguramiento SSL/TLS (FTPS)
   ssl_enable=YES
   allow_anon_ssl=NO
   force_local_data_ssl=YES
   force_local_logins_ssl=YES
   ssl_tlsv1=YES
   ssl_sslv2=NO
   ssl_sslv3=NO
   require_ssl_reuse=NO
   ssl_ciphers=HIGH
   rsa_cert_file=/etc/pki/tls/certs/vsftpd.crt
   rsa_private_key_file=/etc/pki/tls/private/vsftpd.key
   ```
5. **Reinicio del servicio:**
   ```bash
   sudo systemctl restart vsftpd
   ```

> **Evidencia 1: Configuración de servicios (`vsftpd`, `httpd`, `chronyd`), certificado TLS y usuario restringido**
<img width="743" height="362" alt="verificaciondevsftp" src="https://github.com/user-attachments/assets/18c3129f-d3ab-4a01-b60d-9d92f326958c" />
<img width="605" height="116" alt="usuarioftp" src="https://github.com/user-attachments/assets/0c4d0799-1f42-47a8-a21d-c986a1e4e2ec" />
 
<img width="1258" height="373" alt="restricciondeaccesodeusuarioftp" src="https://github.com/user-attachments/assets/9e6ee071-788e-4744-a0e9-c2d01a748d81" />



> *Figura 1: Creación de certificado SSL, usuario `ftp_estudiante` con `/sbin/nologin` y estado activo (`active`) de `vsftpd`, `httpd` y `chronyd`.*

---

## 03 Aseguramiento Seguridad SELinux/Firewall

| Servicio | Protocolo / Puerto | Regla Firewalld | Contexto / Booleano SELinux | Estado |
| :--- | :--- | :--- | :--- | :--- |
| **FTP Control (FTPS)** | `TCP / 20, 21` | `--add-service=ftp` | `ftp_port_t` | Activo |
| **FTP Pasivo** | `TCP / 40000-40100` | `--add-port=40000-40100/tcp` | `ftpd_full_access=on` | Activo |
| **Servidor Web (HTTP)** | `TCP / 80` | `--add-service=http` | `httpd_sys_content_t` | Activo |
| **Sincronización NTP** | `UDP / 123` | `--add-service=ntp` | `ntp_port_t` | Activo |

**Comandos de seguridad aplicados:**
```bash
sudo firewall-cmd --add-service=ftp --permanent
sudo firewall-cmd --add-port=40000-40100/tcp --permanent
sudo firewall-cmd --add-service=http --permanent
sudo firewall-cmd --add-service=ntp --permanent
sudo firewall-cmd --reload
sudo setsebool -P ftpd_full_access on
```

> **Evidencia 2: Reglas de puertos/servicios en Firewalld y booleano SELinux**


<img width="743" height="362" alt="verificaciondevsftp" src="https://github.com/user-attachments/assets/788061a9-ff3b-4e6d-9899-921dc6a47525" />

<img width="825" height="377" alt="conecionexitosadeftp" src="https://github.com/user-attachments/assets/5f2b0ff2-08e2-4690-ba1b-807c8ea72ac0" />

> *Figura 2: Salida de `firewall-cmd --list-all` mostrando servicios `ftp`, `http`, `ntp`, puertos pasivos `40000-40100/tcp` y booleano `ftpd_full_access` activo.*

---

## 04 Pruebas de Aceptación y Troubleshooting

### Casos de Prueba (QA)
1. **Prueba de transferencia cifrada FTPS en modo pasivo desde MobaXterm:** Conexión explícita sobre TLS (`FTPS`), aceptación del certificado autofirmado, subida y descarga de un archivo en `/home/ftp_estudiante`.
2. **Prueba negativa de acceso a consola (SSH):** Intentar iniciar sesión SSH con `ftp_estudiante` (`ssh ftp_estudiante@IP_SERVIDOR`) y verificar el rechazo inmediato (`This account is currently not available`).
3. **Prueba de disponibilidad Web y Sincronización NTP:** Acceder desde el navegador cliente a `http://IP_SERVIDOR` verificando la carga del sitio y ejecutar `chronyc tracking` en el servidor para confirmar el sincronismo horario (`Leap status: Normal`).

> **Evidencia 3: Transferencia FTPS en MobaXterm, bloqueo de SSH**
<img width="867" height="292" alt="transferenciadearchivoftp" src="https://github.com/user-attachments/assets/2aff81d4-be30-4ca8-aeee-17bb83ac658f" />
<img width="886" height="603" alt="contenidocompartidoftp" src="https://github.com/user-attachments/assets/340077d2-b0e5-481f-9246-dfe203482736" />



> *Figura 3: Sesión FTPS cifrada exitosa, rechazo de acceso SSH, visualización de página HTTP y sincronización NTP verificada.*

### Plan de Contingencia (Troubleshooting)
* **Error 1: `530 Login incorrect` a pesar de ingresar la contraseña correcta.**
  * *Causa:* El módulo PAM (`pam_shells.so`) rechaza usuarios cuyo shell (`/sbin/nologin`) no figura en `/etc/shells`.
  * *Solución:* Agregar `/sbin/nologin` al final de `/etc/shells`.
* **Error 2: `500 OOPS: vsftpd: refusing to run with writable root inside chroot()`.**
  * *Causa:* El directorio `/home/ftp_estudiante` tiene permisos de escritura estando enjaulado.
  * *Solución:* Incorporar `allow_writeable_chroot=YES` en `/etc/vsftpd/vsftpd.conf` y reiniciar `vsftpd`.
* **Error 3: Desconexión o fallo al listar directorios tras negociar TLS (`425 Security: Bad IP connecting` o timeout).**
  * *Causa:* El cliente FTP no reutiliza la sesión SSL en el canal de datos o el rango pasivo `40000-40100` está bloqueado.
  * *Solución:* Verificar `require_ssl_reuse=NO` en `vsftpd.conf`, confirmar `ftpd_full_access=on` en SELinux y validar los puertos en `firewalld`.
* **Error 4: El servicio HTTP carga con error `403 Forbidden` tras subir archivos por FTP.**
  * *Causa:* Los archivos movidos desde `/home` conservan el contexto SELinux `user_home_t` en lugar de `httpd_sys_content_t`.
  * *Solución:* Ejecutar `sudo restorecon -Rv /var/www/html/` para restablecer los contextos web correctos.

