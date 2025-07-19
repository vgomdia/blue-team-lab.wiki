# 🛡️ Blue Team – Detección de escaneo Nmap (Laboratorio VirtualBox)

## 🔧 Escenario
- 🖥️ **Host base**: Kali Linux (VirtualBox)
- 🧪 **VM víctima**: Ubuntu Server
- 🌐 **Red**: Interna (VirtualBox) – `LABNET`
- 📦 **Modo de red**: Promiscuo desactivado

## 🎯 Objetivo
Detectar y analizar un escaneo Nmap SYN (`-sS -A -T4 -Pn`) desde la perspectiva del **equipo defensor (Blue Team)**.

---

## 🧱 Infraestructura

| Rol         | SO             | IP             | Interfaz  |
|-------------|----------------|----------------|-----------|
| Kali Linux  | Kali Rolling   | 10.73.2.X      | `enp0s3`  |
| Ubuntu VM   | Ubuntu Server  | 10.73.2.141    | `enp0s3`  |

---

## 🔍 Escaneo ofensivo (Kali – Red Team)

```bash
sudo nmap -sS -T4 -A -Pn 10.73.2.141

<img width="793" height="442" alt="image" src="https://github.com/user-attachments/assets/fc15b8b0-dc62-4b92-be0d-ca040f9bd574" />

Resultado:

    Puerto SSH (22/tcp) abierto

    Detección de versión: OpenSSH 8.2p1 Ubuntu

    Sistema operativo estimado: Linux 4.X/5.X

    MAC address visible (VirtualBox NIC)

    Saltos: 1 (host directo)

🛡️ Detección defensiva (Ubuntu – Blue Team)

1. Instalar tcpdump:

sudo apt update && sudo apt install tcpdump -y

2. Capturar tráfico:

sudo tcpdump -i enp0s3

3. Opcional – Solo SYN:

sudo tcpdump -i enp0s3 'tcp[tcpflags] & tcp-syn != 0'

4. Resultado esperado:

IP 10.73.2.X.#### > 10.73.2.141.22: Flags [S], ...
IP 10.73.2.X.#### > 10.73.2.141.443: Flags [S], ...
...

Cada línea representa un intento de conexión TCP (SYN) a distintos puertos → actividad típica de escaneo.

🔐 Conclusión

Este ejercicio muestra cómo un escaneo activo con Nmap deja rastros claros en el sistema objetivo. 

Como defensor puedes:

    Identificar patrones de escaneo

    Registrar IPs atacantes

    Activar medidas como:

        Reglas iptables/ufw

        Bloqueo dinámico con fail2ban

        IDS como Suricata o Snort