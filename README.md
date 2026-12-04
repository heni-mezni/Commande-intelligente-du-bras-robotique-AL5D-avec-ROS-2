<p align="center">
  <img src="https://img.shields.io/badge/ROS_2-Humble-0969da?style=for-the-badge" alt="ROS 2 Humble" />
  <img src="https://img.shields.io/badge/Kinect-v1-d1242f?style=for-the-badge" alt="Kinect v1" />
  <img src="https://img.shields.io/badge/Gazebo-Ignition-0969da?style=for-the-badge" alt="Gazebo Ignition" />
  <img src="https://img.shields.io/badge/MediaPipe-MLP-d1242f?style=for-the-badge" alt="MediaPipe MLP" />
</p>

# 🔷 Commande gestuelle du bras robotique AL5D avec ROS 2

Ce projet explore une interaction naturelle avec un bras robotique Lynxmotion AL5D : les gestes de l'utilisateur sont capturés par une Kinect v1, interprétés par vision par ordinateur et apprentissage supervisé, puis traduits en commandes ROS 2. Le bras est décrit et commandé dans une simulation Gazebo, avec visualisation sous RViz2.

<p align="center">
  <img width="400" height="320" alt="cc" src="https://github.com/user-attachments/assets/95079a09-2ae1-4a0b-a903-6e905dca2274" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/-%20-0969da?style=flat-square" width="45%" height="6" />
  <img src="https://img.shields.io/badge/-%20-d1242f?style=flat-square" width="45%" height="6" />
</p>

## 🔴 Fonctionnalités

- 🔷 Publication du flux RGB de la Kinect v1 dans ROS 2.
- 🔴 Détection de la main par MediaPipe et extraction de 21 repères 3D, soit 63 valeurs par observation.
- 🔷 Création d'un jeu de données de gestes et entraînement d'un classifieur MLP.
- 🔴 Reconnaissance de gestes en temps réel et publication de la classe prédite.
- 🔷 Calcul d'angles du coude et du poignet, ainsi que de la distance pouce-index.
- 🔴 Conversion de ces mesures en trajectoires articulaires pour le bras et la pince AL5D.
- 🔷 Modèle robotique URDF/Xacro, contrôleurs `ros2_control`, simulation Gazebo et visualisation RViz2.

## 🔷 Technologies

| Domaine | Outils |
| --- | --- |
| 🔷 Middleware robotique | ROS 2 Humble, `rclpy`, `colcon` |
| 🔴 Capteur et vision | Kinect v1, `libfreenect`, OpenCV, `cv_bridge`, MediaPipe |
| 🔷 Apprentissage | MLP (`scikit-learn`), `StandardScaler`, SMOTE |
| 🔴 Description du robot | URDF, Xacro, meshes |
| 🔷 Commande et simulation | `ros2_control`, Gazebo, `ros_gz_bridge` |
| 🔴 Visualisation | RViz2, OpenCV |

## 🔴 Environnement

L'environnement décrit dans le rapport est **Ubuntu 22.04** avec **ROS 2 Humble** et **Gazebo Ignition**. La partie perception avec le capteur physique requiert également une Kinect v1 compatible avec `libfreenect`. La simulation du bras peut être explorée indépendamment du capteur.

## 🔷 Paquets ROS 2

| Paquet | Rôle |
| --- | --- |
| 🔷 `kinect_publisher` | Publie les images RGB de la Kinect sur `/camera/rgb/image_raw`. |
| 🔴 `hand_publisher_test` | Détecte les repères de la main et publie `/hand_coordinates`. |
| 🔷 `fingers` | Enregistre les exemples, entraîne et évalue le modèle MLP. |
| 🔴 `mlp_predictor_test` | Prédit la classe du geste et publie `/mlp_prediction`. |
| 🔷 `gesture_angle_reactor` | Calcule et publie les angles et la distance pouce-index. |
| 🔴 `al5d_arm_ros2` | Décrit, simule et commande le bras AL5D et sa pince. |

## 🔴 Parcours du projet

Le parcours du projet suit cinq étapes successives, de la capture de l'image par la Kinect v1 à la commande du bras dans Gazebo, chacune produisant un résultat exploité par l'étape suivante.

<p align="center">
  <img width="800" alt="P1" src="https://github.com/user-attachments/assets/2f99158f-736a-43a3-9975-ca92f3b35a8a" />
</p>

Les images ci-dessous illustrent, étape par étape, les résultats obtenus tout au long du parcours du projet, de la capture initiale au mouvement du bras dans Gazebo.

<p align="center">
  <img width="380" height="330" alt="hand-publisher2" src="https://github.com/user-attachments/assets/2d737375-9118-4b34-af29-6e5eb25dd3b7" />
  <img width="380" height="330" alt="mlp1" src="https://github.com/user-attachments/assets/bb89f135-b45c-4b5e-be8a-0043d08dfa55" />
</p>

<p align="center">
  <img width="380" height="330" alt="mlp2" src="https://github.com/user-attachments/assets/ecf952e7-df63-4416-9788-072f91e9d69b" />
  <img width="380" height="330" alt="wrist" src="https://github.com/user-attachments/assets/457e09c3-d9d4-465e-9d9b-fd7c71d03a13" />
</p>

<p align="center">
  <img width="380" height="330" alt="gazebo" src="https://github.com/user-attachments/assets/48e42a17-a711-40c8-909e-7d33f99f7b8f" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/-%20-d1242f?style=flat-square" width="45%" height="6" />
  <img src="https://img.shields.io/badge/-%20-0969da?style=flat-square" width="45%" height="6" />
</p>
