# Práctica Ansible-Docker: Automatización en 5 Servidores Ubuntu

Este proyecto tiene como objetivo **automatizar la instalación y configuración de aplicaciones en servidores Ubuntu** usando **Docker** y **Ansible**.

---

## Contenido del proyecto

- `Dockerfile` → Imagen personalizada de Ubuntu con:
  - SSH Server instalado
  - Usuario `ansible` con password `ansible`
  - Privilegios sudo sin password

- `docker-compose.yml` → Crea 5 contenedores de Ubuntu usando la imagen anterior.
  <img width="1915" height="771" alt="contenedor docker 5 ser" src="https://github.com/user-attachments/assets/264a5eff-4c4b-43c4-85d4-216804b51f4c" />


- `inventario.ini` → Archivo de inventario de Ansible con IPs, usuario y contraseña.

- `ansible.cfg` → Configuración de Ansible apuntando al inventario y con SSH ignorando advertencias.

- `playbooks/` → Carpeta que contiene los playbooks de Ansible:
  - Actualizar paquetes APT
  - Crear usuario `itla`
  - Crear carpeta `app` y archivo `hola.txt`
  - Instalar `cowsay` y `htop`

---

## Requisitos

- **Docker** instalado en el equipo
- **Docker Compose** instalado
- **Ansible** (si usas Windows, instalar primero WSL con Ubuntu)
- Conocimientos básicos de terminal

---

## Uso

### 1️⃣ Levantar los servidores
<img width="1181" height="562" alt="servidor corriendo " src="https://github.com/user-attachments/assets/04179044-e040-46af-b1aa-bcafd7184ca9" />


Desde la carpeta del proyecto:
<img width="1151" height="278" alt="verificacion dentro del contenedor" src="https://github.com/user-attachments/assets/c2dae4c5-992f-4d34-bbce-cd92e492c6ca" />

```bash
docker compose up -d --build
