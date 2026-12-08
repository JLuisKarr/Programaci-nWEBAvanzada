# Objetivo: Desarrollar aplicaciones web desacopladas de alto rendimiento combinando patrones avanzados de React, APIs seguras en FastAPI, gráficos 3D con Babylon.js y experiencias inmersivas para Meta Quest. (Duración: 64 horas / 6 horas semanales).<br>
- **Unidad 1: Patrones Avanzados en React y TypeScript (6 hrs)**<br>
	• Migración de JavaScript a TypeScript estricto (interfaces, tipos y genéricos).<br>
	• Patrones funcionales: Composición de componentes y creación de Custom Hooks reutilizables.<br>
	• Optimización de renderizado (useMemo, useCallback, useRef) y gestión de estado global con Zustand.<br><br>
 - **Unidad 2: Arquitectura Backend y Seguridad con FastAPI (12 hrs)**<br>
	• Diseño de APIs RESTful con Python, validación de esquemas mediante Pydantic (POO) y documentación OpenAPI/Swagger.<br>
	• Configuración de CORS y arquitectura en capas (Rutas, Servicios, Modelos).<br>
	• Persistencia de datos asíncrona con ORM (SQLAlchemy con PostgreSQL/SQLite) y autenticación segura basada en JWT y roles.<br><br>
- **Unidad 3: Gráficos 3D en el Navegador con Babylon.js (12 hrs)**<br>
	• Fundamentos de WebGL y arquitectura de un motor 3D: Motor (Engine), Escena (Scene), cámaras, luces y materiales PBR.<br>
	• Arquitectura Híbrida: Integración de clases POO de TypeScript (SceneManager, entidades 3D) dentro del ciclo de vida funcional de React (babylonjs-hook o Reactylon) y limpieza de memoria (disposal).<br>
	• Importación de modelos 3D optimizados (.glb/.gltf), animaciones, físicas/colisiones e interacción bidireccional (Escena 3D \(\leftrightarrow \) Estado React \(\leftrightarrow \) FastAPI).<br><br>
- **Unidad 4: Computación Espacial y WebXR en Meta Quest (14 hrs)**<br>
	• El estándar WebXR: diferencias entre Realidad Virtual (immersive-vr) y Realidad Mixta con passthrough (immersive-ar).<br>
	• Desarrollo y depuración mediante el emulador WebXR en navegador de escritorio.<br>
	• Configuración de entornos seguros HTTPS en red local, soporte de controladores Touch, seguimiento de manos (hand tracking), teletransportación y pruebas físicas en visores Meta Quest.<br><br>
- **Unidad 5: Comunicación en Tiempo Real y Despliegue (20 hrs incl. Proyecto Final)**<br>
	• Implementación de WebSockets en FastAPI y React para sincronizar posiciones de avatares, eventos y salas multijugador en tiempo real.<br>
	• Optimización de rendimiento gráfico (control de polígonos, texturas y FPS para dispositivos móviles/VR).<br>
	• Contenerización básica con Docker, manejo de variables de entorno y despliegue en producción con certificados SSL activos (Vercel + Render/Railway).<br><br>
