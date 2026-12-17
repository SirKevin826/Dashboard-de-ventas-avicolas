# Dashboard-de-ventas-avicolas
Dashboard de análisis exploratorio de datos de ventas en el sector avícola

## Descripción general y contexto
Una empresa que se dedica a la importación de carne avícola tiene una considerable clientela, que va desde restaurantes hasta supermercados, durante 2024 y 2025 han realizado diferentes ventas, de esto ha surgido algunas preguntas, ¿En dónde se está generando más ventas?
Es por ello que se realizó este "dashboard" para responder esa pregunta, así como ver, cuáles son los mercados con mejores ventas, los vendedores con más desempeño, y cual fue el desempeño de ambos años-

## Datos
Para la realización del proyecto; se contó con el archivo `ventas_avicolas_2024-2025`, en las cuales se encuentran los datos de las ventas, el archivo contiene muchas columnas, pero estas son las que se tomaron en cuenta para realizar el informe

- `NRO_PEDIDO` Número de identificación del pedido realizado. 
- `FECHA_DOCUMENTO` La fecha en la que se realizó la venta o pedido.
- `AÑO` El año en la que se realizó la venta o pedido.
- `MES` El mes en la que se realizó la venta o pedido.
- `CANAL` El tipo de negocio en donde se realizó la venta del pedido.
- `PROVINCIA` El lugar en donde se realizó la venta.
- `VENDEDOR` Un número identificador del vendedor.
- `UNIDAD` Cantidades vendidas.
- `PRECIO_LISTA` Valor del pedido según la lista 
- `BS` El monto generado por la venta.

El dataset no contiene el nombre de la empresa, el nombre de las provincias sólo sirven como referencias a una ubicación determinada con fines estadísticos y no representan lugares reales 

## Metodologías
Para el desarrollo del dashboard, se contó con el editor de Power Query para el desarrollo del mismo, en las cuales se hicieron las acciones respectivas:

- Análisis exploratorio de datos: Limpieza del *dataset*, reemplazo de nombres, datos nulos y datos duplicados.
- Análisis estadístico: Sumas de totales de cada venta y varianzas por canal, mes y provincia, cálculo de tasa de vendedor dividiendo el monto devuelto entre el monto vendido, y suma total de ventas absolutas en 2024 y 2025

## Hallazgos y recomendaciones

- Entre 2024 y 2025 ha habido una variación estándar de las ventas, siendo Junio 2025 con las varianza más alta.
- La provincia OESTE es la que lleva la ventaja, con un total de 10.1 millones de ventas realizadas en los 2 años, no obstante, hay una diferencia mínima alrededor de 1.2% de cada venta.
- El canal líder es RESTAURANTES con $12.7 millones acumulados de los 2 años.
- En 2024 las ventas totales de los canales, provincias y meses fue de $24.52 millones, Mientras que en 2025, las ventas totales fueron de $25.06 millones.
- Enfocar las ventas en la provincia OESTE, para realizar más compromiso con la clientela de dichos lugares, además de concentrar también en los restaurantes como principal prioridad.
- Estudiar las ventas realizadas en otras provincias y canales para averiguar la causa de que se vende a esa cantidad.




