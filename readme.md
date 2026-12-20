# SIMPLE FPS GAME

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](https://github.com/the-shop/mitnc/blob/main/LICENSE)

WEBGL 3D FPS Game built with Three.js. Test your reflexes against a challenging boss in this simple yet engaging shooter!

## 🌟 Project Highlights

* **Dynamic Gameplay**: Engage in a fast-paced shooting experience against a moving and attacking boss.
* **3D Graphics**: Built with Three.js, showcasing 3D object manipulation, lighting, and shadow effects.
* **Interactive UI**: Real-time display of current score, highest score, and boss HP to keep track of your progress.
* **Collision Detection**: Implements raycasting for precise bullet collision with the environment and enemies.
* **Particle System**: Bullets are managed as particles with lifespans and collision checks.
* **Persistent High Score**: Your best score is saved locally, challenging you to beat your previous records.

## 🎮 How to Play

* **Aim**: Move your mouse to aim.
* **Shoot**: Click the left mouse button to fire bullets at the boss.
* **Restart**: Press the "R" key to restart the game after winning or at any time.
* **Pause/Unpause**: The game pauses when the mouse pointer is not locked to the game window. Click on the game to lock the pointer and resume.

## ✨ Features

* **Player Mechanics**:
    * First-person perspective camera.
    * Gun model attached to the camera.
    * Ability to shoot bullets towards the aim sprite.
* **Boss Enemy**:
    * A cube-shaped boss that moves and rotates.
    * The boss has health points (HP) which decrease upon being hit.
    * The boss can shoot its own bullets towards the player's area.
* **Scoring System**:
    * Gain points for hitting the boss and destroying boss bullets.
    * Receive a large point bonus for defeating the boss.
    * Current score and highest score are displayed on the UI.
    * Highest score is saved using browser localStorage.
* **Game State**:
    * "You Win!" message displayed upon defeating the boss.
    * Option to restart the game.
* **Collision & Physics**:
    * Bullets are removed upon hitting walls or the boss.
    * Player bullets can destroy boss bullets.
    * Raycasting is used for bullet collision detection.
* **Graphics & Rendering**:
    * Utilizes Three.js for 3D rendering in WebGL.
    * Objects like the boss and gun use `MeshPhysicalMaterial` for appearance.
    * Includes lighting (AmbientLight, DirectionalLight, PointLight).
    * Shadow mapping is enabled for more realistic visuals.
    * Walls are created using `PlaneGeometry` to define the game area.

## 🛠️ Technologies Used

* HTML5
* CSS3
* JavaScript
* **Three.js**: A cross-browser JavaScript library/API used to create and display animated 3D computer graphics in a web browser using WebGL.
* **jQuery**: For DOM manipulation and event handling.
* **WebGL**: For rendering interactive 2D and 3D graphics.

## 🚀 Getting Started

1.  Clone or download the repository.
2.  Open the `index.html` file in your web browser.
3.  Click on the game screen to lock the mouse pointer and start playing!
