*This project has been created as part of the 42 curriculum by <guigonza>.*

# Born2beRoot

## Descripción

**Born2beRoot** es un proyecto de administración de sistemas cuyo objetivo es desplegar y asegurar un pequeño servidor GNU/Linux en una máquina virtual.  
El proyecto introduce conceptos clave como:

- Virtualización (VirtualBox o UTM).
- Instalación mínima de un sistema operativo (Debian o Rocky Linux).
- Cifrado de disco y LVM.
- Gestión de usuarios, grupos y políticas de contraseñas.
- Configuración de `sudo`, `SSH`, firewall (`ufw` o `firewalld`).
- Automatización con scripts y `cron`.

Este repositorio contiene únicamente el archivo `signature.txt` exigido por el subject y este `README.md` explicativo. No incluye la máquina virtual.  
En mi caso, **toda la configuración se realizó en Debian estable**.

---

## Project description

### Elección del sistema operativo

Para este proyecto **se realizó toda la configuración en Debian (versión estable)**, ejecutado en una máquina virtual de **VirtualBox**.

**Por qué Debian (y no Rocky Linux) en este proyecto:**

- **Ventajas de Debian:**
  - Muy estable y ampliamente documentado.
  - Gran comunidad y abundante documentación.
  - Instalador sencillo, adecuado para iniciarse en administración de sistemas.
  - AppArmor viene integrado por defecto.

- **Inconvenientes de Debian:**
  - Algunas versiones de paquetes pueden ser menos recientes que en otras distribuciones.
  - Menos alineado con el ecosistema Red Hat (si ese es tu objetivo profesional).

**Rocky Linux (comparativa teórica para el subject):**

- Más orientado a clonar el entorno Red Hat / CentOS.
- Instalación y configuración inicial algo más complejas para principiantes (SELinux, `firewalld`, etc.).
- Ideal si buscas experiencia específica en entornos tipo RHEL; no es estrictamente necesario para los objetivos introductorios del proyecto.

### Decisiones de diseño principales

- **Virtualización:**  
  - Hipervisor: **VirtualBox** (host macOS).
  - Máquina virtual con disco dinámico (tamaño recomendado: 20–30 GB).

- **Particionado, cifrado y LVM (hecho en Debian):**
  - Uso de **LVM sobre partición cifrada** (LUKS).
  - Al menos **2 volúmenes lógicos cifrados**:
    - `LV_root` para `/` (sistema).
    - `LV_home` (u otra partición como `/var`) para datos.
  - Swap como volumen lógico independiente si es necesario.

- **Seguridad básica:**
  - Sin entorno gráfico (instalación **server / minimal**).
  - **Hostname**: `<login>42`.
  - Un usuario no-root con nombre `<login>`:
    - Pertenece a los grupos `user42` y `sudo`.
  - Política de contraseñas estricta mediante PAM (`pam_pwquality`) y `chage`.
  - Configuración reforzada de `sudo` (reintentos, logs, TTY, `secure_path`).

- **Servicios (todos configurados en Debian):**
  - **SSH** activo en el **puerto 4242**.
  - Acceso por SSH como `root` deshabilitado.
  - Firewall:
    - **UFW** en Debian, solo permite el puerto `4242/tcp`.
  - Script de monitorización `monitoring.sh` ejecutado periódicamente con `cron`, que envía información del sistema a todos los TTY usando `wall`.

### Comparativas

#### Debian vs Rocky Linux

- **Debian (el que he utilizado):**
  - Pros: Estabilidad, gran comunidad, mucha documentación, ideal para aprender.
  - Contras: Paquetes a veces menos actualizados, entorno más “generalista”.

- **Rocky Linux (solo a modo comparativo):**
  - Pros: Clon binario de RHEL, útil si quieres experiencia en ecosistemas Red Hat.
  - Contras: Curva de aprendizaje algo mayor, especialmente con SELinux y `firewalld`.

#### AppArmor vs SELinux

- **AppArmor (el sistema usado en Debian):**
  - Modelo de control de acceso obligatorio (MAC) basado en **perfiles por ruta**.
  - Configuración y depuración en general más sencilla.
  - Menos granular que SELinux en algunos escenarios avanzados.

- **SELinux (típico de Rocky / RHEL):**
  - MAC basado en **contextos y etiquetas**.
  - Muy potente y granular, ampliamente usado en entornos empresariales.
  - Configuración más compleja; requiere entender bien sus modos (enforcing, permissive, disabled).

#### UFW vs firewalld

- **UFW (el que he utilizado en Debian):**
  - Capa sencilla sobre `iptables`/`nftables`.
  - Sintaxis muy simple (`ufw allow 4242/tcp`).
  - Ideal para servidores pequeños y para aprender.

- **firewalld (usado típicamente en Rocky/RHEL):**
  - Gestión dinámica de firewall con zonas y servicios.
  - Integración fuerte en el ecosistema RHEL.
  - Más flexible, pero algo más complejo para principiantes.

#### VirtualBox vs UTM

- **VirtualBox (el que he usado):**
  - Multiplataforma, interfaz gráfica amigable.
  - Fácil de configurar redes NAT/bridged.
  - Bien documentado y muy usado en el entorno 42.

- **UTM:**
  - Muy útil en **Mac con Apple Silicon (M1/M2)**.
  - Soporta virtualización y emulación QEMU.
  - Interfaz diferente a VirtualBox, con algunas limitaciones según el modo usado.

---

## Instrucciones

> Nota: Esta guía está redactada tomando como ejemplo **Debian estable en VirtualBox**, que es exactamente el entorno en el que he realizado Born2beRoot. Adáptala si usas Rocky/UTM.

### 1. Prerrequisitos

- Un equipo host (macOS, Linux o Windows) con:
  - Al menos 8 GB de RAM.
  - 20–30 GB de espacio libre.
- Hipervisor:
  - **VirtualBox** (el que he usado).
  - O **UTM** en Mac M1/M2 si VirtualBox no es viable.
- ISO de **Debian stable (netinst)** descargada desde la web oficial.

### 2. Crear la máquina virtual

1. Abre VirtualBox y crea una **nueva VM**:
   - Nombre: `Born2beRoot` o `<login>42`.
   - Tipo: Linux.
   - Versión: Debian (64-bit).
2. Asigna recursos:
   - RAM: 1024–2048 MB (mínimo 1 GB).
   - CPUs: 1–2.
3. Crea un **disco virtual**:
   - Tamaño: 20–30 GB.
   - Tipo: VDI, almacenamiento dinámico.
4. Asocia la ISO de Debian como unidad óptica en la configuración de la VM.
5. Inicia la VM desde la ISO.

### 3. Particionado con LVM cifrado (Debian)

En el instalador de Debian:

1. Elige idioma, teclado, zona horaria.
2. Configura el **hostname** temporal (más tarde lo ajustaremos): `<login>42`.
3. Cuando llegues al particionado:
   - Selecciona **Manual**.
   - Crea una partición primaria para **LUKS** (por ejemplo, todo el disco).
   - Marca esa partición como “usar como: volumen físico para cifrado”.
   - Configura el cifrado (LUKS) y asigna una **passphrase fuerte**.
   - Sobre el dispositivo cifrado, crea un **grupo de volúmenes LVM**.
   - Dentro del VG crea al menos 2 LVs (todos dentro del cifrado):
     - `LV_root` → punto de montaje `/` (ext4).
     - `LV_home` (o `/var`) → punto de montaje `"/home"` (ext4).
     - Opcional: `LV_swap` (tipo swap).
4. Finaliza el particionado y continúa la instalación.

### 4. Instalación mínima de Debian

Durante la selección de paquetes:

- No marques ningún **entorno de escritorio**.
- Selecciona solo:
  - `standard system utilities`.
  - (Opcional) `SSH server` (yo lo instalé desde el principio).

Espera a que la instalación finalice, instala el cargador de arranque (GRUB) y reinicia sin la ISO.

### 5. Configuración inicial del sistema (Debian)

Inicia sesión como `root` o como tu usuario `<login>` (y haz `su -`):

#### 5.1 Hostname

Establece el hostname:

```bash
hostnamectl set-hostname <login>42
```

Verifica y, si es necesario, ajusta también `/etc/hosts` para que contenga algo como:

```text
127.0.0.1   localhost
127.0.1.1   <login>42
```

#### 5.2 Usuarios y grupos

1. Crea el grupo `user42` si no existe:

```bash
sudo groupadd user42
```

2. Asegúrate de que tu usuario `<login>` existe (si no, créalo):

```bash
adduser <login>
```

3. Añade el usuario `<login>` a los grupos `sudo` y `user42`:

```bash
usermod -aG sudo,user42 <login>
```

4. Verifica:

```bash
id <login>
```

### 6. Política de contraseñas (Debian + PAM)

En Debian se usa **PAM** con el módulo `pam_pwquality`. Esto es lo que configuré:

1. Instala el módulo (si no está):

```bash
apt update
apt install libpam-pwquality
```

2. Edita `/etc/pam.d/common-password` y asegúrate de tener una línea similar a:

```text
password  requisite   pam_pwquality.so retry=3 minlen=10 ucredit=-1 lcredit=-1 dcredit=-1 maxrepeat=3 reject_username difok=7
```

- `minlen=10`: mínimo 10 caracteres.
- `ucredit=-1`, `lcredit=-1`, `dcredit=-1`: al menos una mayúscula, una minúscula y un dígito.
- `maxrepeat=3`: no más de 3 caracteres idénticos consecutivos.
- `reject_username`: no permite incluir el nombre de usuario.
- `difok=7`: al menos 7 caracteres distintos con respecto a la contraseña anterior (ajusta según subject para root).

3. Configura caducidad y advertencias con `chage` (para cada usuario, incluido `root`):

```bash
chage -M 30 <login>   # Expira cada 30 días
chage -m 2 <login>    # Mínimo 2 días entre cambios
chage -W 7 <login>    # Aviso 7 días antes de caducar
```

Repite para `root`:

```bash
chage -M 30 root
chage -m 2 root
chage -W 7 root
```

4. Cambia todas las contraseñas después de configurar la política (así lo hice):

```bash
passwd root
passwd <login>
```

### 7. Configuración de sudo (Debian)

Instala y configura `sudo`:

1. Instala:

```bash
apt install sudo
```

2. Edita la configuración segura con:

```bash
visudo
```

Añade (o ajusta) estas líneas:

```text
Defaults        passwd_tries=3
Defaults        badpass_message="Wrong password. This incident will be reported."
Defaults        logfile="/var/log/sudo/sudo.log"
Defaults        log_input,log_output
Defaults        requiretty
Defaults        secure_path="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/snap/bin"
```

3. Crea el directorio de logs:

```bash
mkdir -p /var/log/sudo
chown root:root /var/log/sudo
chmod 700 /var/log/sudo
```

### 8. Configuración de SSH (puerto 4242 en Debian)

1. Instala el servidor SSH (si no lo hiciste en la instalación):

```bash
apt install openssh-server
```

2. Edita `/etc/ssh/sshd_config` y ajusta:

```text
Port 4242
PermitRootLogin no
PasswordAuthentication yes
```

3. Reinicia el servicio:

```bash
systemctl restart ssh
systemctl enable ssh
```

4. Prueba desde la máquina host:

```bash
ssh -p 4242 <login>@<ip_de_la_vm>
```

### 9. Firewall con UFW (Debian)

1. Instala `ufw`:

```bash
apt install ufw
```

2. Política por defecto y reglas:

```bash
ufw default deny incoming
ufw default allow outgoing
ufw allow 4242/tcp
```

3. Activa el firewall:

```bash
ufw enable
ufw status verbose
```

---

### 10. Script `monitoring.sh` (Debian)

Crea un script en Bash que muestre periódicamente información del sistema mediante `wall`. Así lo planteé:

1. Crea el archivo, por ejemplo en `/usr/local/bin/monitoring.sh`:

```bash
nano /usr/local/bin/monitoring.sh
```

2. Ejemplo de contenido:

```bash
#!/bin/bash
# monitoring.sh - Born2beRoot

ARCH=$(uname -a)
PHYS_CPU=$(lscpu | awk '/^Socket\(s\)/ {print $2}')
VCPU=$(nproc)
MEM_TOTAL=$(free -m | awk '/Mem:/ {print $2}')
MEM_USED=$(free -m | awk '/Mem:/ {print $3}')
MEM_PERC=$(awk "BEGIN {printf \"%.2f\", ($MEM_USED/$MEM_TOTAL)*100}")
DISK_USED=$(df -Bm / | awk 'END {print $3}')
DISK_TOTAL=$(df -Bm / | awk 'END {print $2}')
DISK_PERC=$(df -Bm / | awk 'END {print $5}')
CPU_LOAD=$(top -bn1 | grep "Cpu(s)" | awk '{print 100-$8}' | awk '{printf "%.1f", $1}')
LAST_BOOT=$(who -b | awk '{print $3 " " $4}')
LVM_USE=$(lsblk | grep -q "lvm" && echo "yes" || echo "no")
TCP_CONN=$(ss -tan | grep ESTAB | wc -l)
USERS_LOG=$(who | wc -l)
IPV4=$(hostname -I | awk '{print $1}')
MAC=$(ip link show | awk '/ether/ {print $2; exit}')
SUDO_CMDS=$(grep -c "COMMAND=" /var/log/sudo/sudo.log 2>/dev/null || echo 0)

wall <<EOF
#Architecture: $ARCH
#CPU physical : $PHYS_CPU
#vCPU : $VCPU
#Memory Usage: ${MEM_USED}/${MEM_TOTAL}MB (${MEM_PERC}%)
#Disk Usage: ${DISK_USED}/${DISK_TOTAL}MB (${DISK_PERC})
#CPU load: ${CPU_LOAD}%
#Last boot: ${LAST_BOOT}
#LVM use: $LVM_USE
#Connections TCP : $TCP_CONN ESTABLISHED
#User log: $USERS_LOG
#Network: IP $IPV4 ($MAC)
#Sudo : $SUDO_CMDS cmd
EOF
```

3. Hazlo ejecutable:

```bash
chmod +x /usr/local/bin/monitoring.sh
```

4. Programa su ejecución cada 10 minutos con `cron` (como `root`):

```bash
crontab -e
```

Añade:

```text
*/10 * * * * /usr/local/bin/monitoring.sh
```

El script se ejecutará al arranque (cuando `cron` comience) y cada 10 minutos, enviando la salida a todos los TTY mediante `wall`.

---

### 11. Generar `signature.txt` (desde el host)

En tu máquina host, localiza el archivo de disco de la VM:

- **macOS (VirtualBox):** `~/VirtualBox VMs/<nombre_vm>/<nombre_disk>.vdi`
- **Linux (VirtualBox):** `~/VirtualBox VMs/<nombre_vm>/<nombre_disk>.vdi`
- **Windows (VirtualBox):** `%HOMEDRIVE%%HOMEPATH%\VirtualBox VMs\<nombre_vm>\<nombre_disk>.vdi`
- **Mac M1 (UTM):** `~/Library/Containers/com.utmapp.UTM/Data/Documents/<vm>.utm/Images/disk-0.qcow2`

Ejecuta el hash **sha1** sobre el disco:

- macOS / Linux (VirtualBox):

```bash
shasum rocky_serv.vdi      # adapta el nombre de archivo
```

- Linux (otra variante):

```bash
sha1sum rocky_serv.vdi
```

- Mac M1 (UTM):

```bash
shasum rocky.utm/Images/disk-0.qcow2
```

Copia solo el hash (por ejemplo: `6e657c4619944be17df3c31faa030c25e43e40af`) en un archivo `signature.txt` en la raíz de tu repositorio Git.

> Importante: No subas la máquina virtual al repositorio. Únicamente `signature.txt`.

---

### 12. Uso y comprobaciones para la evaluación (Debian)

Al iniciar la VM para la defensa:

1. Verifica:
   - Hostname: `hostname` → `<login>42`.
   - Firewall: `ufw status` → activo, solo puerto 4242 abierto.
2. Comprueba `SSH`:
   - Desde el host: `ssh -p 4242 <login>@<ip>` (sin root).
3. Comprueba la política de contraseñas:
   - `chage -l <login>` y `chage -l root`.
4. Revisa `sudo`:
   - Ejecuta algún comando con `sudo` y comprueba logs en `/var/log/sudo/`.
5. Confirma configuración LVM + cifrado:
   - `lsblk`, `sudo cryptsetup status <nombre_dispositivo>`.
6. Verifica `monitoring.sh`:
   - Comprueba entrada en `crontab -l`.
   - Ejecuta manualmente: `/usr/local/bin/monitoring.sh`.
   - Verifica que el mensaje se muestra en los TTY (con `wall`).

---

## Resources

### Documentación y referencias

- Debian:
  - https://www.debian.org/doc/
- Rocky Linux (comparativa):
  - https://docs.rockylinux.org/
- VirtualBox:
  - https://www.virtualbox.org/manual/
- UTM:
  - https://docs.getutm.app/
- AppArmor:
  - https://gitlab.com/apparmor/apparmor/-/wikis/home
- SELinux:
  - https://selinuxproject.org/page/Main_Page
- UFW:
  - https://help.ubuntu.com/community/UFW
- firewalld:
  - https://firewalld.org/documentation/
- SSH:
  - `man sshd`, `man sshd_config`
- sudo:
  - `man sudo`, `man sudoers`
- PAM y políticas de contraseñas:
  - `man pam_pwquality`
  - `/etc/pam.d/common-password`
- cron:
  - `man cron`, `man crontab`

### Uso de IA en este proyecto

- **Herramienta**: GitHub Copilot (modelo GPT-5.1).
- **Tareas para las que se utilizó:**
  - Redacción y estructuración de este `README.md` en formato explicativo/tutorial.
  - Revisión de la lista de pasos a seguir (instalación, particionado, políticas de seguridad) en **Debian**.
  - Sugerencia de un ejemplo de script `monitoring.sh` y parámetros típicos de `pam_pwquality`, `sudoers` y `ufw`.

La instalación en Debian, configuración de la máquina virtual, decisiones de particionado y pruebas se han realizado manualmente, contrastando siempre con el subject oficial del proyecto Born2beRoot y la documentación indicada arriba.