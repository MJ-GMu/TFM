### Predicción del riesgo de incendio forestal en la provincia de Ourense

**Datos y fuentes**

Los datos necesarios para realizar este trabajo son los siguientes:

- Histórico de datos de incendios forestales en la provincia de Ourense:

Existen distintas fuentes disponibles

En el [Instituto Galego de Estadística
(IGE)](https://www.ige.gal/igebdt/selector.jsp?COD=3726) se pueden
obtener datos de incendios forestales y superficie quemada (total,
arbolada y rasa) en los distintos distritos forestales de Galicia desde
2007.

En la página del [EGIF (Estadística General de Incendios
Forestales)](https://www.miteco.gob.es/es/biodiversidad/temas/incendios-forestales/estadisticas-datos.html)
del MITECO se pueden obtener datos más detallados de los incendios con
coordendas, superficie, causas. En el [buscador
EGIF](https://servicio.mapa.gob.es/incendios/Search/Publico) se pueden
seleccionar años, comunidad autónoma y provincial.

Los datos que se han utilizado son los del EGIF, con un histórico de
2015 a 2023.

[Medio Rural de la Xunta de
Galicia](https://mediorural.xunta.gal/es/temas/forestal/administracion/distritos-forestais)
divide la provincia de Ourense en 5 distritos forestales (Valdeorras --
Trives, Verín -- Viana, A Limia, Ourense, O Ribeiro - O Carballiño), que
serán en los que se agruparán los incendios para este estudio.

- Histórico de datos meteorológicos:

Hay distintas fuentes, AEMET, Copernicus, Meteogalicia.

En este caso se han utilizado datos de
[Meteogalicia](https://www.meteogalicia.gal/web/observacion/rede-meteoroloxica/historico)
de 2015 a 2023 (haciendo coincidir las fechas con el histórico de
incendios. Se han obtenido datos de:

Temperatura media ºC

Temperatura máxima ºC

Humedad relativa mínima %,

Velocidad del viento, km/h

Precipitaciones, L/m^2^

Las variables meteorológicas se obtuvieron de cada una de las estación
meteorológicas de cada distrito forestal, intentando que fueran
representativa de las condiciones climáticas predominantes de la zona.
Alguna estación meteorológica se descartó por no registrar algunos de
las variables de interés

- Histórico de actuaciones preventivas:

Aunque en las memorias del Plan de Prevención y Defensa contra los
Incendios Forestales de Galicia (PLADIGA) de cada año, disponibles en
<https://mediorural.xunta.gal/>, se pueden obtener datos de recursos
disponibles, no aparece un listado de actuaciones específicas. En los
anexos del PLADIGA 2026 se indica que hay una herramienta informática
(FiresW) donde se recoge cada actuación, pero no son datos de acceso
libre.

Todos los datos que se han obtenido son de acceso público.

**Del dato bruto al dato utilizable**

Los datos en crudo se guardarán en Data/Raw. De esa carpeta se cogerán y
se limpiarán/procesarán y una vez procesados (o cualquier procesamiento
intermedio que se considere) se guardará en Data/Processed. Dentro de
Data/Processed tendremos los data sets limpios con los que se construirá
el data set estructurado para el Machine Learning, que se guardará en
Data/Gold.

**Riesgos y limitaciones**

Las dos limitaciones principales de este estudio son:

- El registro de incendios disponible está hasta 2023. No hay datos
  posteriores.

- No he conseguido datos de actuaciones preventivas específicas.

Por lo tanto el trabajo se centrará en la relación de las variables
climatológicas con el riesgo de incendio.
