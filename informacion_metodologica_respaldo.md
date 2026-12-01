# Información metodológica de respaldo

Este archivo conserva datos y decisiones que se excluyeron del PDF final a solicitud del autor.

## Cortes de aspirantes reales

La Tabla 4.8 corresponde a un corte anterior de la base de datos y registraba 11 aspirantes reales: 4 del Área 1, 3 del Área 2 y 4 del Área 3. Al cierre del reporte, la base de datos registraba 93 evaluaciones completadas por aspirantes reales (`type_user=4`). No se dispone aquí de una fecha precisa para el corte de 11 registros; las dos cifras corresponden a momentos distintos.

## Limitaciones metodológicas no incluidas en el PDF

- **Ajuste de hiperparámetros:** Los valores de hiperparámetros se fijaron en el código. No se realizó búsqueda de hiperparámetros ni validación cruzada; la partición de validación solo se usó para imprimir métricas.
- **Importancia de variables:** El código no calcula ni reporta importancia de variables mediante `feature_importances_` ni importancia por permutación.
- **Asimetría entre etiqueta y características:** El generador calcula la etiqueta con el valor original de \(P\), pero el vector de características fija \(P=0\) cuando \(O<0.75\), tanto en entrenamiento como en inferencia. En esas filas, la etiqueta depende de un valor que el modelo no recibe como característica. Las métricas existentes corresponden al conjunto generado con esta asimetría y no se recalcularon.

## Historial de la regla de justificación

La regla vigente, conforme a RF51, exige una justificación en texto libre con calificación de 4 o 5. Una versión anterior solo la exigía con calificación 5; durante el desarrollo se ajustó a 4 o 5 para evitar sesgos en los requisitos.
