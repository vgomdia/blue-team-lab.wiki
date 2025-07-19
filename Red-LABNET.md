# 🌐 Red Interna `LABNET` – Configuración en VirtualBox

La red interna `LABNET` es el núcleo de conectividad de nuestro laboratorio defensivo. Permite interconectar máquinas virtuales de forma **aislada** del host y de Internet, ideal para análisis de tráfico, pruebas de intrusión y simulación de ataques sin riesgos.

---

## 📌 ¿Qué es una red interna?

Una **red interna de VirtualBox**:
- Solo conecta máquinas virtuales asignadas a la misma red
- No permite comunicación con el host o el exterior
- Simula una pequeña LAN local segura para prácticas

---

## 🧰 Cómo crear y asignar `LABNET`

### 1. Abre VirtualBox
### 2. Selecciona cada VM (Kali y Ubuntu)
### 3. Ve a `Configuración` → `Red` → `Adaptador 1`
- Activa adaptador
- Conectado a: **Red Interna**
- Nombre: `LABNET`
- Modo promiscuo: **Denegar**
- Aceptar

🔁 Repite esto para todas las VMs del laboratorio

---

## 🧪 Verificar conectividad

Desde Kali (host):

```bash
ping 10.73.x.x (realiza desde la víctima un 'ip a' para averiguar su ip)
```

Desde Ubuntu (víctima):

```bash
ping 10.73.x.x
```

✅ Si responde, ¡la red está operativa!

---

## 💡 Consejos

- Usa direcciones IP estáticas en los sistemas invitados para facilitar los ejercicios.
- Utiliza `tcpdump` para espiar el tráfico desde cualquier VM.
- Puedes añadir más máquinas (ej. Windows, Attacker) a `LABNET` para enriquecer el laboratorio.

---

## 📁 Esquema de red

```
          +------------------+
          |   Kali (defensa) |
          | 10.73.x.x        |
          +------------------+
                   │
               [ LABNET ]
                   │
          +------------------+
          | Ubuntu (víctima) |
          | 10.73.x.x      |
          +------------------+
```

> Red privada, sin conexión a Internet.  
> Ideal para prácticas de Blue Team, análisis de tráfico y CTF local.

---

## 🛠️ Comprobación con `ip a`

Desde cada VM puedes verificar tu IP con:

```bash
ip a
```

Deberías ver una interfaz `enp0s3` o similar, con dirección `10.73.X.X`

---

> Autor: @vgomdia  
> Red probada con Kali Linux y Ubuntu Server en VirtualBox – 2025  
