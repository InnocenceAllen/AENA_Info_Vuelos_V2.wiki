# Aena Info Vuelos - Proyecto de Web Scraping- Parte 2
## Tipología y ciclo de vida de los datos. Máster en Ciencia de Datos de la UOC

***

# Componentes del equipo de desarrollo:
* Helmut Enöckl Cabacas (InnocenceAllen)
* Armando Benavides Esteva (mandygh)
* Mario Gómez Martínez (magomar)

# Instalación y ejecución
El proyecto ha sido desarrollado íntegramente utilizando Python 3.6. Antes de proceder a la instalación se recomienda crear y activar un entorno virtual dentro de la carpeta del proyecto. Una vez activado podemos proceder a la instalación.
En primer lugar deberíamos instalar las dependencias, indicadas en el archivo **requirements.txt**, para lo cual se puede utilizar el siguiente comando: 

`pip install -r requirements.txt`

A continuación podemos instalar el módulo, para lo cual, dentro de la carpeta del proyecto, ejecutaremos: 
`pip install .` o alternativamente `python setup.py install`

En el código podemos encontrar 4 ficheros principales.

* **infovuelos_preprocessing.py:** Módulo encargado del pre-procesamiento de los datos
* **infovuelos_analysis.py:** Módulo  encargado de orquestar el análisis invocando métodos de otros módulos.
* **main.py:**  Modulo independiente que implementa un clasificador bayesiano y funciones para realizar gráficas de retraso.
* **classifier.py:** Módulo con funciones para crear, entrenar y evaluar múltiples clasificadores utilizando la librería **Sklearn**.
* **stats.py:** Módulo independiente encargado del análisis estadístico y la generación de gráficas 

Además el proyecto incluye las siguientes carpetas y archivos
* **README.md** describe el proyecto centrándose en los datos capturados, su utilidad o la licencia bajo la cual se distribuyen
* **LICENSE** contiene la licencia bajo la cual se distribuye el código (MIT)
* **requirements.txt** enumera las dependencias del proyecto
* **setup.py** archivo de configuración utilizado para la instalación del módulo de python
* **flights.csv** colección de datos de ejemplo
* Carpeta **images**: contiene imágenes utilizas en el README

Una vez instalado nuestro paquete, podemos ejecutarlo con el comando `python info_vuelos_analysis/infovuelos_analysis.py`

También se pueden ejecutar de forma independiente main.py, stats.py e infovuelos_preprocessing



