# Análisis de Transacciones E-commerce: Retail UK

##  Descripción del Proyecto
Este proyecto consiste en un **Análisis Exploratorio de Datos (EDA)** de un conjunto de transacciones de una tienda minorista en línea con sede en el Reino Unido. La empresa se especializa en regalos y artículos para el hogar, operando desde 2007 con una base de clientes que incluye tanto consumidores finales como pequeños negocios mayoristas a nivel global.
El dataset se extrajo de Kaggle [E-commerce Business Transaction EDA](https://www.kaggle.com/datasets/gabrielramos87/an-online-shop-business/data) de [Gabrel Ramos](https://www.kaggle.com/gabrielramos87)

El objetivo principal es extraer insights sobre el comportamiento de ventas, preferencias geográficas y retención de clientes para apoyar la toma de decisiones estratégicas.

##  Preguntas de Negocio Resueltas
El análisis aborda las siguientes interrogantes clave:
1.  **Rendimiento Geográfico:** ¿Cuáles son los países con mayor ventas?
2.  **Análisis de Productos:**  ¿Cuales son los productos más comprados y su tendencia por mes?
3.  **Métricas de Transacción:** Cálculo del "Ticket Promedio" 
4.  **Análisis de Productos:** ¿Existe alguna preferencia de producto según el país?
5.  **Métricas de Transaccion Greográfico:** ¿Cuál es el gasto promedio por cliente en cada país?
6.  **Fidelización:** ¿Qué porcentaje de las ventas proviene de clientes recurrentes?
7.  **Análisis de clientes mensuales:** ¿Cuántos clientes únicos tenemos por mes?


##  Herramientas Utilizadas
* **Lenguaje:** Python 3.x
* **Bibliotecas:**
    * `Pandas` (Manipulación de datos)
    * `Numpy` (Funciones matematicas)
    * `Matplotlib` / `Seaborn` (Visualización)
    * `Jupyter Notebook` (Entorno de desarrollo)

##  Estructura del Dataset
El dataset **'E-commerce Business Transaction EDA'** contiene información detallada de transacciones, incluyendo:
* `TransactionNo`: Identificador único de la transacción.
* `Date`: Fecha de la compra.
* `ProductNo`: Detalles del artículo.
* `ProductName`: Detalles del artículo.
* `Price` : Precio del producto.
* `Quantity`: Cantidad vendida por transaccion.
* `CustomerNo`: ID del cliente para análisis de recurrencia.
* `Country`: Ubicación geográfica del cliente.

##  Conclusiones Principales

1. **¿Cuáles son los países con mayor ventas?**    
En la gráfica se puede observar claramente que la mayor parte de las ventas vienen dentro del reino unido llegando a superar los 4 millones de unidades vendidas, mientras que las ventas en otros paises no llegan al millon
2. **¿Cuales son los productos más comprados y su tendencia por mes?**    
2.1 ¿Cuáles son los 10 productos que generan más ingresos (Sales) vs. los 10 más vendidos en volumen (Quantity)?
   En ambos casos el producto 'Popcorn Holder' se encuenta en primer lugar tanto en cantidad como en ingresos, esta misma situacion se puede ver con el producto 'World War 2 Gliders Asstd Designs' que se encuentra en el segundo lugar de mas vendidas y de ingresos.
Otro putno importantes es que para los 3 productos que se analizaron en sus tendencias, podemos ver que alrededor del mes 6 (Junio) las ventas en los 3 se encuentran bajas
3. **¿Cuál es el "Ticket Promedio" por transacción?**     
el ticket promedio de venta es de £112.38
4. **¿Existe alguna preferencia de producto según el país?**    
En la mitad de los paises con mayor con mayor cantidad de productos vendidos, se puede encontrar el producto 'Pack Of 72 Retrospot Cake Cases', lo cual puede indicar una preferencia en algunos de los países para este producto, sabiendo que son productos para repostería podría indicar que las compras son por parte de negocios de este giro. Otros productos a considerar tamtien son 'Round Snack Boxes Set Of4 Woodland', 'Rabbit Night Light' donde ambos aparece en 4 de los 10 paises, en caso que la tienda busque expandir sus ventas fuera del Reino Unido podrían comenzar a analizar más a fondo estos productos.
5. **¿Cuál es el gasto promedio por cliente (CustomerNo) en cada país?**  
En la tabla se puede observar que los principales paises con un mayor ticket promedio son: Suecia y Paises Bajos, y al realizar un análisis más a fondo, podemos encontrar que el promedio sube gracias a valores atípicos (compras que salen del rango de los cuartiles) lo cual podría indicar que son comprar realizadas por algun negocio, debido a la cantidad y volumen de compra
6. **¿Qué porcentaje de las ventas proviene de "clientes recurrentes"?**  
Los datos indican que el 99.7% de las ventas son por parte de clientes recurrentes (más de 2 compras) siendo un porcentaje que representa casi el total de las ventas, lo cual puede llegar a indicar que la mayoría de los clientes de son negocios
7. **¿Cuántos clientes únicos tenemos por mes?**  
A lo largo del año se puede observar un incremento de clientes unicos, siendo en el mes 11 (noviembre) el mes con mayor cantidad de clientes unicos, se recomienda compara con otros años para encontrar algún patron que ayude al negocio a preparar stock segun temporadas bajas y altas en ventas

##  Autor
* **Javier Antonio Ovlera González** - [LinkedIn](www.linkedin.com/in/javier-antonio-olvera-gonzalez-956247268i)
