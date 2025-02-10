### Descripción del Proyecto: **imagIA**

**imagIA** será una aplicación móvil que integrará múltiples servicios relacionados con la inteligencia artificial (IA), permitiendo a los usuarios acceder a diversas funcionalidades desde sus dispositivos móviles. La solución se apoya en un servidor de IA alojado en el **IETI Cloud** del Institut Esteve Terradas, que actúa como núcleo del sistema. Este servidor, con la IA **Ollama**, procesará las solicitudes mediante una API en Node.js.

El proyecto consta de tres aplicaciones principales, que trabajan de manera conjunta para ofrecer una experiencia completa y robusta:

---

### **Componentes del Proyecto**

1. **App Android**  
   Una aplicación móvil desde la cual los usuarios podrán capturar imágenes y enviarlas al servidor para ser procesadas por la IA. La app estará diseñada para ser intuitiva y eficiente, optimizando el envío de datos al servidor. Esta aplicación contará con un TTS para leer la descripción de la imagen la cual se puede enviar con un doble "thad" (dos golpes detrás del móvil.

2. **App Desktop Flutter**  
   Una aplicación de escritorio desarrollada en Flutter para la administración y monitoreo del servidor. Los administradores podrán gestionar recursos, supervisar las operaciones de la IA y realizar tareas de mantenimiento directamente desde esta herramienta.

3. **NodeJS API Server**  
   Un servidor API desarrollado en Node.js que actuará como intermediario entre las aplicaciones y la IA. Este servidor tendrá dos funciones principales:
   - Redirigir las solicitudes hacia la IA en el servidor **Ollama**.
   - Gestionar la persistencia de datos en la base de datos.


---

### **Base de Datos**

La base de datos será un componente clave del sistema, responsable de almacenar y gestionar la información generada por las aplicaciones y el servidor. Esta incluirá detalles como:
- Usuarios y roles.
- Registros de solicitudes procesadas por la IA.
- Historial de imágenes y resultados obtenidos.

Para más información detallada sobre el diseño y la estructura de la base de datos, consulta la documentación oficial en:  
👉 **[[Esquema de Base de Datos](https://github.com/pablovr05/imagIA_server/wiki/BBDD)]**

---

### **Acceso a Cuotas de Usuario**  

Para conocer las cuotas de uso según el tipo de usuario, consulta la siguiente sección:  
👉 **[[Cuotas de Usuario](https://github.com/pablovr05/imagIA_server/wiki/Cuotas-de-Usuario)]**

---

### **Objetivo del Proyecto**

El propósito de **imagIA** es ofrecer una solución integrada que combine accesibilidad móvil y capacidad de procesamiento avanzada mediante IA. Los usuarios finales podrán beneficiarse de un sistema ágil y eficaz, mientras que los administradores tendrán herramientas completas para supervisar y mantener el sistema. 

