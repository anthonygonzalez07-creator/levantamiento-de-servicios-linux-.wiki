# Runbook Técnico: Sincronización Horaria Corporativa (Chrony / NTP)

## 01 Arquitectura y Requisitos
* **Propósito:** Mantener la precisión temporal entre el servidor CentOS Stream y los clientes Windows de la red para garantizar la integridad de los registros de auditoría (*logs*) y certificados.

```mermaid
graph LR
    A[Servidores NTP Públicos<br>pool.ntp.org] -- UDP/123 --> B[Servidor CentOS Stream<br>Demonio chronyd<br>Stratum 10 Local]
    B -- UDP/123 Sincronización --> C[Host Windows<br>Servicio w32time]
```

* **Requisitos previos:**
  * Paquete `chrony` instalado en CentOS Stream.
  * Servicio `Windows Time (w32time)` habilitado en el anfitrión Windows.

---

## 02 Despliegue y Configuración
1. **Instalación y verificación de Chrony en CentOS:**
   ```bash
   sudo dnf install -y chrony
   sudo systemctl enable --now chronyd
   ```
2. **Configuración del archivo `/etc/chrony.conf` para atender consultas de la red local:**
   ```ini
   # Permitir clientes de la red local
   allow 0.0.0.0/0
   # Operar como reloj de referencia local si no hay salida a Internet
   local stratum 10
   ```
3. **Reinicio del servicio para aplicar cambios:**
   ```bash
   sudo systemctl restart chronyd
   ```
4. **Desconfiguración deliberada y sincronización en Windows (CMD como Administrador):**
   * Se adelantó/atrasó manualmente el reloj de Windows para simular un desfase horario.
   * Ejecución de sincronización forzada contra la IP de CentOS:
     ```cmd
     net start w32time
     w32tm /config /manualpeerlist:"192.168.1.Y" /syncfromflags:manual /reliable:YES /update
     w32tm /resync
     ```

> **Evidencia 1: Configuración de `/etc/chrony.conf` y estado del servicio `chronyd`**
<img width="838" height="568" alt="servidorchoryd1" src="https://github.com/user-attachments/assets/d00cac29-a5c5-439a-b278-780af4080069" />

<img width="718" height="273" alt="servidorchoryd2" src="https://github.com/user-attachments/assets/d685a37c-fad8-4522-b0ce-c3b7a4737bce" />
 
> *Figura 1: Directivas `allow` y `local stratum 10` configuradas en CentOS Stream y servicio activo.*

---

## 03 Aseguramiento Seguridad SELinux/Firewall

| Servicio | Protocolo / Puerto | Regla Firewalld | Contexto / Booleano SELinux | Estado |
| :--- | :--- | :--- | :--- | :--- |
| **NTP (`chronyd`)** | `UDP / 123` | `--add-service=ntp` | `ntp_port_t` (por defecto) | Activo |

**Comandos de seguridad aplicados:**
```bash
sudo firewall-cmd --add-service=ntp --permanent
sudo firewall-cmd --reload
```

> **Evidencia 2: Habilitación del servicio NTP en Firewalld y clientes conectados**

<img width="553" height="288" alt="servidorchoryd3" src="https://github.com/user-attachments/assets/763ec52c-3ea9-4a6b-acd4-dbd44dbdd128" />

<img width="642" height="66" alt="servidorchoryd4" src="https://github.com/user-attachments/assets/d0aca3ed-5c2a-489c-a412-0e3d844fbc7f" />



> *Figura 2: Regla `ntp` aplicada en Firewalld y salida de `chronyc clients` / `chronyc tracking`.*

---

## 04 Pruebas de Aceptación y Troubleshooting

### Casos de Prueba (QA)
1. **Verificación de fuentes y estado de sincronización en CentOS:**
   ```bash
   chronyc sources -v
   chronyc tracking
   chronyc clients
   ```
2. **Validación en Windows (CMD):**
   ```cmd
   w32tm /query /status
   ```

> **Evidencia 3: Sincronización exitosa del reloj en Windows**
> 
<img width="721" height="340" alt="servidorchoryd5" src="https://github.com/user-attachments/assets/b45f5849-1e7b-4ee1-b9ed-ce0c82a4d4f1" />
<img width="427" height="147" alt="servidorchoryd7" src="https://github.com/user-attachments/assets/2b03968d-9343-4110-b534-b89758e9d4e9" />

> *Figura 3: Comparativa del reloj corregido en Windows y salida de `w32tm /query /status` apuntando al servidor CentOS.*

### Plan de Contingencia (Troubleshooting)
* **Error 1: `El equipo no se sincronizó porque no había datos de hora disponibles` en Windows.**
  * *Causa:* La directiva `allow` no está configurada en `/etc/chrony.conf` o el puerto `123/udp` está cerrado en Firewalld.
  * *Solución:* Añadir `allow 0.0.0.0/0` en `/etc/chrony.conf`, abrir el servicio `ntp` en firewalld y reiniciar `chronyd`.
* **Error 2: `El servicio no se ha iniciado (0x80070426)` al ejecutar `w32tm`.**
  * *Causa:* El servicio de hora de Windows está detenido o deshabilitado por defecto.
  * *Solución:* Ejecutar `sc config w32time start= auto` y `net start w32time` en CMD como administrador.
* **Error 3: Desfase horario rompe validaciones SSL/TLS o Kerberos en producción.**
  * *Causa:* Deriva de reloj superior a 5 minutos entre servidor y cliente.
  * *Solución:* Forzar salto inmediato de reloj en Chrony con `sudo chronyc makestep`.

