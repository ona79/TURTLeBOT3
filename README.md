# TurtleBot3 Waffle Pi — ROS 2 Jazzy (Distrobox)

Guide de référence et fiches de commandes validées pour installer, simuler, cartographier (SLAM) et piloter le **TurtleBot3 Waffle Pi** sous **ROS 2 Jazzy** via **Distrobox**.

> **Environnement cible :** PC sous **Ubuntu 26.04** avec une boîte **Distrobox Ubuntu 24.04** (le système hôte du PC n'est pas modifié).  
> Exécutez **un bloc de commandes à la fois** et respectez l'environnement indiqué (**PC**, **dans la boîte**, ou **sur le Raspberry**).

---

## Documentation incluse dans ce dépôt

| Fichier | Description |
| :--- | :--- |
| [TURTLEBOT3_QS_WAFFLE_Pi_VER2544_FR.pdf](./TURTLEBOT3_QS_WAFFLE_Pi_VER2544_FR.pdf) | Livre de documentation Quick Start TurtleBot3 Waffle Pi (version française, 48 pages) |
| [Guide_TurtleBot3_Commandes_valide.pdf](./Guide_TurtleBot3_Commandes_valide.pdf) | Mémo PDF des commandes validées (version imprimable) |

---

## Sommaire

- [1. Installation du PC](#1-installation-du-pc)
- [2. Simulation (sans robot)](#2-simulation-sans-robot)
- [3. Cartographie (SLAM)](#3-cartographie-slam)
- [4. Avec le robot : les 3 commandes de lancement](#4-avec-le-robot--les-3-commandes-de-lancement)

---

## 1. Installation du PC

### 1. Installer Distrobox (`PC`)

```bash
sudo apt update
sudo apt install -y podman distrobox
```

### 2. Créer la boîte (`PC`)

```bash
distrobox create --name ros-jazzy --image ubuntu:24.04 --home ~/ros-jazzy-box
```

### 3. Entrer dans la boîte (`PC`)

```bash
distrobox enter ros-jazzy
```

### 4. Ajouter le dépôt ROS (`dans la boîte`)

```bash
cd ~
sudo apt update && sudo apt install -y software-properties-common curl
sudo add-apt-repository -y universe
R=https://github.com/ros-infrastructure/ros-apt-source/releases
A=https://api.github.com/repos/ros-infrastructure/ros-apt-source
V=$(curl -s $A/releases/latest | grep -F tag_name | awk -F'"' '{print $4}')
curl -L -o /tmp/ros2-apt-source.deb \
  "$R/download/$V/ros2-apt-source_$V.noble_all.deb"
sudo dpkg -i /tmp/ros2-apt-source.deb
sudo apt update
```

### 5. Installer ROS 2, Gazebo, TurtleBot3 et SLAM (`dans la boîte`)

```bash
sudo apt upgrade -y
sudo apt install -y ros-jazzy-desktop ros-jazzy-ros-gz \
  "ros-jazzy-turtlebot3*" ros-jazzy-cartographer \
  ros-jazzy-cartographer-ros ros-jazzy-navigation2 \
  ros-jazzy-nav2-bringup
```

### 6. Configurer l'environnement (`dans la boîte`)

```bash
echo "source /opt/ros/jazzy/setup.bash" >> ~/.bashrc
echo "export ROS_DOMAIN_ID=30" >> ~/.bashrc
echo "export TURTLEBOT3_MODEL=waffle_pi" >> ~/.bashrc
echo "export LDS_MODEL=LDS-01" >> ~/.bashrc
source ~/.bashrc
```

---

## 2. Simulation (sans robot)

### 7. Lancer Gazebo (`terminal 1`)

```bash
distrobox enter ros-jazzy
ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py
```

### 8. Piloter au clavier (`terminal 2`)

```bash
distrobox enter ros-jazzy
ros2 run turtlebot3_teleop teleop_keyboard
```

---

## 3. Cartographie (SLAM)

### 9. SLAM en simulation (`terminal 3`)

```bash
distrobox enter ros-jazzy
ros2 launch turtlebot3_cartographer cartographer.launch.py use_sim_time:=True
```

### 10. SLAM avec le robot (`terminal 3`)

```bash
distrobox enter ros-jazzy
ros2 launch turtlebot3_cartographer cartographer.launch.py
```

### 11. Sauvegarder la carte (`terminal 4`)

```bash
distrobox enter ros-jazzy
ros2 run nav2_map_server map_saver_cli -f ~/ma_carte
```

---

## 4. Avec le robot : les 3 commandes de lancement

### 12. Se connecter au robot (`terminal 1`)

> Remplacez `IP_DU_ROBOT` par l'adresse IP du robot (`ras_pi_3` = nom d'utilisateur du Raspberry Pi).

```bash
ssh ras_pi_3@IP_DU_ROBOT
```

### 13. Démarrer le robot (`même terminal, sur le Raspberry`)

```bash
ros2 launch turtlebot3_bringup robot.launch.py
```

### 14. Piloter (`terminal 2`)

```bash
distrobox enter ros-jazzy
ros2 run turtlebot3_teleop teleop_keyboard
```
