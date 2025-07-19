# ⚙️ Configuración del entorno VirtualBox para Blue Team

En esta sección te explico cómo crear un laboratorio virtual desde cero con VirtualBox para practicar técnicas defensivas como análisis de tráfico, detección de escaneos, configuración de firewalls y más.

---

## 🧱 Requisitos del sistema

- 💻 Host: Kali Linux (base)
- 🧠 RAM recomendada: mínimo 8 GB (ideal 16 GB)
- ⚙️ CPU: 4–8 núcleos
- 💽 Almacenamiento libre: mínimo 30 GB
- 🧰 Software:
  - VirtualBox
  - ISOs de Ubuntu Server y/o Windows

---

## 🔄 Paso 1 – Instalar VirtualBox

```bash
sudo apt update
sudo apt install virtualbox virtualbox-dkms dkms build-essential linux-headers-$(uname -r)
```

> Si los headers no están disponibles, instala la versión más cercana disponible con:
```bash
sudo apt install linux-headers-$(uname -r | cut -d'-' -f1)-generic
```

---

## 🛠️ Paso 2 – Crear máquina virtual

1. Abre VirtualBox
2. Clic en **Nueva**
3. Nombre: `ubuntu-server`
4. Tipo: Linux
5. Versión: Ubuntu (64-bit)
6. Memoria: 1024 MB (mínimo) o más
7. Disco duro: Crear nuevo (.vdi), tamaño dinámico, 6–8 GB

---

## 🌐 Paso 3 – Configurar red interna

1. Ve a **Configuración** de la VM
2. Pestaña **Red**
3. Adaptador 1 → **Conectado a**: Red interna
4. Nombre: `LABNET`
5. Modo promiscuo: Denegar

> 🔒 Esta red estará aislada, perfecta para prácticas sin interferencias.
** Como alternativa la puedes añadir como **adaptador puente** con tu tarjeta de red o wlan y tu router le dará una IP.

---

## 📀 Paso 4 – Montar ISO de instalación

1. Pestaña **Almacenamiento**
2. Clic en el disco vacío
3. Carga la ISO de Ubuntu Server o Windows
4. Guarda y **Inicia** la VM

---

## 🧪 Paso 5 – Instalar el sistema invitado

- Sigue los pasos del instalador (usuario, clave, particiones)
- Una vez instalado, reinicia y quita la ISO

---

## 🧾 Paso 6 – Verifica la red

Dentro del sistema virtual (Ubuntu):

```bash
ip a
```

Deberías ver una IP del tipo `10.73.x.x` (variará según tu configuración) asignada automáticamente por VirtualBox.

Haz ping desde Kali:

```bash
ping 10.73.x.x
```

---

## 🧰 Utilidades recomendadas

Instala en Ubuntu VM:

```bash
sudo apt update && sudo apt install tcpdump net-tools nmap ufw -y
```

---

## ✅ Resultado esperado

Un entorno seguro y funcional para practicar técnicas Blue Team entre dos máquinas virtuales conectadas únicamente por red interna (`LABNET`) o adaptador puente.

---

> Autor: @vgomdia  
> Entorno probado en Kali Linux + VirtualBox (Julio 2025)  
