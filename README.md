# Commande gestuelle du bras robotique AL5D avec ROS 2
Ce projet explore une interaction naturelle avec un bras robotique Lynxmotion AL5D : les gestes de l'utilisateur sont capturés par une Kinect v1, interprétés par vision par ordinateur et apprentissage supervisé, puis traduits en commandes ROS 2. Le bras est décrit et commandé dans une simulation Gazebo, avec visualisation sous RViz2.<img width="788" height="632" alt="cc" src="https://github.com/user-attachments/assets/95079a09-2ae1-4a0b-a903-6e905dca2274" />

## Fonctionnalités
- Publication du flux RGB de la Kinect v1 dans ROS 2.
- Détection de la main par MediaPipe et extraction de 21 repères 3D, soit 63 valeurs par observation.
- Création d'un jeu de données de gestes et entraînement d'un classifieur MLP.
- Reconnaissance de gestes en temps réel et publication de la classe prédite.
- Calcul d'angles du coude et du poignet, ainsi que de la distance pouce-index.
- Conversion de ces mesures en trajectoires articulaires pour le bras et la pince AL5D.
- Modèle robotique URDF/Xacro, contrôleurs `ros2_control`, simulation Gazebo et visualisation RViz2.

## Technologies

| Domaine | Outils |
| --- | --- |
| Middleware robotique | ROS 2 Humble, `rclpy`, `colcon` |
| Capteur et vision | Kinect v1, `libfreenect`, OpenCV, `cv_bridge`, MediaPipe |
| Apprentissage | MLP (`scikit-learn`), `StandardScaler`, SMOTE |
| Description du robot | URDF, Xacro, meshes |
| Commande et simulation | `ros2_control`, Gazebo, `ros_gz_bridge` |
| Visualisation | RViz2, OpenCV |
