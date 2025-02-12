### Diagrama Entidad-Relación (ERD):

El modelo incluye tres entidades principales: `Users`, `Requests` y `Logs`, con una relación de uno a muchos entre `Users` y `Requests`. A continuación, se detallan los atributos y relaciones.  

---

### **Entidad 1: Users**  
Representa los usuarios que interactúan con el sistema.  

**Atributos:**  
1. **id** (Clave primaria, INT): Identificador único de cada usuario.  
2. **phone** (VARCHAR 15, Único): Número telefónico del usuario, único en el sistema.  
3. **nickname** (VARCHAR 50, Único): Nombre de usuario o apodo único que sirve como identificador amigable.  
4. **email** (VARCHAR 100, Único): Dirección de correo electrónico única para cada usuario.  
5. **type_id** (VARCHAR 100): Tipo de usuario o identificador de rol.  
6. **remaining_quote** (INT): Cantidad de solicitudes disponibles para el usuario.  
7. **password** (VARCHAR 200): Contraseña cifrada del usuario para autenticación.  
8. **token** (VARCHAR 100): Token de autenticación o sesión.  
9. **created_at** (DATETIME): Fecha y hora de creación del registro.  
10. **updated_at** (DATETIME): Fecha y hora de la última actualización del registro.  

**Detalles:**  
- Los campos `phone`, `nickname` y `email` son únicos para evitar duplicados.  
- La `password` se almacena de forma segura, usando técnicas de hashing.  
- `remaining_quote` puede utilizarse para gestionar límites en las solicitudes.  

---

### **Entidad 2: Requests**  
Representa las solicitudes que hacen los usuarios al sistema.  

**Atributos:**  
1. **id** (Clave primaria, INT): Identificador único de cada solicitud.  
2. **user_id** (Clave foránea, INT): Referencia al `id` del usuario que realizó la solicitud (relación con `Users`).  
3. **prompt** (TEXT): Consulta enviada por el usuario.  
4. **answer** (TEXT): Respuesta generada para la solicitud.  
5. **model** (VARCHAR 50): Modelo utilizado para procesar la solicitud (por ejemplo, `llama3.2-vision:latest`).  
6. **created_at** (DATETIME): Fecha y hora en que se creó la solicitud.  
7. **updated_at** (DATETIME): Fecha y hora de la última actualización de la solicitud.  

**Detalles:**  
- `prompt` debe admitir entradas largas.  
- `answer` almacena la respuesta generada.  
- `user_id` debe existir en la tabla `Users`. Si un usuario se elimina, las solicitudes relacionadas también deben eliminarse.  

---

### **Entidad 3: Logs**  
Registra eventos e interacciones del sistema.  

**Atributos:**  
1. **id** (Clave primaria, INT): Identificador único del registro.  
2. **type** (VARCHAR 50): Tipo de evento registrado.  
3. **category** (VARCHAR 50): Categoría del evento.  
4. **prompt** (TEXT): Entrada o consulta relacionada con el evento.  
5. **created_at** (DATETIME): Fecha y hora en que se registró el evento.  
6. **updated_at** (DATETIME): Fecha y hora de la última actualización del registro.  

**Detalles:**  
- Puede almacenar información de auditoría, errores o actividad del sistema.  

---

### **Relaciones entre Entidades**  

1. **Relación:** `Users (1) → Requests (N)`  
   - **Tipo:** Uno a muchos.  
   - **Descripción:** Un usuario puede realizar múltiples solicitudes, pero cada solicitud pertenece únicamente a un usuario.  
   - **Política de Eliminación:** Si un usuario es eliminado, todas sus solicitudes también deben eliminarse.  

2. **Entidad `Logs`**  
   - No tiene una relación explícita con `Users` o `Requests` ,es un registro independiente del sistema.  

---

![diagrama](https://i.imgur.com/HOuyGIN_d.png?maxwidth=520&shape=thumb&fidelity=high)