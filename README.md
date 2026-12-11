# 🎮 Portafolio de Desarrollo y Diseño de Videojuegos en Unity

¡Hola! soy **José Ángel**, desarrollador y diseñador de videojuegos en formación, actualmente cursando el 2º año del **Grado Superior en Desarrollo de Aplicaciones Web**.  
He trabajado de forma **independiente en todos los proyectos**: programación, diseño de niveles, creación de assets, animaciones básicas, HUD, sonido y documentación.  

Mi enfoque principal es **Unity 2D**, **diseño de niveles** y **narrativa ambiental**, donde los escenarios cuentan la historia al jugador.

---

## 📂 Índice de proyectos

1. [Proyecto 1 – Echoes of Humanity (Vertical Slice 2D Sidescroller)](#proyecto-4---los-ecos-de-la-humanidad)
2. [Proyecto 2 - El Juego del Impostor](#proyecto-3---El-Juego-del-Impostor)
3. [Proyecto 3 – Your Last Breath (Sidescroller de zombies)](#proyecto-2---your-last-breath)  
4. [Proyecto 4 – Prototipo de IA Básica y Persecución](#proyecto-1---prototipo-de-ia-básica-y-persecución)

---

## Proyecto 1 (Proyecto Intermodular en Desarrollo) – Echoes of Humanity
**Proyecto en desarrollo, puede no representar el aspecto final**

<img width="1791" alt="image" src="https://github.com/user-attachments/assets/92ed1c25-a4ba-48d3-a992-45c1499a30d2" />
<img width="400" alt="image" src="https://github.com/user-attachments/assets/19a65fb6-47c8-400a-8c2c-cc1c387392d6" />
<img width="400" alt="{03CF9B2C-33F3-4BA8-BB62-01A1D150CE61}" src="https://github.com/user-attachments/assets/a1cc799d-a0bc-438a-951a-888014ab4e2e" />
<img width="400" alt="{B019E56F-0D78-46C1-BE53-F978A92986D0}" src="https://github.com/user-attachments/assets/96ae9d25-e75f-4af7-9a05-73fca9167359" />
<img width="400" alt="{EEA4F69B-4ED8-4D53-B5F1-01CFC4EABA1F}" src="https://github.com/user-attachments/assets/12694feb-1689-48ee-a265-b59c95b81596" />
<img width="400" alt="{D26FF2F1-A79C-4184-AD36-E502160DFFE1}" src="https://github.com/user-attachments/assets/6dd56724-e51c-4639-a5e4-9e6e4ee36cd9" />
<img width="400" alt="{33218E62-901A-41E0-AE2D-9FE4DC82F6A5}" src="https://github.com/user-attachments/assets/6c8f7588-4e28-4fa7-8867-69338437531a" />

**Tipo:** Plataformas ambiental 2D Sidescroller
**Rol:** Desarrollo completo (programación, diseño de niveles, assets, animaciones, HUD, triggers y efectos ambientales)  
**Tecnologías:** Unity 2D, C#, URP, Raycast, Tiled, Aseprite  

**Descripción:**  
Juego con enfoque en **ambientación, exploración y plataformeo**. Ecos de la humanidad es un juego de plataformas ambiental 2D sidescroller que transcurre en un remoto planeta nublado, con vastas playas donde gigantescas naves de transporte reposan en ruinas tras haber llevado a la mitad de la humanidad hacia su perdición, el jugador asume el papel de “Gran Enterrador” cuya misión es recuperar los ecos de la humanidad (Recuerdos y objetos cotidianos de la cultura humana). El objetivo es transmitir **opresión, tragedia, drama y misterio**.

**Características clave:**

- Triggers de daño y efectos ambientales  
- Elementos de HUD: salud, notificaciones, botones  
- Efecto Parallax para profundidad y atmósfera  
- Diseño de nivel enfocado en narrativa ambiental  
- Vertical Slice de 10–15 minutos jugables
- Efectos de PostProcesado y composición  

**Gameplay:** *[Ver video](https://youtu.be/qZRkuroxNKg?is=henUvbnAhLn9owYT)*  
**GDD:** “Los Ecos de la Humanidad – Vertical Slice” *([Enlace en Google Docs](https://docs.google.com/document/d/18R9TLyks1joYMlBXHM-8ynUdv5Eb7toh8SYlquyo0ow/edit?usp=sharing))*

---

## Proyecto 2 – El Juego del Impostor

<img width="400" alt="image" src="https://github.com/user-attachments/assets/dad8af99-5428-43af-89e2-6b8b163375b7" />
<img width="400" alt="1780598452615" src="https://github.com/user-attachments/assets/2b339c31-42ca-48a6-80d1-dc963ae08dad" />
<img width="400" alt="1780598452628" src="https://github.com/user-attachments/assets/b8289a28-dfd8-4598-9a60-a15e678e24f1" />
<img width="400" alt="1780598452642" src="https://github.com/user-attachments/assets/02f426e1-be1d-4130-970f-48c8ec775a40" />

**Tipo:** Social / Deducción / Party Game
**Rol:** Desarrollador Generalista (Programación, Diseño de Niveles, Arte 2D, Animación, UI/UX y Audio)  
**Tecnologías:** Unity, C#, Universal Render Pipeline (URP), Raycast, Aseprite  

**Descripción:**  
Descripción Juego social de deducción diseñado para dispositivos móviles, ambientado en una estética clásica de juego de mesa con iluminación cálida. Los jugadores inocentes reciben una palabra clave secreta y deben dar pistas abstractas para identificarse entre sí, mientras que los impostores deben camuflarse y adivinar la palabra sin ser descubiertos.

**Arquitectura de Software y Lógica de Juego**

El núcleo del juego se apoya en una arquitectura desacoplada gestionada por dos componentes principales y una Máquina de Estados Finitos (FSM) que controla el flujo de la partida.

1. Controladores Principales

- Imposter Game Manager: Centraliza la persistencia y la configuración inicial. Administra el banco de palabras (diseñado con términos de doble sentido para aumentar la dificultad), la lista de entidades de jugadores y los objetos visuales de las cartas. Automatiza el emparejamiento mediante identificadores unívocos asignados dinámicamente en tiempo de ejecución.

- Game Loop Manager: Dicta el progreso de la partida interactuando directamente con la FSM para segmentar las fases de juego y garantizar la sincronía de los datos.

2. Estructura de Datos (OOP)

- Clase Jugador (Abstracta): Almacena el estado interno del usuario (Nombre, ID correlativo, contador de votos acumulados y estado booleano de rol).

- Clase Carta (Abstracta): Controla el comportamiento visual en el escenario, vinculando su ID al jugador y gestionando los contenedores de texto dinámicos (TextMesh Pro).

Bucle de Juego (FSM)

Configuración:

Inicialización de variables de sesión, selección de número de participantes y distribución aleatoria de roles ocultos.

Inspección (Reveal Phase): Sistema de interacción individual donde cada jugador activa un panel emergente mediante clics independientes basados en Raycast para visualizar su rol de forma privada.

Fase de Pistas: Entrada de texto dinámica por turnos a través de inputs de UI. Los datos se inyectan en tiempo real en los componentes de texto de las cartas físicas, manteniéndolas visibles para la estrategia del impostor.

Votación y Resolución: Registro de votos mediante clics directos sobre los avatares. Un algoritmo de ordenación evalúa la lista de jugadores para determinar el usuario más votado y resolver la condición de victoria o derrota.

**Características clave:**

- Diseño Técnico UI/UX: botones y objetos interactuables  
- Dirección de arte técnica
- Programación orientada a objetos y objetos instanciables
- Arquitectura de sistemas

---

## Proyecto 3 – Your Last Breath (Sidescroller de zombies)
<img width="500" alt="image" src="https://github.com/user-attachments/assets/76d5fd9c-b997-42ac-b422-1654f4c5f5b3" />

**Gameplay:** [Ver video](https://youtu.be/kur3Hj57bBY?feature=shared)

**Tipo:** Sidescroller 2D de sigilo y combate  
**Rol:** Desarrollo completo (programación, IA de enemigos, diseño de niveles, HUD, assets)  
**Tecnologías:** Unity 2D, C#, URP, Raycast, Aseprite, Tilemaps  

**Descripción:**  
Juego ambientado en una ciudad en ruinas. El jugador debe avanzar usando sigilo o combate básico, con enemigos que patrullan de forma orgánica y sincronizada. Incluye sistema de escondites, HUD de salud y munición, y loot básico.

**Características clave:**

- Patrullaje aleatorio y orgánico  
- Sistema de detección y persecución de enemigos  
- Mecánicas de sigilo y escondites  
- HUD de salud y munición  
- Gestión de loot y objetos  
- Nivel diseñado con Tilemaps
 
---

## Proyecto 4 – Prototipo de IA Básica y Persecución
<img width="500" alt="image" src="https://github.com/user-attachments/assets/ae87468b-6ec3-4cdb-ba48-e07fcea5abcb" />

**Gameplay:** [Ver video](https://youtu.be/FiqMQlusgic)

**Tipo:** Prueba técnica Unity3D  
**Rol:** Desarrollo completo (programación, IA, nivel básico)  
**Tecnologías:** Unity 3D, C#, NavMesh, Raycast, FSM  

**Descripción:**  
Prototipo de IA donde un enemigo patrulla una ruta y persigue al jugador al ser detectado. Permite comprender conceptos de **Finite State Machine (FSM)** aplicados a videojuegos.

**Características clave:**

- Patrulla con NavMesh y ruta predefinida  
- Detección por Raycast  
- Persecución del jugador  
- Evasión de obstáculos
---

## 🛠️ Tecnologías y herramientas

- **Unity 2D y 3D**  
- **C# en Visual Studio Code**  
- **Aseprite** para sprites y assets  
- **Tiled** para diseño de niveles  
- **URP y Shaders básicos**  
- **GitHub Copilot** como apoyo en programación

---

## 📌 Aprendizajes clave

- Creación de HUD y sistemas básicos de UI  
- Programación modular y FSM  
- IA básica y comunicación entre enemigos  
- Optimización de detección con Raycast  
- Diseño de niveles con narrativa ambiental  
- Técnicas de game feel (coyote time, input buffer)  
- Integración de assets 2D y tilemaps  
- Gestión de workflow y organización de scripts

---
