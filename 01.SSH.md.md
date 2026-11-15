# Runbook Técnico: Servicio de Administración Remota (SSH)

## 01 Arquitectura y Requisitos
* **Propósito:** Proveer un canal cifrado de administración remota desde el equipo anfitrión (Windows/MobaXterm) hacia el servidor CentOS Stream.
* **Topología de Red:** Adaptador en modo Puente (*Bridge*), permitiendo comunicación directa en la misma subred LAN.

```mermaid
graph LR
    A[Host Windows<br>Cliente MobaXterm<br>IP: 192.168.1.X] -- TCP/22 Cifrado --> B[VM CentOS Stream<br>Demonio sshd<br>IP: 192.168.1.Y]
```

* **Requisitos previos:**
  * Máquina virtual CentOS Stream con red configurada en modo Bridge.
  * Paquete `openssh-server` instalado y activo.
  * Cliente SSH MobaXterm en el equipo anfitrión.

---

## 02 Despliegue y Configuración
1. **Verificación de conectividad e interfaz de red en CentOS:**
   ```bash
   ip -c a
   ```
2. **Habilitación e inicio permanente del demonio SSH:**
   ```bash
   sudo systemctl enable --now sshd
   sudo systemctl status sshd
   ```
3. **Endurecimiento básico en `/etc/ssh/sshd_config` (opcional recomendado):**
   * Asegurar `PermitRootLogin no` y `PasswordAuthentication yes` para usuarios administrativos estándar.
   * Reiniciar el servicio tras cualquier cambio: `sudo systemctl restart sshd`.

---

## 03 Aseguramiento Seguridad SELinux/Firewall

| Servicio | Protocolo / Puerto | Regla Firewalld | Contexto / Booleano SELinux | Estado |
| :--- | :--- | :--- | :--- | :--- |
| **SSH (`sshd`)** | `TCP / 22` | `--add-service=ssh` | `ssh_port_t` (por defecto) | Activo |

**Comandos de seguridad aplicados:**
```bash
sudo firewall-cmd --add-service=ssh --permanent
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```

---

## 04 Pruebas de Aceptación y Troubleshooting

### Casos de Prueba (QA)
1. **Validación de puerto en escucha:**
   ```bash
   sudo ss -tulpn | grep :22
   ```
2. **Acceso remoto desde MobaXterm:** Conexión exitosa mediante sesión SSH usando la IP del servidor y credenciales administrativas.
   *(Insertar aquí captura de pantalla de la sesión MobaXterm conectada)*

### Plan de Contingencia (Troubleshooting)
* **Error 1: `Connection timed out` al conectar desde MobaXterm.**
  * *Causa:* La máquina virtual está en modo NAT en lugar de Bridge o el firewall bloquea el tráfico.
  * *Solución:* Cambiar el adaptador de red de VirtualBox a *Adaptador Puente* y renovar la IP (`sudo nmcli con up enp0s3`).
* **Error 2: `Connection refused` en el puerto 22.**
  * *Causa:* El servicio `sshd` está detenido.
  * *Solución:* Ejecutar `sudo systemctl start sshd`.
* **Error 3: `Permission denied` con el usuario `ftp_estudiante`.**
  * *Causa:* Comportamiento esperado por política de seguridad (`/sbin/nologin` impide consola interactiva).
  * *Solución:* Utilizar únicamente una cuenta administrativa autorizada para SSH.

