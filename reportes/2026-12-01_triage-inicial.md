# Triage inicial del VPS de laboratorio

| Campo | Valor |
|---|---|
| **Fecha** | 2026-12-01, 16:13–17:14 UTC |
| **Analista** | Charly |
| **Activo** | VPS de laboratorio: Ubuntu 24.04, ARM, nube pública |
| **Tipo** | Revisión proactiva de compromiso + endurecimiento |
| **Veredicto** | ✅ **Sin indicios de compromiso.** 10 debilidades de configuración: 9 corregidas, 1 pendiente. |

---

## 1. Resumen

Revisé accesos, persistencia y superficie expuesta del servidor. Todos los accesos SSH de los últimos 30 días usan la misma llave pública legítima y vienen de redes mías. No hay usuarios con UID 0 extra, llaves autorizadas ajenas, crons ni timers sospechosos.

Había un reinicio de `ssh.service` sin ninguna sesión activa (2026-11-26 06:44 UTC) que parecía raro. Con evidencia, lo atribuí a `unattended-upgrades` + `needrestart`, no a una persona.

Cerré servicios expuestos que no se usaban, restringí el forwarding con reglas explícitas y apliqué un kernel que llevaba dos meses instalado sin estar activo.

## 2. Alcance y método

| Fase | Qué revisé | Comandos clave |
|---|---|---|
| Accesos | Logins exitosos y fallidos, uso de sudo | `journalctl -u ssh`, `last -a`, `journalctl _COMM=sudo` |
| Persistencia | UID 0, shells, `authorized_keys`, cron, timers, servicios, cambios en `/etc` | `awk /etc/passwd`, `find authorized_keys`, `systemctl list-timers`, `find /etc -mtime -14` |
| Superficie | Puertos en escucha vs. firewall del host vs. firewall del proveedor | `ss -tulpn`, `ufw status verbose`, consola del proveedor |

## 3. Evidencia: lo que salió limpio

- **Logins:** 100 % `publickey`, siempre la misma huella, desde `<IP_CASA>` y `<IP_MOVIL>`.
- **Sesiones con origen `<IP_VPS>`:** la IP origen era la del propio servidor. Era tráfico saliendo por el NAT del túnel VPN durante pruebas mías. Sin riesgo.
- **SSH (últimos 7 días):** solo escáneres que se quedan en `[preauth]` y sondas con `banner exchange: invalid format`. Ninguno llegó a intentar autenticarse.
- **UID 0:** solo `root`.
- **`authorized_keys`:** `root` y el usuario por defecto de la imagen tienen mi llave con `command=` forzado, que es el comportamiento estándar de cloud-init.
- **Usuario por defecto de la imagen:** contraseña bloqueada (`L`), sin grupos privilegiados.
- **Cron y timers:** los estándar de Ubuntu más `netdata-updater`, cuya fecha de instalación coincide con sesiones mías.
- **Cambios recientes en `/etc`:** agente del proveedor, netdata y actualizaciones de snap.

## 4. Evento investigado: reinicio de `ssh.service` (2026-11-26 06:44 UTC)

**Hipótesis inicial:** unattended-upgrades actualizó openssh. → **Incorrecta.** En el historial no había ninguna actualización de openssh ese día.

**Evidencia:**
1. `/var/log/apt/history.log`: a las 06:44:15 se actualizaron `libgssapi-krb5-2`, `libkrb5-3` y `libkrb5support0`.
2. `ldd /usr/sbin/sshd`: sshd enlaza esas tres bibliotecas.
3. `unattended-upgrades-dpkg.log`: `needrestart` ejecutó `systemctl restart netdata.service packagekit.service rpcbind.service ssh.service`.
4. Los PIDs de sshd, rpcbind y netdata son casi consecutivos, así que se reiniciaron en bloque.

**Conclusión:** mantenimiento automático. **Cerrado.**

## 5. Hallazgos y acciones

| # | Hallazgo | Severidad | Acción | Estado |
|---|---|---|---|---|
| 1 | `nftables.service` y `ufw` habilitados a la vez. `/etc/nftables.conf` hace `flush ruleset` y el `ExecStop` también, así que un restart o stop borraría las reglas de ufw y el NAT de Podman. | Media | `systemctl disable nftables` (**sin `--now`**) + `nft delete table inet filter` | ✅ |
| 2 | `Default: allow (routed)`: cualquier forwarding estaba permitido. El servidor de Minecraft dependía de esa política, porque netavark solo acepta ESTABLISHED/RELATED hacia el contenedor. | Media | `ufw route allow in on <IFACE_PUBLICA> out on podman0 to 10.88.0.0/16 port 25565 proto tcp` + `ufw default deny routed` | ✅ |
| 3 | Regla huérfana para el puerto por defecto de WireGuard. WireGuard escucha en otro puerto y solo recibe tráfico local. | Baja | `ufw delete allow` de la regla | ✅ |
| 4 | `rpcbind` escuchando en `0.0.0.0:111` sin uso (no hay montajes NFS). | Baja | `disable --now` + `mask` de `.service` y `.socket` | ✅ |
| 5 | netdata en `0.0.0.0:19999` sin autenticación. | Baja | `[web] bind to = 127.0.0.1`, `allow connections from = localhost`; acceso por túnel SSH | ✅ |
| 6 | Un snap de una prueba anterior seguía instalado. | Baja | `snap remove` | ✅ |
| 7 | En el cliente, la llave SSH RSA-2048 estaba en la carpeta de descargas. | Baja | Movida a `~/.ssh/` con permisos 600 + alias en `~/.ssh/config` con `IdentitiesOnly yes`. A futuro, migrar a ed25519. | ✅ |
| 8 | netdata traía habilitadas por defecto la conexión a Netdata Cloud y la telemetría anónima. | Baja | `cloud.d/cloud.conf` con `enabled = no` + `.opt-out-from-anonymous-statistics` | ✅ |
| 9 | Kernel sin parchar en la práctica: había varios kernels nuevos instalados esperando reinicio y unos dos meses sin reboot. netdata lo alertaba, pero nadie consultaba el dashboard. | Media | `reboot` y verificación con `uname -r` | ✅ |
| 10 | El contenedor de Minecraft tiene `--restart=unless-stopped`, pero en Ubuntu `podman-restart.service` solo levanta contenedores con `always`, así que no vuelve tras reiniciar. Podman 4.9.3 no soporta `podman update --restart`. | Media | Apagado limpio (`podman stop -t 60`) y `podman start` manual tras el reboot | ⏳ recrear con `always` o como quadlet |

**Defensa en profundidad confirmada:** el firewall del proveedor solo permite SSH, Minecraft, el puerto de la VPN e ICMP. netdata y rpcbind ya estaban bloqueados ahí antes de corregirlos en el host.

## 6. Verificación

**Después de los cambios:**
- `iptables -S FORWARD | head -1` → `-P FORWARD DROP` ✅
- `ss -tulpn | grep :111` → vacío ✅
- `ss -tulpn | grep 19999` → solo `127.0.0.1:19999` ✅
- Minecraft desde el cliente (`/dev/tcp/<IP_VPS>/25565`) → `ABIERTO` ✅
- VPN: `curl ifconfig.me` con el túnel arriba → `<IP_VPS>` ✅
- Dashboard de netdata por túnel SSH en `localhost:19999` ✅
- `systemctl is-active nftables` → `active` (es oneshot y ya no arranca en el próximo boot) ✅

**Después del reboot (17:14 UTC):**
- Kernel nuevo activo y `systemctl --failed` → 0 unidades.
- VPN, netdata, ufw y fail2ban: `active`.
- `-P FORWARD DROP` y `nft list tables` solo con las tablas de iptables-nft (sin `inet filter`).
- rpcbind y netdata fuera de la interfaz pública.
- VPN funcionando desde el cliente.

El endurecimiento persistió.

**Superficie final expuesta:** `<PUERTO_SSH>/tcp` (SSH, solo llave), `25565/tcp` (Minecraft), `443/tcp` (VPN). Nada más.

## 7. Pendientes

- [ ] Actualizar a Ubuntu 26.04 LTS con `do-release-upgrade`, con respaldo previo.
- [ ] Recrear el contenedor de Minecraft con `--restart=always` o como quadlet. Antes, confirmar dónde vive el mundo con `podman inspect <contenedor> --format '{{json .Mounts}}'`.
- [ ] `apt autoremove --purge` para limpiar kernels viejos.
- [ ] Mandar las alertas de netdata a mi celular.
- [ ] (Opcional) Quitar la shell al usuario por defecto de la imagen: `usermod -s /usr/sbin/nologin`.
- [ ] (Futuro) Migrar de ufw a nftables puro con `policy drop`.
- [ ] Convertir los comandos de este triage en `triage.sh` (fase 1).

## 8. Lecciones

- Que no aparezca ningún "Failed" en el log no significa que no haya actividad. Con SSH solo por llave, el ruido real son las líneas `[preauth]`.
- Un reinicio de servicio "sin explicación" puede venir de una **biblioteca** y no del paquete del servicio. `ldd` y el log de `needrestart` lo explican.
- `ExecStop` importa: un `disable --now` en `nftables.service` habría ejecutado `flush ruleset` y tirado el firewall.
- Un servicio "que funciona" puede depender de una política demasiado amplia. Al cerrarla, el fallo te enseña qué faltaba hacer explícito.
- El contenedor de Podman (netavark) **no** se salta ufw: depende de la política de FORWARD.
- Una alerta que nadie lee no sirve. El kernel llevaba dos meses avisando.

## 9. Registro

Formato: `ESTADO - hora UTC - qué hice - resultado`.

```
OK    - 16:14 - journalctl -u ssh | grep Accepted; last -a          - todos los logins con llave propia
OK    - 16:15 - grep Failed|Invalid en ssh (7 días)                  - vacío; el ruido real está en [preauth]
OK    - 16:18 - revisión de persistencia (passwd, keys, cron)        - sin hallazgos
FALLA - 16:19 - ss -tulpn vs. ufw                                     - rpcbind y netdata en 0.0.0.0, regla huérfana, allow routed
OK    - 16:29 - wg show; nft list ruleset; whois                      - puerto de WG ubicado, conflicto nftables/ufw, IPs identificadas
OK    - 16:33 - apt history + ldd sshd + log de needrestart           - reinicio del 26-nov explicado
OK    - 16:35 - disable nftables, borrar regla, mask rpcbind, snap    - aplicado
FALLA - 16:39 - netdata.conf                                          - typo "localhost0", corregido con sed
FALLA - 16:44 - ufw default deny routed                               - Minecraft CERRADO desde el cliente
OK    - 16:45 - ufw default allow routed (prueba A/B)                 - Minecraft ABIERTO → causa confirmada
OK    - 16:47 - ufw route allow ... podman0 25565 + deny routed       - Minecraft ABIERTO, VPN OK
OK    - 17:00 - túnel ssh -L 19999 + cloud.conf                       - dashboard por localhost, sin Netdata Cloud
OK    - 17:05 - systemctl cat podman-restart; podman --version        - solo restart-policy=always; 4.9.3 sin update --restart
OK    - 17:06 - podman stop -t 60; reboot                             - Exited (0), apagado limpio
FALLA - 17:10 - comandos pegados durante sudo -i                      - no se ejecutaron; repetir tras ver el prompt
OK    - 17:14 - verificación post-reboot                              - kernel nuevo, 0 fallas, endurecimiento persistió
```
