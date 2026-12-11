# PROGRAMACIÓN WEB AVANZADA
- **UNIDAD 1:** Topología de Red Local, Seguridad SSL y Backend con FastAPI
  - 1.1. Infraestructura de Intranet para Entornos Inmersivos:
    - Topología de red local de baja latencia para visores autónomos (standalone) y clientes web: bandas de frecuencia (5 GHz / 6 GHz), reserva DHCP por dirección MAC, desactivación de aislamiento de clientes (AP Isolation) y operación en redes sin acceso a internet (air-gapped).
  - 1.2. Desarrollo de Servicios Backend con Python y FastAPI:
    - Arquitectura ASGI, enrutamiento REST, parámetros de ruta/consulta, inyección de dependencias y deserialización/validación automática de esquemas JSON mediante Pydantic (BaseModel).
    - Implementación de Middlewares HTTP en FastAPI para registro de peticiones, control de cabeceras CORS e inyección automática de herramientas de diagnóstico (como Eruda) en vistas web 2D ejecutadas dentro de navegadores de visores inmersivos.
  - 1.3. Cifrado Local y Certificados SSL/SAN:
	  - Generación de Autoridades Certificadoras locales (CA) y certificados autofirmados con extensión SAN (Subject Alternative Name) vinculados a la IP local del servidor para habilitar contextos seguros (https://) exigidos por la API WebXR.
    - 
- **UNIDAD 2:** Persistencia Relacional y Comunicación Bidireccional
  - 2.1. Persistencia de Datos con SQLite y ORM:
    - Modelado relacional ligero embebido en archivo local (SQLite) con SQLAlchemy / SQLModel para almacenar perfiles de usuario, métricas de sesión y estados serializados de escenas 3D sin dependencias de red externa.
  - 2.2. Comunicación en Tiempo Real mediante WebSockets:
    - Protocolo WebSocket sobre conexiones seguras (wss://), gestión del ciclo de vida de conexiones concurrentes, salas de sesión (rooms), difusión selectiva (broadcasting) y serialización de mensajes de baja latencia.

- **UNIDAD 3:** Gráficos 3D en la Web, Auditoría de Activos y Serialización de Escena
  - 3.1. Fundamentos de Renderizado 3D con Babylon.js:
    - Grafo de escena, cámaras, sistemas de iluminación, materiales PBR (Physically Based Rendering), mallas primitivas, transformaciones espaciales (posición, rotación, cuaterniones y escala) y bucles de renderizado.
  - 3.2. Importación, Auditoría y Optimización de Activos 3D:
    - Carga asíncrona de modelos .glTF / .glb.
    - Auditoría y validación técnica previa a la integración: verificación de escala real en metros, origen de coordenadas, jerarquía de nodos, conteo poligonal y compresión de texturas para rendimiento óptimo en hardware móvil/XR.
  - 3.3. Serialización y Deserialización del Estado de la Escena:
    - Extracción completa del grafo de escena mediante SceneSerializer (formato .babylon / JSON) y serialización selectiva de transformaciones espaciales (Vector3, Quaternion, estados de nodos interactivos) para su transmisión por red.
    - Flujo completo de persistencia Full-Stack: serialización en el cliente, envío mediante Fetch API (POST) o WebSockets hacia FastAPI, validación con Pydantic, almacenamiento en SQLite y reconstrucción (deserialización) dinámica de la escena al reconectar clientes.

- **UNIDAD 4:** Realidad Extendida (WebXR) y Entornos Colaborativos Multiusuario
  - 4.1. Arquitectura de Sesiones Inmersivas con WebXR
    - Detección de capacidades del dispositivo (navigator.xr), transición de vista 2D a sesión inmersiva (immersive-vr / immersive-ar), espacios de referencia (reference spaces) y gestión de memoria (disposal de recursos gráficos) al salir de la sesión o desmontar vistas en React.
  - 4.2. Interacción Espacial y Telemetría Remota:
    -  Captura de entrada de controladores espaciales (WebXR Input Sources), detección de agarre (grab), selección mediante rayos (raycasting), locomoción (teletransportación y movimiento continuo) e implementación de canales de telemetría remota por WebSocket para depurar eventos y errores cuando el visor opera en modo inmersivo completo.
  - 4.3. Sincronización Concurrente y Presencia Compartida en Tiempo Real:
    - Diseño de entornos colaborativos multiusuario en red local: sincronización de avatares (cabeza y manos), replicación de transformaciones de objetos compartidos mediante paquetes JSON optimizados, resolución básica de conflictos de propiedad de objetos y mantenimiento de estado coherente entre múltiples visores conectados simultáneamente.
  

         
   

    
    
    
 


