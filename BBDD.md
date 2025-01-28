### Diagrama Entidad-Relación (ERD):

El modelo incluye dos entidades principales: `Users` y `Requests`, con una relación de uno a muchos. A continuación, se desarrollan en detalle los atributos y las relaciones.

---

#### **Entidad 1: Users**
Representa los usuarios que interactúan con el sistema.

**Atributos:**
1. **id** (Clave primaria): Identificador único de cada usuario.
2. **phone** (VARCHAR 15, Único): Número telefónico del usuario, único en el sistema.
3. **nickname** (VARCHAR 50, Único): Nombre de usuario o apodo único que sirve como identificador amigable.
4. **email** (VARCHAR 100, Único): Dirección de correo electrónico única para cada usuario.
5. **type_id** (VARCHAR 100): Tipo de usuario, usado para clasificar usuarios según sus privilegios.
6. **password** (VARCHAR 20): Contraseña cifrada del usuario para autenticación.
7. **created_at** (DATETIME): Fecha y hora de creación del registro.
8. **updated_at** (DATETIME): Fecha y hora de la última actualización del registro.

**Detalles:**
- **Único:** Los campos `phone`, `nickname` y `email` deben ser únicos para evitar duplicados.
- **Seguridad:** Las contraseñas se almacenan de forma segura, usando técnicas de hashing.

---

#### **Entidad 2: Requests**
Representa las solicitudes que hacen los usuarios al sistema.

**Atributos:**
1. **id** (Clave primaria): Identificador único de cada solicitud.
2. **user_id** (Clave foránea): Referencia al `id` del usuario que realizó la solicitud (relación con la entidad `Users`).
3. **prompt** (TEXT): Consulta enviada por el usuario.
4. **model** (VARCHAR 50): Modelo que se utiliza para procesar la solicitud (por ejemplo, `llama3.2-vision:latest`).
5. **created_at** (DATETIME): Fecha y hora en que se creó la solicitud.
6. **updated_at** (DATETIME): Fecha y hora de la última actualización de la solicitud.

**Detalles:**
- **Texto largo:** El campo `prompt` debe admitir entradas largas.
- **Referencias válidas:** `user_id` debe existir en la tabla `Users`. Si un usuario se elimina, las solicitudes relacionadas deben eliminarse también.

---

#### **Relación entre Entidades**

1. **Relación:** `Users (1)` → `Requests (N)`
   - **Tipo:** Uno a muchos.
   - **Descripción:** Un usuario puede realizar múltiples solicitudes, pero cada solicitud pertenece únicamente a un usuario.

2. **Restricción de Integridad:** La relación está definida por la clave foránea `Requests.user_id` que referencia a `Users.id`.

3. **Política de Eliminación:** Si un usuario es eliminado, todas las solicitudes asociadas también deben eliminarse para mantener la integridad referencial.

---

![diagrama](https://i.imgur.com/Fc9xub6.png)