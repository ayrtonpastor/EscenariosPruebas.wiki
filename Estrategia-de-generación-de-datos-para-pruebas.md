# Estrategia de generación de datos para pruebas

Para realizar la generación de datos para los distintos escenarios, la estrategia consistió en los siguientes 3 pasos:
1. Pruebas con datos generados apriori basadas en el conocimiento del modelo
2. Pruebas con datos pseudo aleatorios basadas en archivos gigantes de Mockaroo
3. Pruebas con datos aleatorios sin semilla a partir de Faker.js

A partir de estos pasos se generaron 120 pruebas, en particular 6 entradas de datos diferentes para cada uno de los 20 escenarios ya existentes de la entrega pasada en Playwright.

## 1. Pruebas con datos generados apriori basadas en el conocimiento del modelo

Gracias a nuestro conocimiento del producto y del dominio de los datos aceptados, generamos 4 entradas diferentes de datos para cada escenario de la entrega pasada con el fin de evaluar los datos extremos del dominio. La generación de estas entradas fue manual justamente pensando en los valores extremos como datos vacíos, números negativos, valores muy grandes. Por lo cual, en nuestra estrategia el 67% de los escenarios fueron generados con datos a priori manuales, es decir 80 de 120.

## 2. Pruebas con datos pseudo aleatorios basadas en archivos gigantes de Mockaroo

Para poder obtener datos válidos en el dominio y que estos sean dinámicos en cada ejecución, mediante la herramienta de Mockaroo se generaron archivos con miles de entradas para que en cada ejecución se elijan valores al alzar de dicho archivo con el fin de generar un total de 20 pruebas diferentes en cada ejecución y cuyos valores cambiarán en cada ejecución de las pruebas.

## 3. Pruebas con datos aleatorios sin semilla a partir de Faker.js

Para finalizar se utilizó la herramienta de Faker.js esta permite generar datos aleatorios para cada ejecución con el fin de cumplir con la estrategia de datos aleatorios. Esta genera el conjunto de datos de entrada para los restantes 20 escenarios, completando un total de 120 escenarios con datos distintos distribuidos entre las tres estrategias.


