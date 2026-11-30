**03_machine_learning.md**

**1. Qué problema resuelve el modelo**

El producto final dará una probabilidad de riesgo de incendio. El modelo
es de clasificación binaria donde la variable objetivo es "hay
incendio"(1) o "no hay incendio"(0). La intención es que el producto lo
utilice algún miembro de la administración dedicado a la prevención de
incendios y que la salida sea una escala de riesgo (Bajo, Moderado,
Alto, Extremo) en función de la probabilidad.

**2. Datos de entrada y salida**

El dataset tiene las siguientes columnas

Fecha

Temperatura máxima, ºC

Temperatura media, ºC

Humedad mínima, %

Viento, km/h

Lluvia, L/m^2^

Distrito

Target: 0 (no hay incendio), 1 (hay incendio)

Nuestro dato de salida será una probabilidad, que indicará el riesgo de
incendio en una escala entre Bajo y Extremo.

La variable Fecha se utilizó para ordenar el dataset y dividir en train
y test por fecha, dejando para train el 30% de los valores finales. Pero
Fecha no se utiliza en el modelo. Se transformó en Mes y DiadelAño
(aunque se intentará probar si eliminar o no una de estas variables o
ambas)

Para Distrito, que tiene 5 valores se hizo un One Hot Encoder

Y todas las variables numéricas se escalaron con Standar Scaler (aunque
es verdad que todas están más o menos en el mismo orden de magnitud y
quizás no distorsionaban mucho los modelos)

Obviamente, se eliminaron columnas con datos como superficie quemada o
fecha de inicio, fecha de extinción, que constituirían data leakage.

**3. Baseline y selección de modelos**

En modelos de clasificación, lo habitual es utilizar Regresión
Logística, Random Forest, XGBoost o LigthGBM

Como modelo base a partir del cual ir mejorando se utilizó Dummy
Classifier con strategy=most \_frequent. Es decir, en nuestro caso, que
el data set está desbalanceado 80:20 a favor del 0, este modelo nos dará
siempre 0. "Acertará" en el 80% de los casos.

**4. Validación y evaluación**

La variable Fecha se utilizó para ordenar el dataset y dividir en train
y test por fecha, dejando para train los valores más actuales. Se
probaron dos splits 80:20 y 70:30 y se eligió el segundo porque mantenía
mejor la relación 0/1 entre train y test.

Respecto a las métricas, lo que interesa en minimizar falsos negativos
(es decir, queremos minimizar la no detección de un incendio), pero sin
incrementar en exceso los falsos positivos (para minimizar gasto de
recursos). En ese contexto, las variables principales son:

Distinguir bien días con incendio y sin incendio → ROC-AUC.

Minimizar falsos negativos → Recall.

Que el modelo funcione bien con clases desbalanceadas → PR-AUC y MCC.

No generar demasiados falsos positivos → Precision y F1.

También se registrarán Logloss y Accuracy

**5. Decisión y uso en el producto**

En principio el modelo con mejores métricas es LigthGBM optimizado con
Optuna.

Se ha probado sólo un dataset con las variables que se mencionan arriba
y en el que los valores faltantes se interpolaron.

Una opción (si da tiempo) es probar el mismo data set, pero eliminando
las filas con valores faltantes (menos del 1%), que no creo que
modifique mucho las métricas.

También sería interesante probar quitando las referencias temporales
(Mes, DiadelAño, o al menos una de ellas, ya que están completamente
relacionadas) y eliminando Temperatura media, ya que tenemos Temperatura
máxima y están muy relacionadas.

En el frontal se seleccionarán las variables y el resultado será una
probabilidad que indicará en un mapa de colores el riesgo de incendio en
varias categorías

**[DUDAS:]{.underline}**

¿El Standar Scaler debería usarlo sólo con Regresión Logística (que es
requisito) o para todos los modelos aunque no lo necesitan? Porque,
además, a la hora de hacer el frontal, los valores que mete el usuario,
si el modelo utiliza Standar Scaler tendré que, de alguna manera,
transformar esos valores con Standar Scaler antes de introducirlos al
modelo. Además, un valor aislado no sé si se puede transformar.... Cada
vez me genera más dudas. Julio, te agradecería que me orientaras en
esto. Muchas gracias!
