# TALLER PRÁCTICO DE BASES DE DATOS RELACIONALES

## Material de estudio y soluciones

**Asignatura:** Bases de Datos Relacionales
**Sistema gestor:** MySQL 8
**Puntuación total:** 10 puntos
**Duración orientativa:** 120 minutos

---

# PARTE I. ENUNCIADOS DEL TALLER

## Tema 1. Modelo relacional y relaciones entre entidades

**Puntuación: 1,00 punto**

Una empresa necesita diseñar una base de datos para gestionar sus pedidos comerciales. Se dispone de las siguientes entidades y atributos:

* CLIENTE(id\_cliente, nombre, telefono, correo)
* EMPLEADO(id\_empleado, nombre, departamento)
* PEDIDO(id\_pedido, fecha, estado)
* PRODUCTO(id\_producto, nombre, precio, stock)
* CATEGORIA(id\_categoria, nombre)

Se conocen las siguientes reglas de negocio:

1. Cada pedido pertenece obligatoriamente a un único cliente. Un cliente puede realizar ninguno o muchos pedidos.
2. Cada pedido es gestionado obligatoriamente por un único empleado. Un empleado puede gestionar ninguno o muchos pedidos.
3. Cada pedido contiene uno o varios productos. Un producto puede aparecer en ninguno o muchos pedidos.
4. Cada producto pertenece obligatoriamente a una única categoría. Una categoría puede contener ninguno o muchos productos.

### 1.1. Matriz de relaciones (0,60 puntos)

Completa la siguiente matriz identificando las cuatro relaciones del modelo conceptual.

Para cada relación debes indicar:

* Las entidades relacionadas.
* El nombre de la relación en ambas direcciones.
* La cardinalidad de cada entidad.
* La participación de cada entidad.

| Entidades            | Relación A / B | Cardinalidad A | Participación A | Cardinalidad B | Participación B |
| ---------------------- | ----------------- | ---------------- | ------------------ | ---------------- | ------------------ |
| CLIENTE / PEDIDO     |                 |                |                  |                |                  |
| EMPLEADO / PEDIDO    |                 |                |                  |                |                  |
| PEDIDO / PRODUCTO    |                 |                |                  |                |                  |
| PRODUCTO / CATEGORIA |                 |                |                  |                |                  |

### 1.2. Relación muchos a muchos (0,40 puntos)

Identifica la relación muchos a muchos del modelo.

Indica cómo debe transformarse al modelo relacional, especificando:

* Nombre de la tabla intermedia.
* Atributos que debe contener.
* Clave primaria.
* Claves foráneas.

---

## Tema 2. Normalización: segunda y tercera forma normal

**Puntuación: 2,25 puntos**

Una aplicación comercial almacena información de pedidos y artículos en dos tablas originales. Ambas tablas se encuentran en primera forma normal (1FN), pero presentan problemas de normalización.

Debes resolver cada caso de forma independiente.

### 2.1. Eliminación de dependencia parcial: 2FN (1,20 puntos)

La tabla `<span>REGISTRO_PEDIDO_PRODUCTO</span>` contiene los siguientes atributos:

```
REGISTRO_PEDIDO_PRODUCTO(
    id_pedido,
    id_producto,
    fecha_pedido,
    id_cliente,
    cantidad,
    precio_unitario
)
```

Su clave primaria compuesta es:

```
(id_pedido, id_producto)
```

Se conocen las siguientes dependencias funcionales:

```
id_pedido -> fecha_pedido, id_cliente

(id_pedido, id_producto) -> cantidad, precio_unitario
```

La tabla `<span>CLIENTE(id_cliente, ...)</span>` ya existe en la base de datos.

Realiza las siguientes operaciones:

1. Propón la descomposición necesaria para alcanzar la segunda forma normal (2FN), indicando los atributos y claves de las nuevas tablas. (0,40 puntos).
2. Escribe las sentencias DDL necesarias para crear las nuevas tablas, incluyendo claves primarias y foráneas. (0,40 puntos).
3. Escribe las sentencias DML necesarias para migrar los datos desde la tabla original a las nuevas tablas. Finalmente, renombra la tabla original como `<span>REGISTRO_PEDIDO_PRODUCTO_ANTIGUO</span>`. (0,40 puntos).

### 2.2. Eliminación de dependencia transitiva: 3FN (1,05 puntos)

La tabla `<span>REGISTRO_CATALOGO</span>` almacena información de artículos y sus categorías:

```
REGISTRO_CATALOGO(
    id_articulo,
    nombre_articulo,
    id_categoria,
    nombre_categoria
)
```

Su clave primaria es:

```
id_articulo
```

Se conocen las siguientes dependencias funcionales:

```
id_articulo -> nombre_articulo, id_categoria

id_categoria -> nombre_categoria
```

Realiza las siguientes operaciones:

1. Propón la descomposición necesaria para alcanzar la tercera forma normal (3FN), indicando los atributos y claves de las nuevas tablas. (0,35 puntos).
2. Escribe las sentencias DDL necesarias para crear las nuevas tablas, incluyendo claves primarias y foráneas. (0,35 puntos).
3. Escribe las sentencias DML necesarias para migrar los datos desde la tabla original a las nuevas tablas. Finalmente, renombra la tabla original como `<span>REGISTRO_CATALOGO_ANTIGUO</span>`. (0,35 puntos).

---

## Tema 3. Consultas DQL y vistas

**Puntuación: 2,00 puntos**

Una empresa utiliza el siguiente modelo relacional para gestionar sus ventas:

```
CLIENTE(
    id_cliente,
    nombre,
    telefono,
    correo
)

EMPLEADO(
    id_empleado,
    nombre,
    departamento
)

PEDIDO(
    id_pedido,
    fecha,
    estado,
    id_cliente,
    id_empleado
)

PRODUCTO(
    id_producto,
    nombre,
    id_categoria,
    stock
)

CATEGORIA(
    id_categoria,
    nombre
)

DETALLE_PEDIDO(
    id_pedido,
    id_producto,
    cantidad,
    precio_unitario
)
```

Las claves primarias y foráneas están correctamente definidas.

### 3.1. Consulta de ventas por empleado (1,20 puntos)

Escribe una consulta SQL que muestre, para cada empleado:

* Nombre del empleado.
* Número de pedidos distintos gestionados.
* Número total de unidades vendidas.
* Importe total vendido, calculado como `<span>cantidad * precio_unitario</span>`.

La consulta debe cumplir las siguientes condiciones:

1. Solo se deben considerar pedidos con estado `<span>'ENTREGADO'</span>`.
2. Solo se deben considerar pedidos realizados durante el cuarto trimestre de 2026.
3. Solo deben aparecer empleados cuyo importe total vendido sea superior a 1.000 euros.
4. Los resultados deben ordenarse de mayor a menor importe vendido.

### 3.2. Creación y utilización de una vista (0,80 puntos)

Crea una vista denominada `<span>VISTA_VENTAS_PEDIDO</span>` que contenga:

* Identificador del pedido.
* Fecha del pedido.
* Identificador del cliente.
* Importe total del pedido.

Después, escribe una consulta que utilice la vista y la tabla `<span>CLIENTE</span>` para mostrar:

* Nombre del cliente.
* Teléfono.
* Fecha del pedido.
* Importe total.

La consulta debe mostrar únicamente los pedidos del cliente llamado `<span>'Ana Ruiz'</span>` cuyo importe total sea superior a 500 euros. Los resultados deben ordenarse por fecha descendente.

---

## Tema 4. Procedimientos almacenados y transacciones

**Puntuación: 2,00 puntos**

Una empresa necesita registrar las ventas de productos mediante un procedimiento almacenado.

Se dispone de las siguientes tablas:

```
PEDIDO(
    id_pedido,
    fecha,
    estado,
    id_cliente,
    id_empleado
)

PRODUCTO(
    id_producto,
    nombre,
    precio,
    stock
)

DETALLE_PEDIDO(
    id_pedido,
    id_producto,
    cantidad,
    precio_unitario
)
```

Todas las tablas utilizan el motor InnoDB y tienen correctamente definidas sus claves primarias y foráneas.

Se garantiza que los identificadores de pedido y producto recibidos existen.

### 4.1. Procedimiento de registro de ventas (1,75 puntos)

Crea un procedimiento almacenado denominado:

```
REGISTRAR_VENTA_PRODUCTO(
    IN p_id_pedido INT,
    IN p_id_producto INT,
    IN p_cantidad INT
)
```

El procedimiento debe realizar las siguientes operaciones:

1. Declarar variables para almacenar el precio actual y el stock disponible del producto.
2. Iniciar una transacción.
3. Comprobar que la cantidad solicitada es mayor que cero y que existe stock suficiente.
4. Si la validación es correcta:
   * Obtener el precio actual del producto.
   * Descontar del stock la cantidad vendida.
   * Insertar el detalle del pedido utilizando el precio obtenido.
   * Confirmar la transacción mediante `<span>COMMIT</span>`.
   * Mostrar un mensaje indicando que la operación se ha realizado correctamente.
5. Si la validación falla:
   * Deshacer la transacción mediante `<span>ROLLBACK</span>`.
   * Mostrar un mensaje indicando que la operación no se ha podido realizar.
6. Incorporar un manejador de errores SQL que ejecute `<span>ROLLBACK</span>` y muestre un mensaje de error cuando se produzca una excepción.

### 4.2. Ejecución del procedimiento (0,25 puntos)

Escribe la sentencia necesaria para registrar una venta de tres unidades del producto 20 en el pedido 101.

---

## Tema 5. Optimización de consultas e índices

**Puntuación: 1,25 puntos**

Una base de datos comercial contiene las siguientes tablas:

| Tabla           | Número aproximado de filas |
| ----------------- | ----------------------------- |
| PEDIDO          | 100.000                     |
| DETALLE\_PEDIDO | 800.000                     |
| PRODUCTO        | 20.000                      |
| CLIENTE         | 15.000                      |

Se dispone de los siguientes índices:

| Tabla           | Índices disponibles                                      |
| ----------------- | ----------------------------------------------------------- |
| PEDIDO          | PK(id\_pedido), idx\_pedido\_fecha(fecha)                 |
| DETALLE\_PEDIDO | PK(id\_pedido, id\_producto)                              |
| PRODUCTO        | PK(id\_producto), idx\_producto\_categoria(id\_categoria) |
| CLIENTE         | PK(id\_cliente)                                           |

La tabla `<span>CLIENTE</span>` también contiene el atributo `<span>ciudad</span>`.

Se utiliza actualmente la siguiente consulta:

```
SELECT
    p.id_pedido,
    p.fecha,
    c.nombre,
    pr.nombre
FROM PEDIDO p, CLIENTE c, DETALLE_PEDIDO dp, PRODUCTO pr
WHERE p.id_cliente = c.id_cliente
  AND p.id_pedido = dp.id_pedido
  AND dp.id_producto = pr.id_producto
  AND YEAR(p.fecha) = 2026
  AND pr.id_categoria = 3
  AND c.ciudad = 'Santander'
ORDER BY p.fecha DESC;
```

### 5.1. Reescritura de la consulta (0,75 puntos)

Reescribe la consulta aplicando las siguientes tres mejoras:

1. Sustituye la función `<span>YEAR()</span>` aplicada sobre `<span>p.fecha</span>` por un filtro de rango de fechas.
2. Utiliza sintaxis explícita `<span>INNER JOIN</span>` para expresar las relaciones entre tablas.
3. Sitúa los filtros correspondientes a categoría y ciudad en las condiciones `<span>ON</span>` de las uniones correspondientes.

### 5.2. Identificación de índices (0,50 puntos)

Responde a las siguientes cuestiones:

1. ¿Qué índices existentes podrían resultar útiles para ejecutar la consulta?
2. ¿Existe algún índice que permita filtrar directamente los clientes por ciudad?
3. ¿Qué índice adicional propondrías para mejorar ese filtrado?

---

## Tema 6. Usuarios, roles y privilegios

**Puntuación: 1,50 puntos**

Una empresa dispone de una base de datos denominada:

```
empresa_comercial
```

Se necesita crear un rol para el personal comercial. Este personal únicamente debe poder consultar la información de clientes, pedidos y productos.

### 6.1. Creación del rol (0,20 puntos)

Crea un rol denominado:

```
rol_comercial
```

### 6.2. Asignación de privilegios (0,40 puntos)

Concede al rol únicamente permisos `<span>SELECT</span>` sobre las siguientes tablas:

* CLIENTE
* PEDIDO
* PRODUCTO

Los permisos deben limitarse a la base de datos `<span>empresa_comercial</span>`.

### 6.3. Creación del usuario (0,20 puntos)

Crea el usuario:

```
'comercial01'@'localhost'
```

Utiliza una contraseña elegida por ti.

### 6.4. Asignación del rol (0,30 puntos)

Asigna el rol `<span>rol_comercial</span>` al usuario creado.

### 6.5. Activación del rol (0,40 puntos)

Configura el rol como rol predeterminado del usuario y muestra la sentencia necesaria para activarlo en la sesión actual.


