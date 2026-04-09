# Respuestas :)

## Activity 1:

1. What happens if you send a POST to /products with price: -5? Why?
   R/ La respueta al hacerlo es que:
   {
   "message": [
   "price must be a positive number"
   ],
   "error": "Bad Request",
   "statusCode": 400
   }
   Dado a los servicios que se hicieron para porductos y sus caracteristicas

2. What is the role of ParseIntPipe in @Param('id', ParseIntPipe)?
   R/ Es para que no se haga una comparacion de int y str dado que la url es un str entonces convierte a numero lo que se le pase por primer parametro

3. What would happen without @IsNotEmpty() on name?
   R/ Pues que el nombre podria quedar vacio al hacer el post

4. Why does the service throw NotFoundException instead of returning null?
   R/ Es dado que se devuelve es el error por ello el mensaje de error NotFoundException en vez de null

5. What is the difference between @Get() and @Get(':id')?
   R/ Get() trae todos los de un objeto y Get(":id") tiene que pasar por url un parametro id por lo que se consigue solo de un objeto
## Activity 2

1. Q1 — Dead route diagnosis
   R/ Si `findAll()` no tuviera decorador de ruta, `GET /tasks` respondería **404 Not Found** (normalmente con `{"message":"Cannot GET /tasks","error":"Not Found","statusCode":404}`).
   NestJS solo registra como endpoints los métodos con decoradores como `@Get()`, `@Post()`, etc. Un método sin decorador existe en la clase, pero **no se mapea** al router.
   Para arreglarlo hay que agregar `@Get()` justo encima de `findAll()` dentro del controlador `tasks`.

2. Q2 — When `transform: true` is not enough
   R/ `transform: true` y `ParseIntPipe` se parecen, pero no son lo mismo.
   `transform: true` (en `ValidationPipe`) intenta convertir tipos según la firma del método (por ejemplo `id: number`), pero no hace una validación estricta de entero como tal.
   `ParseIntPipe` además de convertir, **valida inmediatamente** que el valor sea un entero válido y, si no lo es, responde 400 al instante.
   En resumen: `transform` hace conversión global; `ParseIntPipe` hace conversión + rechazo estricto en ese parámetro puntual.

3. Q3 — Silent strip vs hard rejection
   R/ Si quitas `forbidNonWhitelisted: true` y dejas solo `whitelist: true`, el request con `"password"` pasa con **201 Created**.
   El body de respuesta sería el usuario creado (algo como):
   `{"id":3,"name":"Maria","email":"m@m.com","age":20,"role":"student"}`
   La propiedad `password` se elimina silenciosamente antes de llegar al servicio por efecto de `whitelist: true`.
   Riesgo de seguridad: el cliente cree que envió/guardó algo sensible cuando no ocurrió; además oculta intentos maliciosos o errores de integración, porque no hay rechazo explícito de campos no permitidos.

4. Q4 — Mutation side-effect
   R/ Sí, si un consumidor modifica lo que recibe de `findAll()`, altera el estado interno del servicio.
   Motivo: `findAll()` retorna la misma referencia del arreglo (`this.products`) y los mismos objetos; no una copia.
   Para evitarlo, puedes retornar copias defensivas, por ejemplo:
   `return this.products.map((p) => ({ ...p }));`
   (y opcionalmente hacer lo mismo en `findOne`).

5. Q5 — The optional field trap
   R/ Con `{"price": -50}` la validación **falla** (400), porque el campo existe y entonces se ejecuta `@IsPositive()`.
   Con `{}` la validación **pasa**, porque `price` no viene en el payload y `@IsOptional()` salta las demás validaciones para ese campo.
   Regla exacta: `@IsOptional()` significa “si el valor es `undefined` o `null`, no valides este campo”. Si el campo viene con valor, se validan los demás decoradores.

6. Q6 — ID reuse after deletion
   R/ Con `nextId`, si borras la tarea `#1` y luego creas otra, la nueva obtiene `id = 4` (no se reutiliza `1`).
   Entonces `findOne(1)` no devolvería una tarea incorrecta: devolvería `NotFoundException`.
   Si usaras `this.tasks.length + 1`, sí se rompe:
   Secuencia: IDs iniciales `[1,2,3]` -> borras `1` (quedan 2 elementos) -> nuevo ID sería `3` -> duplicas el ID `3`.
   Eso causa colisiones y `findOne(3)` podría traer una de dos tareas con el mismo ID.

7. Q7 — Module forgotten
   R/
   a) El servidor normalmente **arranca** sin crash, porque no hay error de compilación por omitir un módulo en `imports`.
   b) `POST /users` respondería **404 Not Found**, porque las rutas de Users nunca se registraron en la aplicación.
   En términos de NestJS, esto no es compile-time; es un problema de configuración que se manifiesta en **runtime** al resolver rutas.

8. Q8 — Missing 201
   R/ En NestJS, un handler con `@Post()` devuelve por defecto **201 Created**.
   Por eso, no tener `@HttpCode(HttpStatus.CREATED)` no es incorrecto funcionalmente en ese caso: el resultado sería el mismo.
   Importa cuando quieres un código distinto al default (por contrato/API docs/compatibilidad de clientes), por ejemplo forzar 200 o 204.

9. Q9 — Service throws, not returns null
   R/ Si el servicio devolviera `null`, quedaría algo así:

   Service (`findOne`):
   ```ts
   findOne(id: number): Product | null {
     return this.products.find((p) => p.id === id) ?? null;
   }
   ```

   Controller (`findOne`):
   ```ts
   @Get(':id')
   findOne(@Param('id', ParseIntPipe) id: number) {
     const product = this.productsService.findOne(id);
     if (!product) {
       throw new NotFoundException(`Product #${id} not found`);
     }
     return product;
   }
   ```

   Para una base de código que crece, suele ser mejor que el servicio lance `NotFoundException` una sola vez (versión actual), porque evita repetir el mismo `if (!x)` en controlador, `update`, `remove`, etc., y mantiene el comportamiento consistente.


