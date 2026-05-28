# Laboratorio 6.1: Automatización de Tareas Administrativas con Bash

<div align="center">

**Universidad San Francisco Xavier de Chuquisaca**  
Facultad de Tecnología — Ingeniería de Sistemas

| | |
|---|---|
| **Estudiante** | Janet Chambi Condori |
| **Asignatura** | Infraestructura, Plataformas Tecnológicas y Redes (SIS313) |
| **Docente** | Ing. Marcelo Quispe Ortega |
| **Semestre** | 1/2026 — 5to Semestre |

</div>

---

## Índice

1. [Introducción](#1-introducción)
2. [Objetivos](#2-objetivos)
3. [Arquitectura del Entorno](#3-arquitectura-del-entorno)
4. [Práctica Individual](#4-práctica-individual)
   - 4.1 [Configuración de Red](#41-configuración-de-red)
   - 4.2 [Script de Bienvenida y Log](#42-script-de-bienvenida-y-log)
   - 4.3 [Verificación de Archivos y Directorios](#43-verificación-de-archivos-y-directorios)
   - 4.4 [Procesamiento de Puertos con Pipes](#44-procesamiento-de-puertos-con-pipes)
   - 4.5 [Análisis de Logs con Bucles](#45-análisis-de-logs-con-bucles)
   - 4.6 [Gestión Masiva de Usuarios desde CSV](#46-gestión-masiva-de-usuarios-desde-csv)
   - 4.7 [Despliegue Desatendido de Nginx](#47-despliegue-desatendido-de-nginx)
   - 4.8 [Limpieza Automatizada de Logs](#48-limpieza-automatizada-de-logs)
   - 4.9 [Rollback de Usuarios](#49-rollback-de-usuarios)
   - 4.10 [Health Check de Servicios](#410-health-check-de-servicios)
   - 4.11 [Menú Interactivo de Administración](#411-menú-interactivo-de-administración)
5. [Práctica Grupal](#5-práctica-grupal)
   - 5.1 [Configuración en Modo Puente](#51-configuración-en-modo-puente)
   - 5.2 [Script de Deploy Personalizado](#52-script-de-deploy-personalizado)
   - 5.3 [Ejecución y Validación Cruzada](#53-ejecución-y-validación-cruzada)
6. [Conclusiones](#6-conclusiones)
7. [Anexos](#7-anexos)

---

## 1. Introducción

La administración de servidores Linux en entornos de producción implica la ejecución recurrente de tareas que, realizadas manualmente, consumen tiempo y son propensas a errores humanos. Desde la creación de cuentas de usuario hasta la verificación del estado de servicios críticos, la rotación de logs y el despliegue de software, cada una de estas operaciones puede y debe ser automatizada.

**Bash** (Bourne Again Shell) es el intérprete de comandos por defecto en la mayoría de distribuciones Linux y constituye la herramienta fundamental para la automatización de tareas administrativas. A través de scripts Bash es posible encadenar comandos, implementar lógica condicional, iterar sobre conjuntos de datos, procesar archivos de texto y construir interfaces de usuario en la terminal.

En este laboratorio se desarrollaron 11 scripts progresivos que abarcan desde conceptos fundamentales como variables y redireccionamiento, hasta aplicaciones avanzadas como la gestión masiva de usuarios, el despliegue desatendido de servicios y la construcción de menús interactivos de administración.

---

## 2. Objetivos

- Dominar los fundamentos de Bash Scripting: variables, argumentos posicionales, condicionales, bucles y pipes.
- Automatizar tareas repetitivas de administración como gestión de usuarios, monitoreo de servicios y análisis de logs.
- Desarrollar scripts reutilizables para el despliegue de software y la verificación de estado del sistema.
- Construir interfaces CLI mediante menús interactivos que faciliten la ejecución controlada de tareas administrativas.
- Replicar la automatización en múltiples servidores mediante SSH sin contraseña.

---

## 3. Arquitectura del Entorno

### Tabla de Infraestructura

| VM | Hostname | Rol | IP | Interfaces |
|---|---|---|---|---|
| Lab6.1-Admin | admin | Servidor de Administración | 192.168.40.2 | NAT + Red Interna |
| Lab6.1-Target | target | Servidor Objetivo | 192.168.40.3 | Red Interna |

### Diagrama de Red

```
Internet
    ↓ NAT
[VM Admin — 192.168.40.2]
    │ Scripts, Cron, Menú
    │ SSH sin contraseña (ed25519)
    ↓
[VM Target — 192.168.40.3]
    Pruebas de usuarios, servicios, deploy
```

La VM Admin actúa como gateway y servidor de administración. Desde ella se ejecutan todos los scripts y se replican en la VM Target mediante SSH con autenticación por clave pública.

---

## 4. Práctica Individual

### 4.1 Configuración de Red

#### VM Admin — Netplan

```bash
sudo nano /etc/netplan/50-cloud-init.yaml
```

```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      dhcp4: true
    enp0s8:
      dhcp4: no
      optional: true
      addresses:
        - 192.168.40.2/29
      nameservers:
        addresses:
          - 8.8.8.8
```

```bash
sudo netplan apply
```

![Configuración de red VM Admin](img/individual/01-admin-netplan.png)

#### VM Target — Netplan

```yaml
network:
  version: 2
  ethernets:
    enp0s8:
      dhcp4: no
      optional: true
      addresses:
        - 192.168.40.3/29
      nameservers:
        addresses:
          - 192.168.40.2
      routes:
        - to: default
          via: 192.168.40.2
```

![Configuración de red VM Target](img/individual/02-target-netplan.png)

#### Reenvío de paquetes y NAT (VM Admin)

```bash
sudo nano /etc/sysctl.conf
# net.ipv4.ip_forward=1
sudo sysctl -p
sudo iptables -t nat -A POSTROUTING -o enp0s3 -j MASQUERADE
sudo apt install iptables-persistent
sudo netfilter-persistent save
```

![IP forwarding y NAT habilitados](img/individual/03-nat-config.png)

#### Configurar SSH por clave pública

```bash
ssh-keygen -t ed25519 -C "admin@lab61" -f ~/.ssh/id_lab61
ssh-copy-id -i ~/.ssh/id_lab61.pub janet@192.168.40.3
ssh -i ~/.ssh/id_lab61 janet@192.168.40.3
```

![Generación de clave y conexión SSH sin contraseña](img/individual/04-ssh-key.png)

#### Preparar directorios de trabajo

```bash
sudo mkdir -p /opt/admin_scripts
sudo mkdir -p /var/backups/data_center
sudo chmod 755 /opt/admin_scripts
```

---

### 4.2 Script de Bienvenida y Log

**Concepto:** Variables, argumentos posicionales (`$1`, `$2`), variable de entorno (`$USER`), redireccionamiento append (`>>`).

```bash
sudo nano /opt/admin_scripts/01_intro.sh
```

```bash
#!/bin/bash
# Script de bienvenida y registro de acceso

LOG_FILE="/tmp/admin_access.log"
NOMBRE=$1
ROL=$2

echo "========================================="
echo "¡Bienvenido, $NOMBRE! Su rol es $ROL."
echo "========================================="

echo "$(date '+%Y-%m-%d %H:%M:%S') - Usuario del sistema: $USER. Nombre: $NOMBRE, Rol: $ROL." >> $LOG_FILE

echo "Último registro añadido a $LOG_FILE:"
tail -n 1 $LOG_FILE
```

**Ejecución:**

```bash
sudo chmod +x /opt/admin_scripts/01_intro.sh
/opt/admin_scripts/01_intro.sh "Janet Chambi" "Administradora"
/opt/admin_scripts/01_intro.sh "Marcelo Quispe" "Docente"
```

**Verificación del log:**

```bash
cat /tmp/admin_access.log
```

![Script de bienvenida ejecutado con dos usuarios](img/individual/05-intro-script.png)

---

### 4.3 Verificación de Archivos y Directorios

**Concepto:** Condicionales `if`, operadores `-f` (archivo), `-d` (directorio), `-gt` (mayor que).

```bash
sudo nano /opt/admin_scripts/02_check.sh
```

```bash
#!/bin/bash
# Verificación rápida de archivos y directorios críticos

LOG_FILE="/tmp/admin_access.log"
DIR_WEB="/var/www/html"

if [ -f "$LOG_FILE" ]; then
    echo "[OK] El archivo de log $LOG_FILE existe."
else
    echo "[ALERTA] El archivo de log NO fue encontrado."
fi

if [ -d "$DIR_WEB" ]; then
    echo "[OK] El directorio web $DIR_WEB existe."
else
    echo "[ERROR] El directorio web $DIR_WEB no existe. Creándolo..."
    sudo mkdir -p "$DIR_WEB"
    echo "[OK] Directorio creado."
fi

USAGE=$(df -h / | awk 'NR==2 {print $5}' | sed 's/%//g')
if [ "$USAGE" -gt 85 ]; then
    echo "[CRITICO] Uso de disco: $USAGE%. Limpieza requerida."
else
    echo "[OK] Uso de disco: $USAGE%."
fi
```

**Ejecución:**

```bash
sudo chmod +x /opt/admin_scripts/02_check.sh
/opt/admin_scripts/02_check.sh
```

![Verificación de archivos, directorio y disco](img/individual/06-check-script.png)

---

### 4.4 Procesamiento de Puertos con Pipes

**Concepto:** Pipes (`|`), `ss`, `grep`, `awk`, `cut`, `sort`, `uniq`.

```bash
sudo nano /opt/admin_scripts/03_pipes.sh
```

```bash
#!/bin/bash
# Top 5 puertos TCP en escucha

echo "Top 5 puertos TCP más utilizados:"
sudo ss -tuln | grep 'tcp ' | awk '{print $5}' | cut -d':' -f2 | sort | uniq -c | sort -nr | head -n 5
```

**Desglose del pipe:**

| Comando | Función |
|---|---|
| `ss -tuln` | Lista sockets TCP/UDP en escucha |
| `grep 'tcp '` | Filtra solo líneas TCP |
| `awk '{print $5}'` | Extrae columna 5 (dirección:puerto) |
| `cut -d':' -f2` | Separa por `:` y toma el puerto |
| `sort \| uniq -c` | Cuenta ocurrencias únicas |
| `sort -nr \| head -n 5` | Ordena descendente y muestra top 5 |

**Ejecución:**

```bash
sudo chmod +x /opt/admin_scripts/03_pipes.sh
/opt/admin_scripts/03_pipes.sh
```

![Top 5 puertos TCP en escucha](img/individual/07-pipes-script.png)

---

### 4.5 Análisis de Logs con Bucles

**Concepto:** Bucle `for` (iterar archivos), bucle `while read` (procesar línea por línea).

```bash
sudo nano /opt/admin_scripts/04_summarize_logs.sh
```

```bash
#!/bin/bash
# Análisis de logs de Nginx con bucles

LOG_DIR="/var/log/nginx/"
ACCESS_LOG="/var/log/nginx/access.log"
STATUS_COUNT=0

echo "--- 1. Conteo de archivos log (bucle FOR) ---"

for LOG_FILE in $LOG_DIR*.log; do
    if [ -f "$LOG_FILE" ]; then
        LINE_COUNT=$(wc -l < "$LOG_FILE")
        echo "  [FOR] $(basename $LOG_FILE): $LINE_COUNT líneas"
    fi
done

echo -e "\n--- 2. Análisis de peticiones 200 (bucle WHILE) ---"

if [ -f "$ACCESS_LOG" ]; then
    while read LINE; do
        if echo "$LINE" | grep -q " 200 "; then
            STATUS_COUNT=$((STATUS_COUNT + 1))
        fi
    done < "$ACCESS_LOG"
    echo "  [WHILE] Total peticiones HTTP 200: $STATUS_COUNT"
else
    echo "  [ERROR] $ACCESS_LOG no encontrado"
fi
```

**Ejecución:**

```bash
sudo chmod +x /opt/admin_scripts/04_summarize_logs.sh
sudo /opt/admin_scripts/04_summarize_logs.sh
```

![Análisis de logs con for y while](img/individual/08-logs-script.png)

---

### 4.6 Gestión Masiva de Usuarios desde CSV

**Concepto:** `IFS=','` (separador de campos), `read -r`, `useradd`, `groupadd`, ejecución remota con `scp` + `ssh`.

**Crear archivo CSV:**

```bash
sudo bash -c 'echo "ana_sistemas,sistemas" > /opt/admin_scripts/usuarios.csv'
sudo bash -c 'echo "luis_soporte,soporte" >> /opt/admin_scripts/usuarios.csv'
sudo bash -c 'echo "eva_sistemas,sistemas" >> /opt/admin_scripts/usuarios.csv'
sudo bash -c 'echo "carlos_redes,redes" >> /opt/admin_scripts/usuarios.csv'
```

**Script:**

```bash
sudo nano /opt/admin_scripts/05_user_manager.sh
```

```bash
#!/bin/bash
# Gestión masiva de usuarios y grupos desde CSV

CSV_FILE="/opt/admin_scripts/usuarios.csv"

if [ ! -f "$CSV_FILE" ]; then
    echo "[ERROR] Archivo $CSV_FILE no encontrado."
    exit 1
fi

cat "$CSV_FILE" | while IFS=',' read -r USERNAME GROUPNAME; do
    GROUPNAME=$(echo "$GROUPNAME" | tr -d '[:space:]')
    USERNAME=$(echo "$USERNAME" | tr -d '[:space:]')

    if ! grep -q "^$GROUPNAME:" /etc/group; then
        sudo groupadd "$GROUPNAME"
        echo "[OK] Grupo '$GROUPNAME' creado."
    fi

    if ! id "$USERNAME" &>/dev/null; then
        sudo useradd -m -g "$GROUPNAME" -s /bin/bash "$USERNAME"
        echo "[OK] Usuario '$USERNAME' creado (grupo: $GROUPNAME)."
    else
        echo "[INFO] Usuario '$USERNAME' ya existe."
    fi
done
```

**Ejecución local:**

```bash
sudo chmod +x /opt/admin_scripts/05_user_manager.sh
sudo /opt/admin_scripts/05_user_manager.sh
```

**Verificación:**

```bash
grep -E "sistemas|soporte|redes" /etc/group
id ana_sistemas
id luis_soporte
```

![Usuarios y grupos creados desde CSV](img/individual/09-users-script.png)

**Replicar en VM Target:**

```bash
scp -i ~/.ssh/id_lab61 /opt/admin_scripts/usuarios.csv /opt/admin_scripts/05_user_manager.sh janet@192.168.40.3:/tmp/
ssh -i ~/.ssh/id_lab61 janet@192.168.40.3 "sudo bash /tmp/05_user_manager.sh"
```

![Ejecución remota de gestión de usuarios en VM Target](img/individual/10-users-remote.png)

---

### 4.7 Despliegue Desatendido de Nginx

**Concepto:** `apt install -y` (sin interacción), `systemctl enable --now`, verificación con `systemctl is-active`.

```bash
sudo nano /opt/admin_scripts/deploy_nginx.sh
```

```bash
#!/bin/bash
# Despliegue desatendido de Nginx y configuración base

echo "[INFO] Iniciando despliegue de Nginx..."

sudo apt update
sudo apt install nginx -y

sudo systemctl enable --now nginx

if systemctl is-active --quiet nginx; then
    echo "[OK] Nginx instalado y activo."
else
    echo "[ERROR] Nginx no pudo iniciarse."
    exit 1
fi

sudo bash -c 'echo "<h1>Servidor desplegado automaticamente</h1>" > /var/www/html/index.html'
sudo bash -c 'echo "<p>Fecha de despliegue: '"$(date)'"</p>" >> /var/www/html/index.html'

echo "[OK] Despliegue completado."
```

**Ejecutar en VM Target vía SSH:**

```bash
sudo chmod +x /opt/admin_scripts/deploy_nginx.sh
scp -i ~/.ssh/id_lab61 /opt/admin_scripts/deploy_nginx.sh janet@192.168.40.3:/tmp/
ssh -i ~/.ssh/id_lab61 janet@192.168.40.3 "sudo bash /tmp/deploy_nginx.sh"
```

**Verificar:**

```bash
curl http://192.168.40.3
```

![Deploy de Nginx remoto y verificación con curl](img/individual/11-deploy-nginx.png)

---

### 4.8 Limpieza Automatizada de Logs

**Concepto:** `find -mtime +30` (archivos de más de 30 días), `-delete`, `tee -a` (escribir a archivo y pantalla).

```bash
sudo nano /opt/admin_scripts/log_cleanup.sh
```

```bash
#!/bin/bash
# Limpieza automatizada de logs antiguos del sistema

DIAS=30
LOG_DIRS="/var/log /var/log/nginx /var/log/apache2"
REPORTE="/tmp/cleanup_report.log"

echo "[INFO] Iniciando limpieza de logs mayores a $DIAS dias..." | sudo tee "$REPORTE"

for DIR in $LOG_DIRS; do
    if [ -d "$DIR" ]; then
        COUNT=$(find "$DIR" -type f -name "*.log*" -mtime +$DIAS | wc -l)
        if [ "$COUNT" -gt 0 ]; then
            find "$DIR" -type f -name "*.log*" -mtime +$DIAS -delete
            echo "[OK] $DIR: $COUNT logs eliminados." | sudo tee -a "$REPORTE"
        else
            echo "[INFO] $DIR: No hay logs antiguos para eliminar." | sudo tee -a "$REPORTE"
        fi
    fi
done

echo "[INFO] Limpieza finalizada. Reporte: $REPORTE" | sudo tee -a "$REPORTE"
```

**Ejecución:**

```bash
sudo chmod +x /opt/admin_scripts/log_cleanup.sh
sudo /opt/admin_scripts/log_cleanup.sh
cat /tmp/cleanup_report.log
```

![Limpieza de logs con reporte generado](img/individual/12-cleanup-script.png)

---

### 4.9 Rollback de Usuarios

**Concepto:** `userdel -r` (eliminar usuario y home), `groupdel`, confirmación interactiva con `read -p`.

```bash
sudo nano /opt/admin_scripts/user_cleanup.sh
```

```bash
#!/bin/bash
# Rollback: eliminar usuarios y grupos creados desde el CSV

CSV_FILE="/opt/admin_scripts/usuarios.csv"

if [ ! -f "$CSV_FILE" ]; then
    echo "[ERROR] Archivo $CSV_FILE no encontrado."
    exit 1
fi

echo "⚠️  Este script eliminará los usuarios y grupos definidos en $CSV_FILE"
read -p "¿Continuar? (si/no): " CONFIRM

if [ "$CONFIRM" != "si" ]; then
    echo "Cancelado."
    exit 0
fi

cat "$CSV_FILE" | while IFS=',' read -r USERNAME GROUPNAME; do
    USERNAME=$(echo "$USERNAME" | tr -d '[:space:]')
    GROUPNAME=$(echo "$GROUPNAME" | tr -d '[:space:]')

    if id "$USERNAME" &>/dev/null; then
        sudo userdel -r "$USERNAME"
        echo "[OK] Usuario '$USERNAME' eliminado."
    else
        echo "[INFO] Usuario '$USERNAME' no existe."
    fi

    if grep -q "^$GROUPNAME:" /etc/group; then
        MEMBERS=$(grep "^$GROUPNAME:" /etc/group | cut -d':' -f4)
        if [ -z "$MEMBERS" ]; then
            sudo groupdel "$GROUPNAME"
            echo "[OK] Grupo '$GROUPNAME' eliminado."
        else
            echo "[INFO] Grupo '$GROUPNAME' tiene miembros, no se elimina."
        fi
    fi
done
```

**Ejecución:**

```bash
sudo chmod +x /opt/admin_scripts/user_cleanup.sh
sudo /opt/admin_scripts/user_cleanup.sh
```

![Rollback de usuarios con confirmación](img/individual/13-rollback-script.png)

---

### 4.10 Health Check de Servicios

**Concepto:** `systemctl is-active`, `df`, `free`, logging con timestamps.

```bash
sudo nano /opt/admin_scripts/06_check_system.sh
```

```bash
#!/bin/bash
# Health check de servicios críticos y recursos

LOGFILE="/var/log/system_check.log"
sudo touch $LOGFILE

if ! systemctl is-active --quiet nginx; then
    echo "$(date '+%Y-%m-%d %H:%M:%S') - ALERTA: Nginx inactivo. Reiniciando..." | sudo tee -a $LOGFILE > /dev/null
    sudo systemctl restart nginx
else
    echo "$(date '+%Y-%m-%d %H:%M:%S') - OK: Nginx activo." | sudo tee -a $LOGFILE > /dev/null
fi

USAGE=$(df -h / | awk 'NR==2 {print $5}' | sed 's/%//g')
THRESHOLD=85

if [ "$USAGE" -gt "$THRESHOLD" ]; then
    echo "$(date '+%Y-%m-%d %H:%M:%S') - CRITICO: Disco al $USAGE%." | sudo tee -a $LOGFILE > /dev/null
else
    echo "$(date '+%Y-%m-%d %H:%M:%S') - OK: Disco al $USAGE%." | sudo tee -a $LOGFILE > /dev/null
fi

MEM_AVAILABLE=$(free | grep Mem | awk '{print $7}')
echo "$(date '+%Y-%m-%d %H:%M:%S') - INFO: Memoria disponible: ${MEM_AVAILABLE}KB." | sudo tee -a $LOGFILE > /dev/null

echo "----------------------------------------"
echo "Últimas entradas del log:"
sudo tail -n 5 $LOGFILE
```

**Ejecución:**

```bash
sudo chmod +x /opt/admin_scripts/06_check_system.sh
sudo /opt/admin_scripts/06_check_system.sh
```

![Health check mostrando estado de servicios y recursos](img/individual/14-healthcheck-script.png)

---

### 4.11 Menú Interactivo de Administración

**Concepto:** `case`, `while true`, `clear`, `read -p`, usuario dedicado con `.bashrc`.

**Crear usuario `menu`:**

```bash
sudo useradd -m -s /bin/bash menu
sudo passwd menu
```

**Script del menú:**

```bash
sudo nano /opt/admin_scripts/07_admin_menu.sh
```

```bash
#!/bin/bash
# Menú interactivo de administración

CHECK_SCRIPT="/opt/admin_scripts/06_check_system.sh"
USER_SCRIPT="/opt/admin_scripts/05_user_manager.sh"

while true; do
    clear
    echo "=========================================="
    echo "  M E N Ú   D E   A D M I N I S T R A C I Ó N"
    echo "=========================================="
    echo "1) Health Check (Servicios y Disco)"
    echo "2) Gestión Masiva de Usuarios (CSV)"
    echo "3) Ver Logs de Acceso"
    echo "4) Salir"
    echo "=========================================="
    read -p "Ingrese una opción [1-4]: " opcion

    case $opcion in
        1)
            echo "Ejecutando health check..."
            sudo bash "$CHECK_SCRIPT"
            read -p "Presione Enter para continuar..."
            ;;
        2)
            echo "Ejecutando gestión de usuarios..."
            sudo bash "$USER_SCRIPT"
            read -p "Presione Enter para continuar..."
            ;;
        3)
            echo "Mostrando últimos registros..."
            if [ -f /tmp/admin_access.log ]; then
                tail -n 10 /tmp/admin_access.log
            else
                echo "No hay registros aún."
            fi
            read -p "Presione Enter para continuar..."
            ;;
        4)
            echo "Saliendo del menú. ¡Hasta pronto!"
            break
            ;;
        *)
            echo "Opción inválida. Intente de nuevo."
            read -p "Presione Enter para continuar..."
            ;;
    esac
done
```

**Configurar ejecución automática:**

```bash
sudo nano /home/menu/.bashrc
# Agregar al final:
if [ -f "/opt/admin_scripts/07_admin_menu.sh" ]; then
    bash /opt/admin_scripts/07_admin_menu.sh
fi
```

**Probar:**

```bash
su - menu
```

![Menú interactivo mostrando las 4 opciones](img/individual/15-menu-script.png)

---

## 5. Práctica Grupal

### Datos del Grupo

| Integrante | Rol | VM |
|---|---|---|
| **Janet Chambi Condori** | Administradora Principal | VM Admin (scripts, menú, deploy) |
| **Jhon Christian Quispe Anagua** | Administrador Secundario | VM Target (validación, ejecución) |

### 5.1 Configuración en Modo Puente

Ambas VMs se configuraron con adaptador en **modo Puente (Bridge)** para obtener IPs reales de la red del laboratorio y poder comunicarse entre sí.

![Configuración del adaptador puente](img/grupal/01-bridge-config.png)

---

### 5.2 Script de Deploy Personalizado

Como Administradora Principal, desarrollé un script personalizado que automatiza el despliegue completo de un sitio web para el grupo:

```bash
sudo nano /opt/admin_scripts/grupo_deploy.sh
```

```bash
#!/bin/bash
# Script de deploy personalizado — Janet Chambi Condori
# Despliega un sitio web completo para el grupo

GRUPO=$1
INTEGRANTE1=$2
INTEGRANTE2=$3
DIR="/var/www/$GRUPO"

if [ -z "$GRUPO" ] || [ -z "$INTEGRANTE1" ] || [ -z "$INTEGRANTE2" ]; then
    echo "Uso: $0 <nombre_grupo> <integrante1> <integrante2>"
    exit 1
fi

echo "[INFO] Iniciando deploy del grupo $GRUPO..."

# Verificar que Nginx esté instalado
if ! command -v nginx &> /dev/null; then
    echo "[INFO] Nginx no encontrado. Instalando..."
    sudo apt update && sudo apt install nginx -y
    sudo systemctl enable --now nginx
fi

# Crear directorio del grupo
sudo mkdir -p "$DIR"

# Generar página HTML
sudo bash -c "cat > $DIR/index.html << 'HTML'
<!DOCTYPE html>
<html lang='es'>
<head>
    <meta charset='UTF-8'>
    <title>Grupo $GRUPO - Lab 6.1</title>
    <style>
        body { font-family: Arial; background: #1a1a2e; color: #eee; text-align: center; padding: 3rem; }
        h1 { color: #e94560; font-size: 2.5rem; }
        .card { background: #16213e; border-radius: 12px; padding: 2rem; margin: 1rem auto; max-width: 500px; }
        p { color: #a7a7a7; }
    </style>
</head>
<body>
    <h1>$GRUPO</h1>
    <div class='card'><h2>$INTEGRANTE1</h2><p>Administradora Principal</p></div>
    <div class='card'><h2>$INTEGRANTE2</h2><p>Administrador Secundario</p></div>
    <p>Desplegado automáticamente el $(date)</p>
</body>
</html>
HTML"

# Configurar virtual host
sudo bash -c "cat > /etc/nginx/sites-available/$GRUPO << VHOST
server {
    listen 80;
    server_name $GRUPO;
    root $DIR;
    index index.html;
}
VHOST"

sudo ln -sf /etc/nginx/sites-available/$GRUPO /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx

echo "$(date): Deploy de $GRUPO completado por $USER." | sudo tee -a /tmp/deploy.log

echo "[OK] Sitio web del grupo $GRUPO desplegado en $DIR"
echo "[OK] Accesible en http://$(hostname -I | awk '{print $1}')"
```

**Ejecución:**

```bash
sudo chmod +x /opt/admin_scripts/grupo_deploy.sh
/opt/admin_scripts/grupo_deploy.sh "janet-christian" "Janet Chambi Condori" "Jhon Christian Quispe Anagua"
```

![Deploy del grupo ejecutado correctamente](img/grupal/02-deploy-grupo.png)

---

### 5.3 Ejecución y Validación Cruzada

**Copiar script al compañero:**

```bash
scp /opt/admin_scripts/grupo_deploy.sh christian@IP_COMPAÑERO:/tmp/
```

**Crear health check cruzado:**

```bash
sudo nano /opt/admin_scripts/cross_healthcheck.sh
```

```bash
#!/bin/bash
# Health check cruzado — verificar servidor del compañero

IP_COMPANERO=$1

if [ -z "$IP_COMPANERO" ]; then
    echo "Uso: $0 <IP_del_compañero>"
    exit 1
fi

echo "=== Health Check Cruzado ==="
echo "Verificando servidor: $IP_COMPANERO"
echo ""

# Verificar ping
if ping -c 2 -W 2 "$IP_COMPANERO" &> /dev/null; then
    echo "[OK] Servidor accesible (ping)"
else
    echo "[ERROR] Servidor no responde al ping"
    exit 1
fi

# Verificar servicio web
HTTP_CODE=$(curl -s -o /dev/null -w "%{http_code}" http://$IP_COMPANERO)
if [ "$HTTP_CODE" = "200" ]; then
    echo "[OK] Servidor web responde (HTTP $HTTP_CODE)"
else
    echo "[ERROR] Servidor web no responde (HTTP $HTTP_CODE)"
fi

# Verificar SSH
if nc -zw2 "$IP_COMPANERO" 22 &> /dev/null; then
    echo "[OK] SSH accesible (puerto 22)"
else
    echo "[WARN] SSH no accesible en puerto 22"
fi

echo ""
echo "=== Verificación completada ==="
```

**Ejecución:**

```bash
sudo chmod +x /opt/admin_scripts/cross_healthcheck.sh
/opt/admin_scripts/cross_healthcheck.sh IP_COMPAÑERO
```

![Health check cruzado verificando servidor del compañero](img/grupal/03-cross-healthcheck.png)

---

## 6. Conclusiones

La automatización mediante Bash scripting es una competencia fundamental para cualquier administrador de sistemas. A lo largo de este laboratorio pude constatar que tareas que manualmente tomarían minutos o incluso horas pueden reducirse a la ejecución de un solo comando.

Los conceptos más valiosos que aprendí fueron la gestión masiva de usuarios desde archivos CSV, que permite escalar la administración de cuentas en múltiples servidores sin intervención manual; el health check automático, que puede integrarse con cron para monitoreo continuo; y el menú interactivo, que simplifica la operación del sistema para usuarios no técnicos.

La práctica grupal demostró que los scripts bien diseñados son portables: el mismo script de deploy funcionó tanto en mi VM como en la de mi compañero sin modificaciones, validando el principio de reutilización que es central en la automatización profesional.

---

## 7. Anexos

### Estructura de archivos creados

```
/opt/admin_scripts/
├── 01_intro.sh           # Bienvenida y log
├── 02_check.sh           # Verificación de archivos
├── 03_pipes.sh           # Puertos con pipes
├── 04_summarize_logs.sh  # Análisis de logs
├── 05_user_manager.sh    # Gestión de usuarios CSV
├── 06_check_system.sh    # Health check
├── 07_admin_menu.sh      # Menú interactivo
├── deploy_nginx.sh       # Deploy desatendido
├── log_cleanup.sh        # Limpieza de logs
├── user_cleanup.sh       # Rollback de usuarios
├── grupo_deploy.sh       # Deploy grupal
├── cross_healthcheck.sh  # Health check cruzado
└── usuarios.csv          # Archivo de usuarios
```

### Comandos de verificación rápida

```bash
# Ver todos los scripts
ls -la /opt/admin_scripts/

# Verificar usuarios creados
grep -E "sistemas|soporte|redes" /etc/group

# Ver logs generados
cat /tmp/admin_access.log
cat /tmp/cleanup_report.log
cat /tmp/deploy.log
sudo cat /var/log/system_check.log

# Probar menú
su - menu
```

---

*Informe elaborado por Janet Chambi Condori — Ingeniería de Sistemas, 5to Semestre*  
*Universidad San Francisco Xavier de Chuquisaca — Mayo 2026*
