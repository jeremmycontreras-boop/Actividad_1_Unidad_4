# Actividad 1: Ficha del problema

## Pregunta e hipótesis
¿Es posible predecir mediante regresión supervisada la tensión axial de una barra de acero sometida a calentamiento uniforme y diferentes restricciones longitudinales?

Se espera que la magnitud de la tensión de compresión aumente con el incremento térmico y el grado de restricción, y que un modelo aprendido aproxime la respuesta de MAPDL.

## Dominio y entradas

| Variable | Unidad | Rango propuesto |
|---|---|---|
| L (longitud) | mm | 300–1000 |
| A (área) | mm² | 800–2000 |
| E (módulo de Young) | MPa | 190000–210000 |
| α (dilatación térmica) | 1/K | 0,000011–0,000013 |
| ΔT (incremento térmico) | K | 0–80 |
| r (grado de restricción) | adimensional | 0–1 |

Se mantiene fija la temperatura de referencia de 20 °C, el elemento LINK180, el extremo izquierdo fijo y las restricciones transversales. Se supone elasticidad lineal, calentamiento uniforme, pequeñas deformaciones y ausencia de cargas mecánicas externas. El desplazamiento prescrito es δ = (1 − r)αΔTL; para expansión libre se deja libre el grado axial derecho.

## Salida estructural
La etiqueta será la tensión axial extraída de MAPDL, en MPa. Representa la fuerza interna por unidad de área; el signo negativo indica compresión. El problema es de regresión supervisada.

## Baseline físico

$$\hat{\sigma}_0=E\left(\frac{\delta}{L}-\alpha\Delta T\right)=-Er\alpha\Delta T$$

Esta ecuación de termoelasticidad axial será la referencia para cada caso. Bajo las hipótesis adoptadas es exacta; no se presupone que la red neuronal la supere.

## Verificaciones de credibilidad

1. Comparar la tensión de MAPDL con la solución analítica. Para L = 500 mm, A = 1400 mm², E = 200000 MPa, α = 0,000012 1/K y ΔT = 40 K, se esperan 0, −48 y −96 MPa para expansión libre, restricción parcial y total. Se propone una tolerancia absoluta de 0,1 MPa.
2. Comprobar el equilibrio longitudinal R1 + R2 = 0, con tolerancia propuesta de 1 N.
3. Comprobar N = Aσ utilizando la fuerza axial extraída del solver y unidades N–mm–MPa. En el caso parcial se esperan −67200 N.
4. Registrar el estado de solución y excluir de entrenamiento los casos fallidos o no verificados.

## Grupos y particiones
Cada barra_id identifica una combinación única de L, A, E y α. Todas las temperaturas y restricciones de una misma barra permanecerán en una sola partición. Se propone dividir los grupos en 70 % entrenamiento, 15 % validación y 15 % prueba, antes del escalamiento. El escalador se ajustará solo con entrenamiento. Los identificadores y las salidas del solver usadas para verificar no serán predictores.

## Procedencia de los datos
Se propone generar un barrido paramétrico mediante PyMAPDL en la Actividad 2. Se registrarán barra_id, simulacion_id, condiciones de borde, malla, estado, fecha y versiones del software. Las referencias analíticas se distinguirán de los resultados del solver. Aún no se han ejecutado simulaciones.

## Uso profesional y métricas
Evaluación preliminar de tensiones térmicas en elementos metálicos restringidos y exploración de la necesidad de juntas de dilatación. Se comparará el modelo aprendido y el baseline mediante MAE y RMSE en MPa, evitando errores porcentuales cuando la tensión sea cero.

## Limitaciones
No se consideran plasticidad, pandeo, flexión, gradientes térmicos ni variación de propiedades con temperatura. La tensión máxima teórica del dominio es 218,4 MPa, inferior a un límite de fluencia supuesto de 250 MPa; este supuesto no acredita un material real ni estabilidad. La tensión es independiente de L y A con r prescrito. Los datos serán simulados, no experimentales, y el uso será académico y preliminar.

## Referencias
- Unidad 3: APDL desde VS Code: modelo termoelástico axial, pp. 18–29.
- Unidad 4: De simulaciones estructurales al aprendizaje automático, pp. 5–13.
- Herramientas Computacionales para Ingeniería II, Universidad de Santiago de Chile.
