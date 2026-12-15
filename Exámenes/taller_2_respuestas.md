# PARTE II. SOLUCIONES RAZONADAS

## Solución del tema 1. Modelo relacional

### 1.1. Matriz de relaciones

Una posible solución es:

| Entidades            | Relación A / B              | Cardinalidad A | Participación A | Cardinalidad B | Participación B |
| ---------------------- | ------------------------------ | ---------------- | ------------------ | ---------------- | ------------------ |
| CLIENTE / PEDIDO     | realiza / pertenece a        | 1:N            | Parcial          | 1:1            | Total            |
| EMPLEADO / PEDIDO    | gestiona / es gestionado por | 1:N            | Parcial          | 1:1            | Total            |
| PEDIDO / PRODUCTO    | contiene / aparece en        | N:M            | Total            | N:M            | Parcial          |
| PRODUCTO / CATEGORIA | pertenece a / contiene       | N:1            | Total            | 1:N            | Parcial          |

**Interpretación:**

* CLIENTE: un cliente puede no tener pedidos o tener varios. Su participación es parcial.
* PEDIDO respecto a CLIENTE: cada pedido debe pertenecer a un cliente. Su participación es total.
* EMPLEADO: un empleado puede no gestionar pedidos o gestionar varios. Su participación es parcial.
* PEDIDO respecto a EMPLEADO: cada pedido debe tener un empleado responsable. Su participación es total.
* PEDIDO respecto a PRODUCTO: cada pedido debe contener al menos un producto. Su participación es total.
* PRODUCTO respecto a PEDIDO: un producto puede no aparecer todavía en ningún pedido. Su participación es parcial.
* PRODUCTO respecto a CATEGORIA: cada producto pertenece obligatoriamente a una categoría. Su participación es total.
* CATEGORIA: una categoría puede no tener productos o contener varios. Su participación es parcial.

La cardinalidad y la participación describen propiedades distintas. La cardinalidad indica cuántas instancias pueden relacionarse; la participación indica si la relación es obligatoria o no.

### 1.2. Relación muchos a muchos

La relación `<span>PEDIDO</span>`–`<span>PRODUCTO</span>` es de tipo N:M.

Debe transformarse en una tabla intermedia:

```
DETALLE_PEDIDO(
    id_pedido,
    id_producto
)
```

En el modelo utilizado por el taller, esta tabla incorpora además los atributos propios de la relación:

```
DETALLE_PEDIDO(
    id_pedido,
    id_producto,
    cantidad,
    precio_unitario
)
```

Claves:

* PK: `<span>(id_pedido, id_producto)</span>`.
* FK `<span>id_pedido</span>` referencia a `<span>PEDIDO(id_pedido)</span>`.
* FK `<span>id_producto</span>` referencia a `<span>PRODUCTO(id_producto)</span>`.

La clave primaria compuesta impide registrar dos veces el mismo producto dentro del mismo pedido. Si el negocio necesitara permitir varias líneas del mismo producto, sería necesario incorporar un identificador de línea o un número de línea a la clave.

---

## Solución del tema 2. Normalización

### 2.1. Segunda forma normal

**Análisis**

La tabla original tiene una clave primaria compuesta:

```
(id_pedido, id_producto)
```

Sin embargo, existen atributos que dependen solamente de una parte de esa clave:

```
id_pedido -> fecha_pedido, id_cliente
```

Esto constituye una dependencia funcional parcial.

Para alcanzar 2FN, los atributos que dependen exclusivamente de `<span>id_pedido</span>` deben trasladarse a una tabla independiente.

**Descomposición**

```
PEDIDO(
    id_pedido PK,
    fecha_pedido,
    id_cliente FK
)

DETALLE_PEDIDO(
    id_pedido PK, FK,
    id_producto PK,
    cantidad,
    precio_unitario
)
```

**DDL**

```
CREATE TABLE PEDIDO (
    id_pedido INT PRIMARY KEY,
    fecha_pedido DATE NOT NULL,
    id_cliente INT NOT NULL,

    CONSTRAINT fk_pedido_cliente
        FOREIGN KEY (id_cliente)
        REFERENCES CLIENTE(id_cliente)
) ENGINE=InnoDB;
```

```
CREATE TABLE DETALLE_PEDIDO (
    id_pedido INT NOT NULL,
    id_producto INT NOT NULL,
    cantidad INT NOT NULL,
    precio_unitario DECIMAL(10,2) NOT NULL,

    PRIMARY KEY (id_pedido, id_producto),

    CONSTRAINT fk_detalle_pedido
        FOREIGN KEY (id_pedido)
        REFERENCES PEDIDO(id_pedido)
) ENGINE=InnoDB;
```

No se crea una clave foránea hacia PRODUCTO porque el enunciado no garantiza que exista una tabla `<span>PRODUCTO</span>` con esa estructura en este ejercicio.

**Migración de datos**

Primero se insertan los pedidos:

```
INSERT INTO PEDIDO (
    id_pedido,
    fecha_pedido,
    id_cliente
)
SELECT DISTINCT
    id_pedido,
    fecha_pedido,
    id_cliente
FROM REGISTRO_PEDIDO_PRODUCTO;
```

Después se insertan sus detalles:

```
INSERT INTO DETALLE_PEDIDO (
    id_pedido,
    id_producto,
    cantidad,
    precio_unitario
)
SELECT
    id_pedido,
    id_producto,
    cantidad,
    precio_unitario
FROM REGISTRO_PEDIDO_PRODUCTO;
```

Finalmente se renombra la tabla original:

```
ALTER TABLE REGISTRO_PEDIDO_PRODUCTO
RENAME TO REGISTRO_PEDIDO_PRODUCTO_ANTIGUO;
```

**Por qué se realiza en este orden:** primero se insertan los pedidos porque los detalles dependen de ellos mediante una clave foránea. La tabla original se conserva hasta que termina la migración.

En un sistema real, la migración debería ejecutarse con un procedimiento de despliegue controlado, comprobaciones de integridad y una estrategia de recuperación.

### 2.2. Tercera forma normal

**Análisis**

La tabla tiene una clave primaria simple:

```
id_articulo
```

Se conocen estas dependencias:

```
id_articulo -> nombre_articulo, id_categoria

id_categoria -> nombre_categoria
```

Por tanto, el nombre de la categoría depende de `<span>id_articulo</span>` a través de `<span>id_categoria</span>`.

Existe una dependencia transitiva:

```
id_articulo -> id_categoria -> nombre_categoria
```

Para alcanzar 3FN, los datos de las categorías deben trasladarse a una tabla independiente.

**Descomposición**

```
CATEGORIA(
    id_categoria PK,
    nombre_categoria
)

ARTICULO(
    id_articulo PK,
    nombre_articulo,
    id_categoria FK
)
```

**DDL**

```
CREATE TABLE CATEGORIA (
    id_categoria INT PRIMARY KEY,
    nombre_categoria VARCHAR(100) NOT NULL
) ENGINE=InnoDB;
```

```
CREATE TABLE ARTICULO (
    id_articulo INT PRIMARY KEY,
    nombre_articulo VARCHAR(150) NOT NULL,
    id_categoria INT NOT NULL,

    CONSTRAINT fk_articulo_categoria
        FOREIGN KEY (id_categoria)
        REFERENCES CATEGORIA(id_categoria)
) ENGINE=InnoDB;
```

**Migración de datos**

Primero se insertan las categorías:

```
INSERT INTO CATEGORIA (
    id_categoria,
    nombre_categoria
)
SELECT DISTINCT
    id_categoria,
    nombre_categoria
FROM REGISTRO_CATALOGO;
```

Después se insertan los artículos:

```
INSERT INTO ARTICULO (
    id_articulo,
    nombre_articulo,
    id_categoria
)
SELECT
    id_articulo,
    nombre_articulo,
    id_categoria
FROM REGISTRO_CATALOGO;
```

Finalmente se renombra la tabla original:

```
ALTER TABLE REGISTRO_CATALOGO
RENAME TO REGISTRO_CATALOGO_ANTIGUO;
```

**Diferencia entre los dos ejercicios**

* En 2FN se elimina una dependencia parcial respecto a una clave compuesta.
* En 3FN se elimina una dependencia transitiva entre atributos no clave.

La segunda tabla ya estaba en 2FN porque su clave primaria estaba formada por un único atributo. El problema que se debía resolver era la dependencia transitiva.

---

## Solución del tema 3. Consultas DQL y vistas

### 3.1. Consulta de ventas por empleado

```
SELECT
    e.nombre AS empleado,
    COUNT(DISTINCT p.id_pedido) AS numero_pedidos,
    SUM(dp.cantidad) AS unidades_vendidas,
    SUM(dp.cantidad * dp.precio_unitario) AS importe_total
FROM EMPLEADO e
INNER JOIN PEDIDO p
    ON e.id_empleado = p.id_empleado
INNER JOIN DETALLE_PEDIDO dp
    ON p.id_pedido = dp.id_pedido
WHERE p.estado = 'ENTREGADO'
  AND p.fecha >= '2026-10-01'
  AND p.fecha < '2027-01-01'
GROUP BY
    e.id_empleado,
    e.nombre
HAVING SUM(dp.cantidad * dp.precio_unitario) > 1000
ORDER BY importe_total DESC;
```

**Explicación**

* `<span>INNER JOIN</span>` relaciona empleados, pedidos y detalles.
* `<span>WHERE</span>` filtra los pedidos entregados y limita el periodo temporal.
* Se utiliza un intervalo semiabierto para incluir todo el cuarto trimestre, incluso si `<span>fecha</span>` fuera de tipo `<span>DATETIME</span>`.
* `<span>COUNT(DISTINCT p.id_pedido)</span>` evita contar un pedido varias veces porque puede contener varios productos.
* `<span>SUM(dp.cantidad)</span>` calcula el número de unidades vendidas.
* `<span>SUM(dp.cantidad * dp.precio_unitario)</span>` calcula el importe total.
* `<span>GROUP BY</span>` agrupa los resultados por empleado.
* `<span>HAVING</span>` filtra los grupos cuyo importe total no supera 1.000 euros.
* `<span>ORDER BY</span>` ordena los empleados por importe descendente.

**Diferencia importante:**

`<span>WHERE</span>` filtra filas antes de agrupar. `<span>HAVING</span>` filtra los grupos después de aplicar las funciones de agregación.

### 3.2. Creación y utilización de una vista

**Creación de la vista**

```
CREATE VIEW VISTA_VENTAS_PEDIDO AS
SELECT
    p.id_pedido,
    p.fecha,
    p.id_cliente,
    SUM(dp.cantidad * dp.precio_unitario) AS importe_total
FROM PEDIDO p
INNER JOIN DETALLE_PEDIDO dp
    ON p.id_pedido = dp.id_pedido
GROUP BY
    p.id_pedido,
    p.fecha,
    p.id_cliente;
```

La vista presenta una fila por pedido con su importe total calculado a partir de sus detalles.

**Consulta sobre la vista**

```
SELECT
    c.nombre,
    c.telefono,
    v.fecha,
    v.importe_total
FROM VISTA_VENTAS_PEDIDO v
INNER JOIN CLIENTE c
    ON v.id_cliente = c.id_cliente
WHERE c.nombre = 'Ana Ruiz'
  AND v.importe_total > 500
ORDER BY v.fecha DESC;
```

La vista permite reutilizar la lógica del cálculo del importe de cada pedido sin tener que repetir en cada consulta la unión y la agregación de las tablas originales.

Una vista normal no almacena necesariamente los resultados físicamente: en MySQL, la consulta que la define se utiliza para obtener los datos cuando se consulta la vista.

---

## Solución del tema 4. Procedimientos almacenados y transacciones

### 4.1. Procedimiento de registro de ventas

```
DELIMITER //

CREATE PROCEDURE REGISTRAR_VENTA_PRODUCTO(
    IN p_id_pedido INT,
    IN p_id_producto INT,
    IN p_cantidad INT
)
BEGIN
    DECLARE v_precio DECIMAL(10,2);
    DECLARE v_stock INT;

    DECLARE EXIT HANDLER FOR SQLEXCEPTION
    BEGIN
        ROLLBACK;
        SELECT 'Error: no se pudo registrar la venta' AS mensaje;
    END;

    START TRANSACTION;

    SELECT precio, stock
    INTO v_precio, v_stock
    FROM PRODUCTO
    WHERE id_producto = p_id_producto
    FOR UPDATE;

    IF p_cantidad > 0 AND v_stock >= p_cantidad THEN

        UPDATE PRODUCTO
        SET stock = stock - p_cantidad
        WHERE id_producto = p_id_producto;

        INSERT INTO DETALLE_PEDIDO (
            id_pedido,
            id_producto,
            cantidad,
            precio_unitario
        )
        VALUES (
            p_id_pedido,
            p_id_producto,
            p_cantidad,
            v_precio
        );

        COMMIT;

        SELECT 'Venta registrada correctamente' AS mensaje;

    ELSE

        ROLLBACK;

        SELECT 'Operación rechazada: cantidad o stock incorrectos'
            AS mensaje;

    END IF;
END //

DELIMITER ;
```

**Explicación**

1. Las variables almacenan el precio y el stock del producto.
2. `<span>START TRANSACTION</span>` inicia una transacción.
3. `<span>SELECT ... INTO</span>` recupera los datos del producto.
4. `<span>FOR UPDATE</span>` bloquea la fila seleccionada durante la transacción para evitar que otra operación concurrente modifique el stock antes de terminar esta venta.
5. `<span>IF</span>` comprueba que la cantidad sea positiva y que exista stock suficiente.
6. `<span>UPDATE</span>` descuenta las unidades vendidas.
7. `<span>INSERT</span>` registra el detalle con el precio obtenido.
8. `<span>COMMIT</span>` confirma los cambios cuando la operación termina correctamente.
9. `<span>ROLLBACK</span>` deshace los cambios cuando la validación falla.
10. El manejador `<span>EXIT HANDLER FOR SQLEXCEPTION</span>` deshace la transacción si se produce un error SQL.

**¿Por qué es importante la transacción?**

La actualización del stock y la inserción del detalle representan una única operación lógica.

Sin transacción podría ocurrir que se descontaran unidades del inventario y fallara posteriormente la inserción del detalle. El sistema tendría entonces información inconsistente.

La transacción garantiza que ambas operaciones se confirmen juntas o que los cambios realizados se deshagan.

**Consideración técnica:** el ejercicio garantiza que los identificadores existen. En un procedimiento de producción habría que gestionar también los casos en que no se encuentre el producto, controlar otras condiciones de concurrencia y validar el estado del pedido.

### 4.2. Ejecución del procedimiento

```
CALL REGISTRAR_VENTA_PRODUCTO(101, 20, 3);
```

La llamada solicita registrar tres unidades del producto 20 en el pedido 101.

---

## Solución del tema 5. Optimización de consultas e índices

### 5.1. Reescritura de la consulta

```
SELECT
    p.id_pedido,
    p.fecha,
    c.nombre,
    pr.nombre
FROM PEDIDO p
INNER JOIN CLIENTE c
    ON p.id_cliente = c.id_cliente
   AND c.ciudad = 'Santander'
INNER JOIN DETALLE_PEDIDO dp
    ON p.id_pedido = dp.id_pedido
INNER JOIN PRODUCTO pr
    ON dp.id_producto = pr.id_producto
   AND pr.id_categoria = 3
WHERE p.fecha >= '2026-01-01'
  AND p.fecha < '2027-01-01'
ORDER BY p.fecha DESC;
```

**Mejora 1. Evitar funciones sobre columnas filtradas**

La consulta original utilizaba:

```
YEAR(p.fecha) = 2026
```

Se sustituye por:

```
p.fecha >= '2026-01-01'
AND p.fecha < '2027-01-01'
```

La nueva condición permite al optimizador aprovechar el índice de fecha sin tener que aplicar primero una función a cada valor de la columna.

**Mejora 2. Utilizar INNER JOIN**

La sintaxis explícita permite distinguir claramente las condiciones que relacionan las tablas y facilita la lectura y el mantenimiento de la consulta.

**Mejora 3. Incorporar los filtros en ON**

Los filtros de categoría y ciudad se colocan en las condiciones `<span>ON</span>` de las uniones correspondientes.

En este caso, al utilizar `<span>INNER JOIN</span>`, estas condiciones son lógicamente equivalentes a situarlas en `<span>WHERE</span>`.

No debe asumirse que moverlas a `<span>ON</span>` garantiza por sí mismo una mejora de rendimiento: el optimizador puede reorganizar las condiciones y elegir otro orden de ejecución.

### 5.2. Identificación de índices

**1. Índices existentes que podrían utilizarse**

* `<span>PEDIDO.idx_pedido_fecha(fecha)</span>`: puede ayudar a localizar los pedidos del año 2026 y facilitar el acceso ordenado por fecha.
* `<span>CLIENTE.PK(id_cliente)</span>`: permite localizar los clientes a partir de su identificador.
* `<span>PEDIDO.PK(id_pedido)</span>`: permite acceder a los pedidos por su clave primaria.
* `<span>DETALLE_PEDIDO.PK(id_pedido, id_producto)</span>`: puede utilizarse para localizar los detalles asociados a un pedido.
* `<span>PRODUCTO.PK(id_producto)</span>`: permite localizar productos a partir de su identificador.
* `<span>PRODUCTO.idx_producto_categoria(id_categoria)</span>`: puede ayudar a localizar productos pertenecientes a la categoría 3.

**2. Índice sobre ciudad**

No existe un índice específico sobre `<span>CLIENTE.ciudad</span>`.

La clave primaria de `<span>CLIENTE</span>` está formada por `<span>id_cliente</span>`, por lo que no permite buscar directamente por ciudad de manera eficiente.

**3. Índice adicional propuesto**

```
CREATE INDEX idx_cliente_ciudad
ON CLIENTE(ciudad);
```

Este índice permite mejorar las búsquedas que filtran por ciudad.

La utilidad real de cada índice depende de la distribución de los datos, la selectividad de los filtros, el orden de acceso elegido por el optimizador y el coste de mantener los índices durante las operaciones de escritura. Para evaluar el plan real se utilizaría `<span>EXPLAIN</span>`.

---

## Solución del tema 6. Usuarios, roles y privilegios

### 6.1. Creación del rol

```
CREATE ROLE 'rol_comercial';
```

Crea un rol que posteriormente podrá recibir privilegios y asignarse a diferentes usuarios.

### 6.2. Asignación de privilegios

```
GRANT SELECT ON empresa_comercial.CLIENTE
TO 'rol_comercial';

GRANT SELECT ON empresa_comercial.PEDIDO
TO 'rol_comercial';

GRANT SELECT ON empresa_comercial.PRODUCTO
TO 'rol_comercial';
```

El rol únicamente recibe permisos de lectura sobre las tres tablas indicadas.

No se conceden permisos de modificación, inserción o eliminación.

### 6.3. Creación del usuario

```
CREATE USER 'comercial01'@'localhost'
IDENTIFIED BY 'UnaClaveSegura_2026!';
```

En un entorno real debe utilizarse una contraseña robusta y gestionarse de forma segura, evitando incluir credenciales reales en scripts públicos.

### 6.4. Asignación del rol

```
GRANT 'rol_comercial'
TO 'comercial01'@'localhost';
```

El usuario recibe los privilegios asociados al rol.

### 6.5. Activación del rol

Para establecer el rol como predeterminado:

```
SET DEFAULT ROLE 'rol_comercial'
TO 'comercial01'@'localhost';
```

Para activarlo en la sesión actual:

```
SET ROLE 'rol_comercial';
```

La diferencia es importante:

* `<span>SET DEFAULT ROLE</span>` configura qué rol se activa automáticamente al iniciar nuevas sesiones del usuario.
* `<span>SET ROLE</span>` activa el rol para la sesión actual.



