# Simulación de colas en cajas de atención

Proyecto final de **Modelado, Dinámica de Sistemas y Simulación (SIS-216)**
Universidad Católica Boliviana "San Pablo" – Carrera de Ingeniería de Sistemas

## Integrantes
- Luzmila Mamani Asillanes
- Natalia Novillo Echalar

## Descripción
Modelo basado en agentes, hecho en **NetLogo**, del área de cajas de una agencia de atención (banco o supermercado) en hora pico. Los clientes llegan al azar, hacen fila y son atendidos en una de varias cajas.

**Objetivo:** predecir el tiempo de espera de los clientes y la utilización de las cajas, y determinar cuántas cajas abrir y qué tipo de fila usar (fila única o una fila por caja).

## Estructura del repositorio
```
modelo/      simulacion_cajas.nlogox          Modelo NetLogo (con experimento BehaviorSpace "escenarios")
datos/       datos_estimados_cajas.xlsx       Datos estimados de una hora pico (60 clientes) y su justificación
resultados/  simulacion_cajas_escenarios-table.csv   Salida de BehaviorSpace (80 corridas)
             resumen_escenarios.csv           Medias por escenario
             validacion_mmc.csv               Validación contra la teoría M/M/c (Erlang C)
             pruebas_hipotesis.csv            Pruebas t de Welch y Mann-Whitney
             figuras/                         Gráficos del informe
analisis/    analisis_escenarios_simulacion.ipynb   Análisis estadístico (Google Colab)
informe/     Informe_Final.pdf                Informe con metodología, validación, escenarios y conclusiones
presentacion/ Presentacion_Simulacion_Colas.pdf  Diapositivas de la defensa
```

## Cómo ejecutar el modelo
1. Instalar **NetLogo 7.0.4** o una versión posterior.
2. Abrir `modelo/simulacion_cajas.nlogox`.
3. Ajustar los sliders (número de cajas, tiempo entre llegadas, tiempo de servicio, horas) y el tipo de fila.
4. Presionar **setup** y luego **go**.
5. Para reproducir los escenarios: *Herramientas → BehaviorSpace → escenarios → Run* (salida *Table output*).

## Cómo ejecutar el análisis
1. Abrir `analisis/analisis_escenarios_simulacion.ipynb` en Google Colab.
2. *Entorno de ejecución → Ejecutar todas* y subir `resultados/simulacion_cajas_escenarios-table.csv` cuando lo pida.

## Parámetros usados
| Parámetro | Valor |
|---|---|
| Tiempo entre llegadas | Exponencial, media 1,0 min |
| Tiempo de servicio | Exponencial, media 2,5 min |
| Cajas evaluadas | 2, 3, 4 y 5 |
| Tipo de fila | Fila única / colas múltiples |
| Réplicas | 10 por escenario, jornadas de 8 h |

> Los datos de entrada son **estimaciones fundamentadas** en estudios de colas bancarias (ver la hoja *Justificación* del Excel y las referencias del informe), no una medición directa.

## Resultados principales
| Cajas | Espera fila única | Espera colas múltiples | Utilización |
|---|---|---|---|
| 2 | 48,66 min | 54,52 min | 99 % (colapsa) |
| 3 (actual) | 2,74 min | 3,01 min | 83 % |
| **4** | **0,50 min** | 0,82 min | 62 % |
| 5 | 0,09 min | 0,24 min | 50 % |

- **Validación:** la utilización simulada coincide con la teoría M/M/c con menos de 1,5 % de error (p > 0,5).
- **Hipótesis:** el número de cajas es el factor decisivo (ANOVA, p < 0,001); la fila única mejora significativamente a partir de 4 cajas.
- **Propuesta de mejora:** en hora pico, **4 cajas con fila única**. La espera baja un 83 % (de 3,0 a 0,5 min) y solo el 1,5 % de los clientes espera más de 5 min.

## Video de presentación
Video con la exposición y la demostración del modelo en NetLogo (3 min 31 s):

[Ver video en Google Drive](https://drive.google.com/file/d/1t0E9pAMZshx8unxAOv3i9tnzdWzyqGJg/view?usp=sharing)
