# lab3-IO_performance-ElenaVargasGrisales
Laboratorio 3 - Acceso a disco

**Estudiante:** Elena Vargas Grisales  
**Curso:** Estructura de Datos — Semestre 2026-1  
**Docente:** HENRY ALBERTO ARCILA RAMIREZ
**Fecha:** 05 de Abril 2026

## Universidad de Antioquia- Facultad de Ingeniería
 
---
 
## 1. Especificaciones del equipo
 
| Parámetro | Valor Observado |
| --- | --- |
| **Sistema Operativo** | macOS Tahoe 26.4 |
| **CPU (Modelo y Frecuencia)** | Intel Core i7 @ 2,6 GHz |
| **Arquitectura y Núcleos** | x64 / 6 núcleos |
| **Memoria RAM Total** | 16 GB DDR4 2667 MHz |
| **Tecnología de Almacenamiento** | SSD NVMe |
| **Carga de CPU en Reposo (%)** | ~6% |
 
**Equipo utilizado:** MacBook Pro 16-inch (2019)
 
---
 
## 2. Resultados del experimento
 
### Tabla resumen de mediciones
 
| Tamaño de bloque | Secuencial (MiB/s) | Aleatorio (MiB/s) | Speedup (Seq/Rnd) |
| --- | --- | --- | --- |
| 4 KB | 971.19 | 1,072.89 | 0.91x |
| 16 KB | 4,200.78 | 2,888.35 | 1.45x |
| 64 KB | 5,240.86 | 4,522.42 | 1.16x |
| 256 KB | 5,946.47 | 5,344.48 | 1.11x |
 
### Gráficas generadas
 
#### Throughput empírico por tamaño de bloque
 
![Throughput por tamaño de bloque](images/fig_throughput.png)
 
Esta gráfica muestra cómo varía la velocidad de transferencia (throughput) para cada tamaño de bloque, comparando el acceso secuencial y el aleatorio. Se puede observar que el throughput aumenta para ambos patrones a medida que crece el tamaño de bloque, y que el acceso secuencial supera al aleatorio en todos los tamaños excepto en 4 KB.
 
#### Comparación tiempo empírico vs teórico — Secuencial
 
![Tiempo teoría vs práctica secuencial](images/fig_tiempo_teoria_vs_practica_secuencial.png)
 
En acceso secuencial, el modelo teórico predice un tiempo casi constante de 0.10 s, pero el resultado empírico con bloques de 4 KB fue significativamente mayor (0.53 s) debido al overhead de realizar 131,072 operaciones de lectura. Con bloques más grandes (64 KB y 256 KB), el resultado empírico se aproxima al teórico.
 
#### Comparación tiempo empírico vs teórico — Aleatorio
 
![Tiempo teoría vs práctica aleatorio](images/fig_tiempo_teoria_vs_practica_aleatorio.png)
 
En acceso aleatorio, el resultado empírico fue consistentemente más rápido que la predicción teórica. Esto se debe al efecto de la Page Cache del sistema operativo, que sirve parte de las lecturas desde la RAM en lugar del disco físico, reduciendo la latencia real por debajo de lo que el modelo teórico estima.
 
#### Ventaja del acceso secuencial sobre el aleatorio (Speedup)
 
![Speedup secuencial vs aleatorio](images/fig_speedup.png)
 
La gráfica de speedup muestra que la mayor ventaja del acceso secuencial se observa con bloques de 16 KB (factor de 1.45x). Con bloques más grandes, la ventaja se reduce porque el acceso aleatorio también se vuelve eficiente. Con bloques de 4 KB, el acceso aleatorio fue ligeramente más rápido (factor 0.91x), un resultado inesperado atribuible a la Page Cache.
 
---
 
## 3. Análisis y conclusiones
 
### Pregunta 1 — Comparación de patrones
 
**Con base en sus mediciones, ¿cuántas veces más rápido fue el acceso secuencial respecto al aleatorio en su equipo? ¿Ese resultado era el esperado según la teoría?**
 
En mi equipo, el acceso secuencial fue más rápido que el aleatorio en la mayoría de los tamaños de bloque, con una ventaja máxima de 1.45x usando bloques de 16 KB. Con bloques de 64 KB la ventaja fue de 1.16x y con 256 KB de 1.11x. Sin embargo, con bloques de 4 KB el resultado fue inesperado: el acceso aleatorio fue ligeramente más rápido (factor 0.91x), lo que significa que el secuencial tardó más. Este resultado no era el esperado según la teoría, que predice que el secuencial siempre debería ser más rápido porque minimiza el número de accesos al disco (M ≈ 1). La anomalía con bloques de 4 KB se explica porque el acceso secuencial necesitó realizar 131,072 operaciones para leer todo el archivo de 512 MB, acumulando overhead significativo del software, mientras que el acceso aleatorio solo realizó 4,000 lecturas y se benefició de la Page Cache del sistema operativo que sirvió muchas de esas lecturas directamente desde la RAM. En un escenario con un HDD o sin caché, la ventaja secuencial sería mucho mayor, posiblemente superando las 100x, debido al costo mecánico del seek y la latencia rotacional que dominarían el acceso aleatorio.
 
### Pregunta 2 — Efecto del tamaño de bloque
 
**¿Qué ocurrió con el throughput del acceso aleatorio a medida que aumentó el tamaño de bloque? ¿Por qué cree que sucede eso?**
 
El throughput del acceso aleatorio aumentó significativamente a medida que creció el tamaño de bloque. Pasó de 1,072.89 MiB/s con bloques de 4 KB a 2,888.35 MiB/s con 16 KB, luego a 4,522.42 MiB/s con 64 KB, y finalmente a 5,344.48 MiB/s con bloques de 256 KB. Esto representa un incremento de casi 5 veces entre el bloque más pequeño y el más grande. Este comportamiento ocurre porque la latencia de acceso (AccessLatency) es un costo fijo que se paga cada vez que el disco necesita posicionarse en una nueva ubicación, sin importar cuántos datos se lean después. Con bloques más grandes, cada operación de acceso transfiere más datos de una sola vez, por lo que el costo fijo de latencia se "reparte" entre más bytes. Según la fórmula del modelo de costo I/O, el componente AccessLatency × M domina cuando los bloques son pequeños, pero al crecer el tamaño de bloque, el componente DataSize / ScanThroughput gana protagonismo y el rendimiento se acerca al throughput máximo del dispositivo.
 
### Pregunta 3 — Teoría vs práctica
 
**Identifique un caso en sus resultados donde la medición empírica se alejó del modelo teórico. ¿A qué factor atribuye esa diferencia?**
 
El caso donde la medición empírica se alejó más del modelo teórico fue el acceso aleatorio con bloques de 4 KB. El modelo teórico predecía un tiempo de 0.043 s, pero el resultado empírico fue de solo 0.015 s, es decir, mi equipo fue aproximadamente 3 veces más rápido de lo que la teoría estimaba (ratio empírico/teórico de 0.34). Atribuyo esta diferencia principalmente al efecto de la Page Cache del sistema operativo. macOS utiliza una porción de la RAM como caché para almacenar bloques de disco leídos recientemente. Como mi archivo de prueba (512 MB) es mucho más pequeño que mi RAM disponible (16 GB), el sistema operativo pudo almacenar gran parte del archivo en la caché después de las primeras lecturas. Cuando el benchmark realizó las 4,000 lecturas aleatorias, muchas de esas posiciones ya estaban almacenadas en la RAM, por lo que la lectura se hizo desde la memoria (con latencia de nanosegundos) en vez del SSD (con latencia de microsegundos). El modelo teórico no contempla la existencia de la Page Cache y asume que cada lectura accede directamente al disco físico, por lo que sobreestima el tiempo real. Un segundo factor es que el controlador NVMe de mi SSD tiene capacidad de procesamiento paralelo con múltiples colas, lo que le permite optimizar los accesos de maneras que el modelo lineal simplificado no puede predecir.
 
### Pregunta 4 — Tipo de disco
 
**Compare sus resultados con los valores de referencia de la tabla de la guía. ¿Su equipo se comportó como un HDD, un SSD SATA o un SSD NVMe?**
 
Mi equipo se comportó claramente como un SSD NVMe. Comparando mis resultados con la tabla de referencia de la guía, los valores esperados son: un HDD tiene latencia de 10 ms y throughput de 100-150 MB/s; un SSD SATA tiene latencia de 100 µs y throughput de 500-550 MB/s; un SSD NVMe tiene latencia de 10-20 µs y throughput de 2-7 GB/s. Mi throughput secuencial máximo fue de 5,946 MiB/s (aproximadamente 5.8 GB/s), lo cual cae dentro del rango esperado para un SSD NVMe (2-7 GB/s). Este valor es más de 10 veces superior al máximo de un SSD SATA (550 MB/s) y casi 40 veces superior al de un HDD (150 MB/s). Incluso el throughput aleatorio con bloques de 256 KB (5,344 MiB/s) supera ampliamente lo que un SSD SATA podría ofrecer en acceso secuencial. Esto confirma que mi MacBook Pro 2019 utiliza un SSD con interfaz NVMe PCIe, lo cual es consistente con las especificaciones del fabricante para este modelo de computador.
 
### Pregunta 5 — Aplicación práctica
 
**Imagine que debe almacenar una tabla de estudiantes con 1 millón de registros. Con base en lo que midió, ¿preferiría leerla toda de forma secuencial o acceder a registros individuales de forma aleatoria? ¿Por qué?**
 
La respuesta depende del tipo de consulta que necesite hacer. Si necesito procesar todos los registros de los estudiantes o una porción grande de ellos (por ejemplo, generar un reporte con todos los estudiantes, calcular el promedio general de notas, o exportar la tabla completa), preferiría la lectura secuencial. Mis mediciones muestran que el acceso secuencial con bloques de 256 KB alcanzó 5,946 MiB/s, lo que significa que podría leer 1 millón de registros en fracciones de segundo si están almacenados de forma contigua en disco. En cambio, si necesito buscar un estudiante específico por su número de identificación o consultar solo unos pocos registros particulares, no tendría sentido leer todo el archivo. En ese caso, usaría acceso aleatorio con ayuda de un índice (como un árbol B+) que me permita saltar directamente al bloque donde está el registro buscado. Según mis mediciones, el acceso aleatorio con bloques de 16 KB alcanzó 2,888 MiB/s, lo cual es suficiente para responder consultas individuales en microsegundos. La clave es que un buen diseño de base de datos combina ambos patrones: usa estructuras de índice para localizar rápidamente registros individuales (acceso directo) y organiza los datos de forma contigua para eficientar los recorridos completos (acceso secuencial). Esto es exactamente lo que hacen los motores de bases de datos modernos con sus mecanismos de organización de archivos y estructuras de acceso como los árboles B+.
 
---
 
## Conclusión general
 
La información en disco se almacena en bloques, que son la unidad mínima de transferencia entre el almacenamiento y la memoria RAM. Esto importa porque incluso si un programa necesita solo 1 byte, el sistema lee un bloque completo. En este experimento se comprobó que el acceso secuencial y el aleatorio tienen desempeños distintos incluso en un SSD NVMe: el secuencial alcanzó un throughput máximo de 5,946 MiB/s con bloques de 256 KB, mientras que el aleatorio alcanzó 5,344 MiB/s en el mismo escenario, con una ventaja máxima del secuencial de 1.45x con bloques de 16 KB. La diferencia se debe a que el acceso aleatorio genera múltiples accesos independientes (M grande), lo que satura el controlador del SSD y provoca write amplification. El modelo teórico de costo I/O (TotalTime = AccessLatency × M + DataSize / ScanThroughput) predijo correctamente la tendencia general, pero sobreestimó los tiempos del acceso aleatorio porque no contempla el efecto de la Page Cache del sistema operativo, que sirve parte de las lecturas desde RAM. En un sistema real, como un motor de base de datos, estos hallazgos sugieren que se deben organizar los datos de forma contigua en disco, usar tamaños de página de al menos 16 KB, y emplear índices para convertir accesos aleatorios en accesos más secuenciales.
 
---
 
## Referencias
 
- Silberschatz, A., Korth, H. F., & Sudarshan, S. (2019). *Database System Concepts* (7th ed.). McGraw-Hill. Capítulo 12.
- Material de clase — Clase 3: Almacenamiento de datos.
- Material de clase — Clase 6: Índices y mecanismos de acceso.