# Registro de cambios del protocolo

Corresponde al Anexo C del entregable P2. Todo cambio al protocolo se registra aquí **antes** de ejecutar la versión que lo usa.

| # | Fecha | Versión | Elemento modificado | Motivo | Impacto |
|---|---|---|---|---|---|
| 1 | Dic. 2026 | v1.0 | Versión inicial del protocolo | Congelamiento de P1 | Ninguno |
| 2 | Dic. 2026 | v2.0 | Semillas: de 3 a 10 por condición | Previsto en D5 de P1 para la prueba t pareada | Media y variabilidad más estables |
| 3 | Dic. 2026 | v2.0 | Tercera condición C3 (LVQ1 en la etapa de gravedad) e hipótesis H2 | Instrucción 03; la red 3 fue la etapa más débil de P1 (F1 = 0.247) | Tres condiciones |
| 4 | Dic. 2026 | v2.0 | Particiones regeneradas (`splits_P2.csv`; `igual_a_P1 = false`) | Ejecución del notebook v2.0 con el mismo procedimiento y semilla; los datos son idénticos y cambia la asignación de 548 recortes | Nueva huella; resultados de P1 y P2 no comparables directamente; partición congelada para P3 |
| 5 | Dic. 2026 | v2.0 | Umbral de la red 1 sin cambio (0.5) | Aislar el efecto de la arquitectura | Revisión aplazada a P3 (exploratoria) |
| 6 | Dic. 2026 | v2.0 | Se documenta la capa Dropout (0.3) del código, que la descripción de P1 no incluía | Precisión de la documentación | Ninguno sobre los resultados |
| 7 | Dic. 2026 | v2.0 | Análisis de sensibilidad sin la semilla 4 | Explicar la variabilidad observada | Exploratorio; no sustituye el contraste oficial |
| 8 | Dic. 2026 | v2.0 | El notebook v2.0 toma `results/splits_P2.csv` (o lo descarga del repositorio) y solo lo regenera si no lo encuentra, con aviso si la huella no coincide | Que cualquier reejecución use la misma partición que el entregable y P3 | Ninguno sobre los resultados registrados |
