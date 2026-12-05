### **1. Utilidad y valor de producto**

El producto está diseñado para un usuario final responsable de la
organización de tareas de prevención o extinción de incendios en la
provincial de Ourense.

El producto le indicará el riesgo de incendio en ese día en cada uno de
los 5 distritos forestales en los que se divide la provincia de Ourense,
en una escala de bajo, medio, alto, extremo. Le permitirá organizar
tareas para el día.

Como no tengo información sobre tareas preventivas, no puedo aportar más
información a ese repecto en el MVP.

### **2. Flujo de usuario**

La interfaz es muy sencilla. Consta de cajas donde se deben introducir
los datos de Fecha (por defecto la del día), Distrito (desplegable con
los 5 distritos) y los valores del día anterior de: Temperatura media,
ºC, Temperatura máxima ºC, Humedad minima %, Lluvia L/m2 y Viento, km/h

Se va a intentar hacer una conexión API a Meteogalicia a una estación
meteorología de cada distrito forestal, para que lo único que haya que
indicar sea el distrito.

Una vez introducidos los datos, se pulsa el boton Predecir, el model
calcula una probabilidad y en un mapa aparece coloreado el Distrito en
función esa probabilidad.

### **3. Diseño del frontal**

En la igura se muestra un boceto del diseño, aunque se modificará
para hacerlo más legible y entendible (Ej. Poner Distrito debajo de
Fecha). Quizás se indique de manera discreta el tipo de modelo que se
utilizó o algún otro parámetro. También se indicará lo que significa la
escala de colores.

![alt text](Mockup.JPG)


### **4. Continuidad hacia el MVP final**

La interfaz cargará el modelo, que lo tenemos guardado como .pkl, y
ejecutará una función definida como predecir_nuevo_caso que está dentro
del script inferencia.py

Además cargará un mapa base, sin colores, simplemente dividida la
provincial de Ourense en los 5 distritos forestales y otro mapa donde el
distrito seleccionado se coloreará en función de la predicción . El mapa
se ha diseñado a partir de un conjunto de datos geoespaciales en formato
Shapefile con los datos de Galicia. Se seleccionó la provincia de
Ourense y se asignó a cada municipio el distrito forestal que le
corresponde. Una vez diseñado el mapa se ha guardado como geojson.

