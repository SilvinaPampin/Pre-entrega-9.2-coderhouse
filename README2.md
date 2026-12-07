**RetailPro**

**📌 Descripción del proyecto**

**<span style="background-color: #FFFF00">Ventas_Tech</span>** es un proyecto para analizar y explotar datos de un negocio retail mediante **consultas SQL**.  
Permite integrar información de varias tablas (por ejemplo: ventas, productos, clientes y categorías) y obtener reportes clave para el negocio, como:

- Facturación mensual (total facturado, cantidad de pedidos y ticket promedio)
- Ranking de productos (Top por total facturado, con unidades vendidas)
- Consolidación de datos mediante JOIN entre entidades del modelo

**🧱 Estructura de datos (modelo conceptual)**

El repositorio trabaja con un modelo relacional compuesto por tablas como:

- **ventas** (id_venta, fecha_venta, id_cliente, id_producto, cantidad, precio_unitario…)
- **clientes** (id_cliente, nombre, ciudad…)
- **productos** (id_producto, id_categoria, nombre_producto…)
- **categorías** (id_categoria, nombre_categoria…)

**🛠️ Herramientas usadas**

Este proyecto utiliza:

- **SQL** (consultas JOIN, agregaciones, ordenamientos y cálculos)
- Un motor SQL para ejecutar scripts <span style="background-color: #FFFF00">(</span><span style="background-color: #FFFF00">SQL</span>**<span style="background-color: #FFFF00"> Server</span>**<span style="background-color: #FFFF00">)</span>

**▶️ Cómo ejecutar los scripts SQL**

**Requisitos**

1. Tener un motor SQL instalado/configurado.
2. Contar con una base de datos creada (por ejemplo: <span style="background-color: #FFFF00">ventas_tech</span>).
3. Tener las tablas cargadas (ventas, productos, clientes, categorías).

**Paso 1: Crear la base de datos (ejemplo)**

Depende del motor. Ejemplo genérico (ajustar según tu DB):

CREATE DATABASE <span style="background-color: #FFFF00">ventas_tech</span>;

**Paso 2: Seleccionar la base de datos**

**MySQL:**

USE <span style="background-color: #FFFF00">ventas_tech</span>;

**PostgreSQL:**

-- Conectarse a la DB y ejecutar en el contexto correcto

**Paso 3: Ejecutar el script SQL**

- Ubica el/los archivos .sql dentro del repositorio (por ejemplo en una carpeta como sql/ o scripts/).
- Ejecuta cada script en el orden indicado (si aplica).

**Opción A: Ejecutar desde una herramienta (recomendado)**

- Abrir el archivo .sql
- Click en “Run / Execute”
- Verificar que las tablas y vistas se creen correctamente

**📈 Reportes / Consultas incluidas**

Algunas de las consultas que el proyecto soporta (según el modelo del repositorio):

- <span style="background-color: #FFFF00">✅</span><span style="background-color: #FFFF00"> Creación de 4 tablas y carga de datos en las mismas.</span>
- ✅ Consolidación de datos con INNER JOIN entre ventas, clientes, productos y categorías
- <span style="background-color: #FFFF00">✅</span><span style="background-color: #FFFF00"> Cálculo</span><span style="background-color: #FFFF00"> Económicos varios para evaluar la </span><span style="background-color: #FFFF00">salud financiera </span><span style="background-color: #FFFF00">que incluyen </span>**<span style="background-color: #FFFF00">total por venta</span><span style="background-color: #FFFF00">, cantidad vendidas, </span><span style="background-color: #FFFF00">ticket promedio, </span><span style="background-color: #FFFF00">productos </span><span style="background-color: #FFFF00">más </span><span style="background-color: #FFFF00">vendidos, </span>**<span style="background-color: #FFFF00">compras por clientes, separación de los clientes que compraron por encima y por debajo del ticket promedio, </span><span style="background-color: #FFFF00">etc</span>
- <span style="background-color: #FFFF00">Información más detallada de gestión como clientes y productos sin ventas que te permite accionar para aumentar la base de clientes y rentabilidad. Tb se ve el detalle por canal de ventas. Estos campos te permiten entender tendencias y accionar cambios.</span>

**🤝 Contribuciones**

Las mejoras y contribuciones son bienvenidas.  
Si quieres proponer cambios, crea un **Pull Request** o abre un **Issue**.

**🔗 Links**

- Repositorio: https://github.com/SilvinaPampin
