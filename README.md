# TP 14 - Reservas con autenticación y sesiones

Continuación del TP 13 (Reservas de salas de estudio) con **Node.js, Express, EJS, MongoDB Atlas y Mongoose**. Se agregan registro, inicio y cierre de sesión, y protección de las escrituras en web y API. Las consultas (listado, búsqueda por estudiante, filtro por sala, orden, paginación y detalle) siguen **públicas**. Cualquier usuario autenticado puede escribir;.

## Instalación

```bash
npm ci
cp .env.example .env     # en Windows: copy .env.example .env
npm run check
node --env-file=.env src/index.js
```

Abrir http://localhost:3000

### Dependencias agregadas

| Paquete         | Versión |
| --------------- | ------- |
| bcryptjs        | 3.0.3   |
| express-session | 1.18.2  |
| connect-mongo   | 5.1.0   |

## Variables de entorno

`.env.example` (el `.env` real no se sube a Git):

```env
PORT=3000
NODE_ENV=development
MONGODB_URI=<uri-de-atlas>
SESSION_SECRET=
```

Generar `SESSION_SECRET` con el comando del apunte (paso 1) y guardarlo solo en `.env`. Debe mantenerse **igual entre reinicios** para que las sesiones vigentes sigan válidas.

## Base de datos y sesiones

| Dato                | Valor                                                                                       |
| ------------------- | ------------------------------------------------------------------------------------------- |
| Base                | `reservas_salas_u14` (la de la unidad 13 no se toca)                                        |
| Colecciones         | `reservas`, `usuarios`, `sesiones`                                                          |
| Almacén de sesiones | connect-mongo con el cliente ya conectado de Mongoose (sin MemoryStore ni segunda conexión) |
| Cookie              | `reservas.sid`, HttpOnly, SameSite Lax, 1 hora, `Secure` según `NODE_ENV`                   |

## Rutas

| Función                 | Web                                                                                  | API                                        |
| ----------------------- | ------------------------------------------------------------------------------------ | ------------------------------------------ |
| Registro                | GET y POST `/auth/registro`                                                          | POST `/api/auth/registro`                  |
| Login                   | GET y POST `/auth/login`                                                             | POST `/api/auth/login`                     |
| Estado de sesión        | Email y acciones en la navegación                                                    | GET `/api/auth/sesion`                     |
| Logout                  | POST `/auth/salir`                                                                   | POST `/api/auth/salir`                     |
| Consultas (públicas)    | GET `/reservas` con criterios                                                        | GET `/api/reservas/consulta` con criterios |
| Escrituras (protegidas) | POST de alta, edición, estado y eliminación, y los GET que muestran esos formularios | POST, PUT, PATCH y DELETE de reservas      |

### Códigos de respuesta

| Situación                                 | Web                                            | API                         |
| ----------------------------------------- | ---------------------------------------------- | --------------------------- |
| Registro correcto                         | Confirmación (sin iniciar sesión)              | 201, solo `id` y `email`    |
| Datos inválidos                           | 400                                            | 400                         |
| Email duplicado                           | Mensaje en el formulario                       | 409                         |
| Login correcto                            | 303                                            | 200 y cookie `reservas.sid` |
| Credenciales incorrectas (formato válido) | Mensaje genérico                               | 401                         |
| Sesión activa / inactiva                  | Email o enlaces de ingreso                     | 200 con usuario / 401       |
| Logout                                    | 303                                            | 204 sin cuerpo              |
| Escritura sin sesión                      | 303 a `/auth/login`, sin ejecutar la operación | 401 JSON                    |
| ID inválido / inexistente                 | 400 / 404 (igual que antes)                    | 400 / 404 (igual que antes) |

## Reglas de cuentas

- Email único, normalizado solo en minúsculas y sin espacios en los extremos.
- Contraseña: mínimo 12 caracteres y máximo 72 bytes.
- La contraseña se guarda como hash bcrypt en `claveHash`, oculto en consultas normales.
- Las respuestas solo devuelven `id` y `email`.

## Datos de prueba (ficticios)

Si la base está vacía: registrar una cuenta, iniciar sesión y crear por formulario dos reservas válidas. Se conserva una y la otra se usa para probar la eliminación.

| Dato                  | Valor                      |
| --------------------- | -------------------------- |
| Email                 | `estudiante@example.com`   |
| Clave                 | `Aula-14-clave-demo`       |
| ID reserva            | `6b19c3487cc0338c0e3010a6` |
| ID reserva desechable | `6b19daa7198b77cce644ebc7` |

## Matriz de comprobaciones

> Completar la columna **Observado** con lo que se obtuvo realmente. Sin cookies, hashes ni secretos.

### API (Postman, colección "TP 14", Authorization: No Auth)

| #   | Solicitud                                                 | Esperado                                        | Observado |
| --- | --------------------------------------------------------- | ----------------------------------------------- | --------- |
| 1   | POST `/api/auth/registro` con `{"email","clave"}` válidos | 201, `id` y `email`                             |           |
| 2   | Repetir el registro                                       | 409                                             |           |
| 3   | POST `/api/auth/login` con el mismo JSON                  | 200 y cookie `reservas.sid`                     |           |
| 4   | GET `/api/auth/sesion`                                    | 200, `id` y `email`, sin `clave` ni `claveHash` |           |
| 5   | Crear una reserva válida (con sesión)                     | 201 y ID guardado                               |           |
| 6   | Cambio permitido (PATCH) y verificación en la web         | 200; el cambio se ve en la web                  |           |
| 7   | POST `/api/auth/salir`                                    | 204 sin cuerpo                                  |           |
| 8   | GET `/api/auth/sesion`                                    | 401                                             |           |
| 9   | POST, PUT, PATCH y DELETE sin cookie                      | 401 en los cuatro                               |           |
| 10  | GET del registro tras los intentos anteriores             | 200, datos intactos                             |           |
| 11  | Login de nuevo; escritura con datos inválidos             | 400                                             |           |
| 12  | Escritura con ID válido inexistente                       | 404                                             |           |

### Navegador

| #   | Acción                                                                                       | Esperado                                      | Observado |
| --- | -------------------------------------------------------------------------------------------- | --------------------------------------------- | --------- |
| 1   | Registrar otra cuenta                                                                        | Confirmación, sin sesión iniciada             |           |
| 2   | Ingresar                                                                                     | Se ve el email y las acciones                 |           |
| 3   | Crear, editar, cambiar estado y eliminar (con confirmación) una reserva desechable           | Operaciones correctas; mismos datos en la API |           |
| 4   | Buscar, filtrar y paginar sin sesión                                                         | Funciona (consultas públicas)                 |           |
| 5   | Sin sesión, abrir cada formulario de escritura                                               | 303 a login                                   |           |
| 6   | Sin sesión, enviar cada POST desde Postman (x-www-form-urlencoded, sin seguir redirecciones) | 303 y sin modificación                        |           |
| 7   | Reiniciar Node con el mismo secreto y base                                                   | La sesión vigente sigue activa                |           |
| 8   | Cerrar sesión                                                                                | Sesión invalidada; las acciones desaparecen   |           |

## Preguntas de comprensión

**¿Qué se guarda en `usuarios` y en `sesiones`?**
En `usuarios` se guardan el email (único) y el hash bcrypt de la clave; nunca la clave en texto. En `sesiones` se guarda, por cada sesión, un identificador, su vencimiento y los datos de la sesión (el usuario público: `id` y `email`).

**¿Por qué no comparamos dos hashes nuevos?**
bcrypt agrega una sal aleatoria, así que hashear la misma clave dos veces da resultados distintos. Por eso se usa `bcrypt.compare`, que toma el hash guardado, extrae su sal y verifica si la clave ingresada coincide.

**¿Qué envía la cookie?**
Solo el identificador de la sesión (`reservas.sid`), firmado con `SESSION_SECRET`. Los datos del usuario quedan en el servidor, en MongoDB. El navegador la reenvía en cada solicitud.

**¿Por qué registrar no inicia sesión?**
Registrar solo crea la cuenta. Iniciar sesión es otra acción: comprueba credenciales y crea una sesión nueva (regenerando el identificador). Mantenerlas separadas hace que cada paso valide lo suyo.

**¿Qué se invalida al salir?**
Se destruye la sesión en el servidor (se elimina su documento de `sesiones`) y se borra la cookie. Aunque alguien conserve el identificador viejo, ya no sirve. La cuenta permanece para volver a ingresar.

**¿Por qué el navegador y Postman tienen estados diferentes?**
Cada cliente guarda su propia cookie. Iniciar sesión en Postman no entrega la cookie al navegador, ni al revés.

## Alcance

No incluye roles, permisos por propiedad, JWT, recuperación de contraseña, CSRF ni límite de intentos (unidad 15). Está pensado para el entorno local de aprendizaje.
