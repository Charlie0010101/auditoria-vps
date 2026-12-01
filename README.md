<div align="center">

# 🛡️ auditoria-vps

**Reviso mis propios servidores como lo haría un analista de SOC, documento lo que encuentro y poco a poco lo automatizo.**

![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![Estado](https://img.shields.io/badge/Fase_0-triage_manual-blue?style=for-the-badge)

</div>

---

## 🎯 ¿De qué va esto?

Tengo un VPS expuesto a internet que uso para mis laboratorios: una VPN propia, un servidor de juego y monitoreo. Cualquier máquina pública recibe escaneos todo el día, así que la pregunta de fondo es simple:

> **¿Alguien que no soy yo ha tocado este servidor? Y si no, ¿qué tan fácil se lo estoy poniendo?**

Aquí respondo esa pregunta con evidencia, no con suposiciones. Cada revisión termina en un reporte con lo que encontré, lo que corregí y lo que aprendí. Si me equivoco en una hipótesis, también queda escrito, porque corregirla es parte del trabajo.

Es la continuación de mi [Arch Linux Lab](https://github.com/Charlie0010101/arch-lab): allá construí la base, aquí la opero y la defiendo.

## 🗺️ Roadmap

- [x] **Fase 0 — Triage manual.** Revisar accesos, persistencia y superficie expuesta a mano, entender cada comando y escribir el primer reporte.
- [ ] **Fase 1 — Script de triage.** Convertir la revisión manual en `triage.sh`, que guarde la evidencia por fecha.
- [ ] **Fase 2 — Alertas.** Mandar las alertas de monitoreo a mi celular, porque una alerta que nadie lee no sirve.
- [ ] **Fase 3 — Reporte semanal.** Generar un resumen automático con cambios, hallazgos y novedades de seguridad relevantes.
- [ ] **Fase 4 — Varios servidores.** Que todo lo anterior funcione igual en cualquier VPS que tenga.

## 📑 Reportes

| Fecha | Reporte | Veredicto |
|---|---|---|
| 2026-12-01 | [Triage inicial del VPS](reportes/2026-12-01_triage-inicial.md) | Sin indicios de compromiso · 10 hallazgos de configuración, 9 corregidos |

## 🔍 Cómo hago un triage

Tres preguntas, siempre en este orden:

**1. Accesos: ¿quién entró?**
```bash
journalctl -u ssh --since "30 days ago" | grep Accepted   # cada línea debe ser mía
last -a | head -30
journalctl -u ssh --since "7 days ago" | grep -vE "Accepted|session (opened|closed)" | tail -30
journalctl _COMM=sudo --since "7 days ago" | grep COMMAND
```

**2. Persistencia: ¿dejó algo para volver?**
```bash
awk -F: '$3==0' /etc/passwd                     # solo debe salir root
find / -name authorized_keys 2>/dev/null -exec sh -c 'echo "== $1"; cat "$1"' _ {} \;
ls -la /etc/cron.* /var/spool/cron/crontabs/
systemctl list-timers --all
systemctl list-unit-files --state=enabled
find /etc -type f -mtime -14                    # qué cambió en /etc
```

**3. Superficie: ¿qué está expuesto y por qué?**
```bash
ss -tulpn                                       # cada puerto tiene que tener una razón
ufw status verbose
iptables -S FORWARD
nft list tables
```

Cada puerto en escucha se compara contra tres capas: lo que escucha el sistema, lo que permite el firewall del host y lo que permite el firewall del proveedor.

## 🧠 Reglas que sigo

- **Contrastar antes de conjeturar.** `systemctl status` puede mentir; `ss`, `ls` y los logs mandan.
- **Leer la unidad antes de tocarla.** Un `disable --now` ejecuta el `ExecStop` del servicio, y eso puede tener efectos que no esperas.
- **Cada cambio con su vuelta atrás.** Antes de endurecer algo, tengo listo el comando para revertirlo y una prueba para saber si rompí algo.
- **Lo que funciona por un permiso demasiado amplio no está bien configurado.** Si al cerrar el permiso algo se rompe, faltaba una regla explícita.
- **Parche instalado ≠ parche activo.** Un kernel nuevo no sirve hasta reiniciar.

## ⚖️ Alcance

Solo reviso infraestructura que es mía. Los valores como `<IP_VPS>` o `<PUERTO_SSH>` son genéricos.

## 🛠️ Herramientas

`Ubuntu Server` · `OpenSSH` · `ufw` · `nftables` · `iptables-nft` · `fail2ban` · `Podman` · `WireGuard` · `Xray` · `netdata` · `journalctl` · `ss` · `systemd`

---

<div align="center">

*Primero entender, luego automatizar.*

</div>
