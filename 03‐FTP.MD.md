# Runbook Técnico: Servidor de Transferencia de Archivos (FTP - vsftpd)

## 01 Arquitectura y Requisitos
* **Propósito:** Proveer almacenamiento y transferencia segura de archivos mediante un usuario dedicado sin acceso a shell interactivo (`/sbin/nologin`) y enjaulado en su directorio personal (*chroot*).

```mermaid
graph LR
    A[Cliente MobaXterm<br>Sesión FTP Pasivo] -- TCP/21 Control --> B[Servidor CentOS Stream<br>Demonio vsftpd]
    A -- TCP/40000-40100 Datos --> B
    B -. Bloqueo Shell .-> C[/sbin/nologin<br>Usuario: ftp_estudiante]
```

* **Requisitos previos:**
  * Paquete `vsftpd` instalado en CentOS Stream.
  * Usuario local `ftp_estudiante` sin intérprete de comandos.

---

## 02 Despliegue y Configuración
1. **Instalación de `vsftpd`:**
   ```bash
   sudo dnf install -y vsftpd
   sudo systemctl enable --now vsftpd
   ```
2. **Creación de usuario restringido sin shell y registro en `/etc/shells`:**
   ```bash
   sudo useradd -s /sbin/nologin ftp_estudiante
   sudo passwd ftp_estudiante
   grep -qxF '/sbin/nologin' /etc/shells || echo '/sbin/nologin' | sudo tee -a /etc/shells
   ```
3. **Configuración de `/etc/vsftpd/vsftpd.conf`:**
   ```ini
   anonymous_enable=NO
   local_enable=YES
   write_enable=YES
   local_umask=022
   chroot_local_user=YES
   allow_writeable_chroot=YES
   pasv_enable=YES
   pasv_min_port=40000
   pasv_max_port=40100
   ```
4. **Reinicio del servicio:**
   ```bash
   sudo systemctl restart vsftpd
   ```

> **Evidencia 1: Configuración de `vsftpd.conf`, usuario restringido y estado del servicio**
> ![Evidencia 1 - Configuración vsftpd](ruta-o-nombre-de-tu-imagen-1.png)
> *Figura 1: Creación del usuario `ftp_estudiante` con `/sbin/nologin` y servicio `vsftpd` activo.*

---

## 03 Aseguramiento Seguridad SELinux/Firewall

| Servicio | Protocolo / Puerto | Regla Firewalld | Contexto / Booleano SELinux | Estado |
| :--- | :--- | :--- | :--- | :--- |
| **FTP Control** | `TCP / 20, 21` | `--add-service=ftp` | `ftp_port_t` | Activo |
| **FTP Pasivo** | `TCP / 40000-40100` | `--add-port=40000-40100/tcp` | `ftpd_full_access=on` | Activo |

**Comandos de seguridad aplicados:**
```bash
sudo firewall-cmd --add-service=ftp --permanent
sudo firewall-cmd --add-port=40000-40100/tcp --permanent
sudo firewall-cmd --reload
sudo setsebool -P ftpd_full_access on
```

> **Evidencia 2: Reglas de puertos pasivos en Firewalld y booleano SELinux**
> ![Evidencia 2 - Firewall y SELinux FTP](ruta-o-nombre-de-tu-imagen-2.png)
> *Figura 2: Puertos `40000-40100/tcp` habilitados en Firewalld y booleano `ftpd_full_access` activo.*

---

## 04 Pruebas de Aceptación y Troubleshooting

### Casos de Prueba (QA)
1. **Prueba de transferencia en modo pasivo desde MobaXterm (FTP):** Subida y descarga de un archivo de prueba en `/home/ftp_estudiante`.
2. **Prueba negativa de acceso a consola (SSH):** Intentar iniciar sesión SSH con `ftp_estudiante` y verificar el rechazo inmediato del sistema.

> **Evidencia 3: Transferencia de archivos en MobaXterm y bloqueo de acceso SSH**
> ![Evidencia 3 - Pruebas FTP y SSH](ruta-o-nombre-de-tu-imagen-3.png)
> *Figura 3: Transferencia exitosa mediante sesión FTP pasiva y rechazo de inicio de sesión interactiva por SSH.*

### Plan de Contingencia (Troubleshooting)
* **Error 1: `530 Login incorrect` a pesar de ingresar la contraseña correcta.**
  * *Causa:* El módulo PAM (`pam_shells.so`) rechaza usuarios cuyo shell (`/sbin/nologin`) no figura en `/etc/shells`.
  * *Solución:* Agregar `/sbin/nologin` al final de `/etc/shells`.
* **Error 2: `500 OOPS: vsftpd: refusing to run with writable root inside chroot()`.**
  * *Causa:* El directorio `/home/ftp_estudiante` tiene permisos de escritura estando enjaulado.
  * *Solución:* Incorporar `allow_writeable_chroot=YES` en `/etc/vsftpd/vsftpd.conf` y reiniciar `vsftpd`.
* **Error 3: Fallo al listar directorios después de autenticar en modo pasivo.**
  * *Causa:* SELinux bloquea la escritura/lectura en directorios home o el rango pasivo `40000-40100` está cerrado en el cortafuegos.
  * *Solución:* Activar `sudo setsebool -P ftpd_full_access on` y abrir el rango de puertos TCP en `firewalld`.

