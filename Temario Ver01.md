# Objetivo: Desarrollar aplicaciones web desacopladas de alto rendimiento combinando patrones avanzados de React, APIs seguras en FastAPI, gráficos 3D con Babylon.js y experiencias inmersivas para Meta Quest. (Duración: 64 horas / 6 horas semanales).
- Unidad 1: Patrones Avanzados en React y TypeScript (6 hrs)
	• Migración de JavaScript a TypeScript estricto (interfaces, tipos y genéricos).
	• Patrones funcionales: Composición de componentes y creación de Custom Hooks reutilizables.
	• Optimización de renderizado (useMemo, useCallback, useRef) y gestión de estado global con Zustand.
 - Unidad 2: Arquitectura Backend y Seguridad con FastAPI (12 hrs)
	• Diseño de APIs RESTful con Python, validación de esquemas mediante Pydantic (POO) y documentación OpenAPI/Swagger.
	• Configuración de CORS y arquitectura en capas (Rutas, Servicios, Modelos).
	• Persistencia de datos asíncrona con ORM (SQLAlchemy con PostgreSQL/SQLite) y autenticación segura basada en JWT y roles.
- Unidad 3: Gráficos 3D en el Navegador con Babylon.js (12 hrs)
	• Fundamentos de WebGL y arquitectura de un motor 3D: Motor (Engine), Escena (Scene), cámaras, luces y materiales PBR.
	• Arquitectura Híbrida: Integración de clases POO de TypeScript (SceneManager, entidades 3D) dentro del ciclo de vida funcional de React (babylonjs-hook o Reactylon) y limpieza de memoria (disposal).
	• Importación de modelos 3D optimizados (.glb/.gltf), animaciones, físicas/colisiones e interacción bidireccional (Escena 3D \(\leftrightarrow \) Estado React \(\leftrightarrow \) FastAPI).
- Unidad 4: Computación Espacial y WebXR en Meta Quest (14 hrs)
	• El estándar WebXR: diferencias entre Realidad Virtual (immersive-vr) y Realidad Mixta con passthrough (immersive-ar).
	• Desarrollo y depuración mediante el emulador WebXR en navegador de escritorio.
	• Configuración de entornos seguros HTTPS en red local, soporte de controladores Touch, seguimiento de manos (hand tracking), teletransportación y pruebas físicas en visores Meta Quest.
- Unidad 5: Comunicación en Tiempo Real y Despliegue (20 hrs incl. Proyecto Final)
	• Implementación de WebSockets en FastAPI y React para sincronizar posiciones de avatares, eventos y salas multijugador en tiempo real.
	• Optimización de rendimiento gráfico (control de polígonos, texturas y FPS para dispositivos móviles/VR).
	• Contenerización básica con Docker, manejo de variables de entorno y despliegue en producción con certificados SSL activos (Vercel + Render/Railway).
