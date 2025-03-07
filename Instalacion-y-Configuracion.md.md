
# Instalacion-y-Configuracion.md

## Requisitos Previos

- Ubuntu 24.04
- ROS 2 Rolling
- Gazebo Sim (Ionic)

### 🔹 Instalación de ROS 2 y Dependencias

```bash
sudo apt update && sudo apt install locales
sudo locale-gen en_US.UTF-8
sudo update-locale LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8
```

### 🔹 Clonación del Repositorio y Compilación

```bash
mkdir -p ~/ws_bebop/src
cd ~/ws_bebop/src
git clone --recursive https://github.com/tu_usuario/bebop_ros.git
cd ~/ws_bebop
colcon build
```
