# Documentación del proyecto

Esta carpeta contiene la documentación metodológica y técnica del proyecto **"Síntomas dispépticos en estudiantes universitarios: análisis estadístico de una base de datos simulada"**.

## Contenido

* [Planteamiento del problema](#planteamiento-del-problema).
* [Objetivos de investigación](#objetivos-de-investigación).
* [Metodología estadística](#metodología-estadística).
* [Diccionario de variables](#diccionario-de-variables).
* [Informes de análisis](#informes-de-análisis).
* [Conclusiones](#conclusiones).
* [Referencias bibliográficas](#referencias-bibliográficas).

---

## Planteamiento del problema

La dispepsia es un conjunto de síntomas originados en la parte alta del aparato digestivo: dolor o ardor en la boca del estómago (epigastrio), sensación de llenura después de comer, saciedad precoz, náuseas, distensión abdominal y eructos frecuentes. Es un motivo muy común de consulta y, aunque rara vez es grave, deteriora la calidad de vida, la concentración y el rendimiento académico.

Los estudiantes universitarios forman un grupo expuesto a varios factores que podrían favorecer estos síntomas: horarios de comida irregulares, saltarse el desayuno, cenas tardías, comidas rápidas y ultraprocesados, consumo de café y bebidas energéticas, estrés académico, poco sueño, uso de antiinflamatorios no esteroideos (AINE), tabaco y alcohol. Para estudiarlos se necesita saber cuántos estudiantes presentan síntomas dispépticos de forma frecuente, qué hábitos se asocian con tenerlos y cuántos participantes harían falta en un estudio real.

Este proyecto responde esas preguntas con una **base de datos simulada de 500 estudiantes universitarios**, que registra características sociodemográficas, antropometría, estilo de vida, hábitos alimentarios, consumo de alimentos y bebidas, ocho síntomas dispépticos (con frecuencia, intensidad e interferencia en la vida diaria) y antecedentes clínicos. Se usa una base simulada con fines académicos, para practicar el flujo completo de un análisis estadístico: descripción, cálculo de muestra, pruebas de bondad de ajuste, pruebas de hipótesis y correlación.

**Pregunta de investigación:** ¿qué hábitos y características se asocian con una mayor frecuencia y carga de síntomas dispépticos en estudiantes universitarios?

## Objetivos de investigación

### Objetivo general

Describir los síntomas dispépticos en una muestra simulada de 500 estudiantes universitarios y analizar su asociación con el estrés, el sueño, los hábitos alimentarios, el consumo de cafeína, el uso de AINE, el tabaco, el alcohol y otras características de los participantes.

### Objetivos específicos

1. Describir mediante tablas de frecuencias y medidas de tendencia central y dispersión las características de la muestra, los hábitos y los síntomas.
2. Estimar la prevalencia de síntomas centrales semanales (síntomas al menos una vez por semana).
3. Calcular el tamaño de muestra y el poder estadístico necesarios para replicar el estudio con datos reales.
4. Evaluar si las variables numéricas siguen una distribución normal y si las proporciones observadas coinciden con las esperadas.
5. Comparar las horas de sueño y el puntaje de síntomas entre grupos según el nivel de estrés, la cena tardía, el uso de AINE, el consumo de café y el género.
6. Evaluar la asociación entre los síntomas centrales semanales y el estrés, la cena tardía, el desayuno, el uso de AINE, el tabaco, el alcohol, el género y el índice de masa corporal (IMC).
7. Medir la correlación entre el puntaje de síntomas, las horas de sueño, las comidas por día, el tiempo de comida, la edad, el IMC y la actividad física.

### Hipótesis de trabajo

* Un mayor nivel de estrés se asocia con más síntomas dispépticos y con menos horas de sueño.
* La cena tardía frecuente y omitir el desayuno se asocian con mayor frecuencia de síntomas centrales semanales.
* El uso frecuente de AINE se asocia con mayor frecuencia de síntomas.
* Dormir menos horas se correlaciona con un mayor puntaje de síntomas.

## Metodología estadística

### Diseño y datos

* **Diseño:** estudio transversal con datos simulados.
* **Muestra:** 500 estudiantes universitarios (18 a 34 años), con ciclos académicos del 1 al 14 (1.º a 7.º año).
* **Archivo de datos:** `data_sintomas_dispepticos_completo.csv` (CSV con codificación UTF-8, comillas en el texto y una fila por participante; 80 columnas).
* **Generación:** la base es simulada (la columna `Origen_Datos` vale "Simulado" en las 500 filas). Las relaciones entre variables dependen de cómo se programó la simulación, por lo que los hallazgos sirven como ejercicio demostrativo y **no como evidencia epidemiológica real**.

### Definiciones operativas

| Concepto | Definición |
|---|---|
| Sin síntomas centrales | Puntaje de síntomas centrales igual a 0 |
| Síntomas centrales ocasionales | Síntomas presentes, pero con frecuencia menor a una vez por semana |
| Síntomas centrales semanales | Síntomas centrales al menos una vez por semana (`SX_Resultado_Sintomas_Centrales_Semanales` = Sí) |
| Síntoma presente | Frecuencia distinta de "Nunca" |
| Síntoma frecuente | Frecuencia de "1 o más veces por semana" o "Diariamente o casi diariamente" |
| Signos de alarma | Presencia de algún signo de alarma clínica (`SX_Signos_Alarma` = Sí) |
| Cena tardía frecuente | Cena tardía 5 o más veces por semana |
| Estrés alto | Estrés percibido "Alto" o "Muy alto" |
| Uso frecuente de AINE | Una o más veces por semana |
| IMC | Peso (kg) dividido entre la talla (m) al cuadrado; categorías: bajo peso, normal, sobrepeso y obesidad |

### Herramientas

* **R 4.6** y **RStudio**.
* **Quarto** para los informes (`.qmd`).
* Paquetes: `rio` y `here` (carga de datos) y `epiR` (tamaño de muestra y poder). El resto del análisis usa funciones de R base.

### Plan de análisis

| Objetivo | Técnica | Función en R |
|---|---|---|
| Describir variables categóricas | Frecuencias absolutas y relativas | `table()`, `prop.table()` |
| Describir variables numéricas | Media, mediana, moda, desviación estándar, varianza, rango, rango intercuartílico, coeficiente de variación | `mean()`, `median()`, `sd()`, `var()`, `IQR()`, `quantile()` |
| Tamaño de muestra de una prevalencia | Muestreo aleatorio simple | `epi.sssimpleestb()` |
| Tamaño de muestra y poder en casos y controles | Estudio no pareado | `epi.sscc()` |
| Tamaño de muestra para comparar medias | Dos grupos independientes | `epi.sscomps()` |
| Normalidad | Prueba de Shapiro-Wilk | `shapiro.test()` |
| Proporciones observadas contra esperadas | Chi-cuadrado de bondad de ajuste | `chisq.test(x, p)` |
| Comparar dos medias (normal) | Prueba t de Welch | `t.test()` |
| Comparar tres o más medias (normal) | ANOVA y prueba post hoc de Tukey | `aov()`, `TukeyHSD()` |
| Comparar grupos sin normalidad | Wilcoxon y Kruskal-Wallis | `wilcox.test()`, `kruskal.test()` |
| Asociación entre categóricas | Chi-cuadrado de independencia | `chisq.test(tabla)` |
| Correlación | Spearman (principal) y Pearson | `cor()`, `cor.test()` |

### Criterios de decisión

* Nivel de significancia de 0.05 (se rechaza H₀ si p < 0.05).
* Intervalos de confianza al 95 %.
* Poder estadístico de 80 % para los cálculos de muestra.
* Se usan pruebas paramétricas solo cuando la variable cumple la normalidad (prueba de Shapiro-Wilk con p ≥ 0.05). En caso contrario se usan pruebas no paramétricas.
* En las tablas de contingencia con frecuencias esperadas menores a 5 los resultados se interpretan con cautela.

## Diccionario de variables

La base tiene 80 variables. Los nombres llevan un prefijo que indica el bloque temático: `SD_` (sociodemográficas), `AN_` (antropometría), `EV_` (estilo de vida), `HA_` (hábitos alimentarios), `CA_` (consumo de alimentos y bebidas), `SX_` (síntomas) y `AC_` (antecedentes clínicos).

### Identificación y origen

| Variable | Descripción | Tipo | Valores o unidad |
|---|---|---|---|
| `ID_Participante` | Código del participante | Identificador | EST-001 a EST-500 |
| `Origen_Datos` | Origen de la base | Categórica nominal | Simulado |

### Características sociodemográficas (7)

| Variable | Descripción | Tipo | Valores o unidad |
|---|---|---|---|
| `SD_Genero` | Género | Categórica nominal | Femenino, Masculino |
| `SD_Edad` | Edad en años cumplidos | Numérica continua | 18 a 34 años |
| `SD_Ciclo_Academico` | Ciclo académico en curso | Numérica discreta | 1 a 14 |
| `SD_Anio_Academico` | Año académico | Categórica ordinal | 1er año a 7mo año |
| `SD_Procedencia` | Lugar de procedencia | Categórica nominal | Ciudad sede, Otra ciudad o región, Extranjero |
| `SD_Vive_Con` | Con quién vive | Categórica nominal | Con familiares, Con compañeros, pensión o residencia, Solo(a) |
| `SD_Trabaja_Actualmente` | Trabaja además de estudiar | Categórica binaria | Sí, No |

### Antropometría (4)

| Variable | Descripción | Tipo | Valores o unidad |
|---|---|---|---|
| `AN_Peso_kg` | Peso | Numérica continua | Kilogramos (36 a 109) |
| `AN_Talla_cm` | Talla | Numérica continua | Centímetros (142 a 185) |
| `AN_IMC` | Índice de masa corporal | Numérica continua | kg/m² (15.8 a 38.1) |
| `AN_Categoria_IMC` | Categoría del IMC | Categórica ordinal | Bajo peso, Normal, Sobrepeso, Obesidad |

### Estilo de vida (6)

| Variable | Descripción | Tipo | Valores o unidad |
|---|---|---|---|
| `EV_Uso_AINE` | Frecuencia de uso de antiinflamatorios (AINE) | Categórica ordinal | Nunca, Menos de 1 vez al mes, 1 o más veces al mes, 1 o más veces por semana, Diariamente o casi diariamente |
| `EV_Tabaco` | Consumo de tabaco | Categórica nominal | Nunca, Ex consumidor, Consumidor actual |
| `EV_Alcohol` | Frecuencia de consumo de alcohol | Categórica ordinal | Nunca, Menos de 1 vez al mes, 1 o más veces al mes, 1 o más veces por semana, Diariamente o casi diariamente |
| `EV_Estres` | Nivel de estrés percibido | Categórica ordinal | Muy bajo, Bajo, Moderado, Alto, Muy alto |
| `EV_Horas_Sueno` | Horas de sueño por noche | Numérica continua | Horas (3.5 a 10.0) |
| `EV_Actividad_Fisica_Dias_Semana` | Días de actividad física por semana | Numérica discreta | 0 a 7 días |

### Hábitos alimentarios (9)

| Variable | Descripción | Tipo | Valores o unidad |
|---|---|---|---|
| `HA_Comidas_Por_Dia` | Número de comidas al día | Numérica discreta | 1 a 8 |
| `HA_Desayuno` | Frecuencia con que desayuna | Categórica ordinal | Nunca, 1 a 2, 3 a 4, 5 a 6 veces por semana, Diariamente |
| `HA_Almuerzo` | Frecuencia con que almuerza | Categórica ordinal | Igual que `HA_Desayuno` |
| `HA_Cena` | Frecuencia con que cena | Categórica ordinal | Igual que `HA_Desayuno` |
| `HA_Horario_Regular` | Regularidad del horario de comidas | Categórica ordinal | Nunca, Rara vez, A veces, Casi siempre, Siempre |
| `HA_Tiempo_Comer_min` | Tiempo que dedica a comer | Numérica continua | Minutos (4 a 49) |
| `HA_Velocidad_Comer` | Velocidad al comer | Categórica ordinal | Lenta, Moderada, Rápida |
| `HA_Comer_Fuera_Casa` | Frecuencia de comer fuera de casa | Categórica ordinal | Nunca, 1 a 2, 3 a 4, 5 a 6 veces por semana, Diariamente |
| `HA_Cena_Tardia` | Frecuencia de cena tardía | Categórica ordinal | Igual que `HA_Comer_Fuera_Casa` |

### Consumo de alimentos y bebidas (14)

Todas estas variables son categóricas ordinales con los valores *Nunca, 1 a 2, 3 a 4, 5 a 6 veces por semana* y *Diariamente*, salvo `CA_Tazas_Cafeina_Dia`.

| Variable | Descripción |
|---|---|
| `CA_Picantes` | Consumo de alimentos picantes |
| `CA_Fritos` | Consumo de fritos |
| `CA_Ricos_En_Grasas` | Consumo de alimentos ricos en grasas |
| `CA_Comidas_Rapidas` | Consumo de comidas rápidas |
| `CA_Ultraprocesados` | Consumo de ultraprocesados |
| `CA_Bebidas_Carbonatadas` | Consumo de bebidas carbonatadas |
| `CA_Jugos_Industrializados` | Consumo de jugos industrializados |
| `CA_Frutas` | Consumo de frutas |
| `CA_Verduras` | Consumo de verduras |
| `CA_Fibra` | Consumo de alimentos con fibra |
| `CA_Lacteos` | Consumo de lácteos |
| `CA_Bebidas_Energeticas` | Consumo de bebidas energéticas |
| `CA_Cafe_Cafeina` | Consumo de café u otras bebidas con cafeína |
| `CA_Tazas_Cafeina_Dia` | Tazas con cafeína por día (numérica discreta, 0 a 6) |

### Síntomas dispépticos (29)

Se evalúan **8 síntomas**: dolor epigástrico, ardor epigástrico, náuseas, plenitud posprandial, saciedad precoz, distensión abdominal, eructos frecuentes y regurgitación ácida. Cada síntoma tiene tres variables con el patrón `SX_<Síntoma>_<Dimensión>` (24 en total):

| Dimensión | Descripción | Tipo | Valores |
|---|---|---|---|
| `_Frecuencia` | Frecuencia del síntoma | Categórica ordinal | Nunca, Menos de 1 vez al mes, 1 o más veces al mes, 1 o más veces por semana, Diariamente o casi diariamente |
| `_Intensidad` | Intensidad del síntoma | Categórica ordinal | Leve, Moderada, Intensa; "No aplica" si la frecuencia es "Nunca" |
| `_Interferencia` | Interferencia con las actividades diarias | Categórica ordinal | Ninguna, Leve, Moderada, Marcada; "No aplica" si la frecuencia es "Nunca" |

Variables resumen de síntomas:

| Variable | Descripción | Tipo | Valores o unidad |
|---|---|---|---|
| `SX_Numero_Sintomas` | Número de síntomas presentes (de los 8) | Numérica discreta | 0 a 8 |
| `SX_Puntaje_Sintomas_Centrales` | Puntaje de síntomas centrales | Numérica discreta | 0 a 15 |
| `SX_Categoria_Sintomas_Centrales` | Categoría según los síntomas centrales | Categórica ordinal | Sin síntomas centrales, Síntomas centrales ocasionales, Síntomas centrales semanales |
| `SX_Resultado_Sintomas_Centrales_Semanales` | Presencia de síntomas centrales semanales | Categórica binaria | Sí, No |
| `SX_Signos_Alarma` | Presencia de signos de alarma | Categórica binaria | Sí, No |

### Antecedentes clínicos (9)

| Variable | Descripción | Tipo | Valores |
|---|---|---|---|
| `AC_Gastritis` | Antecedente de gastritis | Categórica nominal | Ausencia de diagnóstico, Diagnóstico médico confirmado, Referido por el participante, Sospecha personal, Desconocido |
| `AC_Dispepsia` | Antecedente de dispepsia | Categórica nominal | Igual que `AC_Gastritis` |
| `AC_Reflujo_Gastroesofagico` | Antecedente de reflujo gastroesofágico | Categórica nominal | Igual que `AC_Gastritis` |
| `AC_Ulcera_Peptica` | Antecedente de úlcera péptica | Categórica nominal | Igual que `AC_Gastritis` |
| `AC_Helicobacter_Pylori` | Antecedente de infección por *H. pylori* | Categórica nominal | Igual que `AC_Gastritis` |
| `AC_Evaluacion_Medica_Gastrointestinal` | Última evaluación médica gastrointestinal | Categórica ordinal | Nunca evaluado, Hace más de 12 meses, En los últimos 12 meses |
| `AC_Uso_Antiacidos` | Uso de antiácidos | Categórica ordinal | No, Ocasional, Frecuente, No recuerda |
| `AC_Uso_IBP` | Uso de inhibidores de la bomba de protones | Categórica nominal | No, Con indicación médica, Automedicación, No recuerda |
| `AC_Antecedentes_Familiares` | Antecedentes familiares de enfermedad gástrica | Categórica nominal | Sí, No, Desconocido |

**Variables desenlace:** `SX_Resultado_Sintomas_Centrales_Semanales` (categórica) y `SX_Puntaje_Sintomas_Centrales` (numérica).\
**Variables de síntomas:** las 24 variables `SX_<Síntoma>_<Dimensión>` y `SX_Numero_Sintomas`.\
**Variables explicativas:** `EV_Estres`, `EV_Horas_Sueno`, `EV_Uso_AINE`, `EV_Tabaco`, `EV_Alcohol`, `HA_Desayuno`, `HA_Cena_Tardia`, `HA_Velocidad_Comer`, `CA_Cafe_Cafeina`, `AN_IMC`, `SD_Genero` y `SD_Edad`.\
Las variables `SD_Procedencia`, `SD_Vive_Con` y `AC_*` se incluyen en la base y solo se exploraron de forma complementaria.

## Informes de análisis

| Archivo | Contenido |
|---|---|
| `01_muestra_potencia_dispepsia.qmd` | Cálculo de tamaño de muestra y poder estadístico |
| `02_prueba_ajuste_dispepsia.qmd` | Pruebas de bondad de ajuste (Shapiro-Wilk y chi-cuadrado) |
| `03_descriptivo_hipotesis_correlacion_dispepsia.qmd` | Tablas de frecuencias, tendencia central, dispersión, pruebas de hipótesis y correlación |
| `pdf_tablas/` | Una tabla en PDF por cada resultado |
| `graficos/` | Gráficos: barras, histogramas, dispersión, cajas y líneas |

### Resultados principales

**Descripción de la muestra**

* Participan 288 mujeres (57.6 %) y 212 varones (42.4 %); la edad promedio es de 21.5 años (desviación estándar de 2.8).
* El IMC promedio es de 23.7 kg/m²: 58.0 % normal, 30.6 % sobrepeso, 6.0 % bajo peso y 5.4 % obesidad.
* Las horas de sueño tienen un promedio de 6.58 horas (desviación estándar de 1.13) y la mediana del puntaje de síntomas centrales es de 3 (rango intercuartílico de 1 a 6).
* El 87.6 % (438 de 500) presenta al menos un síntoma dispéptico; los más frecuentes son la distensión abdominal (58.0 %), los eructos frecuentes (52.0 %) y la plenitud posprandial (50.0 %).
* El 33.6 % (168 de 500) tiene síntomas centrales semanales, el 42.6 % ocasionales y el 23.8 % no presenta síntomas centrales.
* El 3.4 % (17 de 500) refiere algún signo de alarma.

**Tamaño de muestra y poder**

* Para estimar la prevalencia de síntomas centrales semanales (33.6 %, error relativo de 20 %) se necesitan 190 participantes.
* Para detectar un OR de 2.08 entre cena tardía frecuente y síntomas centrales semanales (exposición de 26.5 % en los controles), con 80 % de poder, se necesitan unos 132 casos y 132 controles.
* Para detectar una diferencia de 0.40 horas de sueño entre dos grupos (desviación estándar de 1.12) se necesitan unos 123 participantes por grupo.
* Con 100 casos y 100 controles el poder sería de aproximadamente 68 %, y con 168 casos y 168 controles, de aproximadamente 89 %.

**Bondad de ajuste**

* El tiempo que dedican a comer sigue una distribución normal (Shapiro-Wilk, p = 0.192).
* Las horas de sueño, la edad, el IMC, el número de síntomas y el puntaje de síntomas no son normales (p < 0.001).
* La prevalencia de síntomas centrales semanales (33.6 %) no difiere de una referencia ilustrativa del 30 % (chi-cuadrado = 3.09; p = 0.079).
* La distribución por género (57.6 % de mujeres) difiere de una proporción igual de 50 % (chi-cuadrado = 11.55; p < 0.001).

**Pruebas de hipótesis**

| Comparación | Resultado | Valor p |
|---|---|---|
| Horas de sueño según estrés alto o muy alto (Wilcoxon) | Mediana de 6.5 h con estrés alto o muy alto y 7.0 h con los demás niveles; medias de 6.33 y 6.73 h | < 0.001 |
| Horas de sueño según nivel de estrés (Kruskal-Wallis) | Media de 7.02 h con estrés muy bajo, 6.63 con bajo, 6.68 con moderado, 6.41 con alto y 6.17 con muy alto | < 0.001 |
| Puntaje de síntomas según estrés alto o muy alto (Wilcoxon) | Mediana de 4 con estrés alto o muy alto y 2 con los demás | < 0.001 |
| Puntaje de síntomas según cena tardía frecuente (Wilcoxon) | Mediana de 4 con cena tardía 5 o más veces por semana y 2 con menor frecuencia | < 0.001 |
| Puntaje de síntomas según uso de AINE (Kruskal-Wallis) | Mediana de 2 en quienes nunca los usan y de 3 a 4.5 en los demás grupos | 0.005 |
| Puntaje de síntomas según consumo de café (Kruskal-Wallis) | Mediana de 4 con consumo diario y de 2 a 3 con los demás | 0.002 |
| Puntaje de síntomas según género (Wilcoxon) | Mediana de 3 en mujeres y 2 en varones; sin diferencia | 0.833 |
| Puntaje de síntomas según categoría de IMC (Kruskal-Wallis) | Sin diferencia | 0.417 |
| Síntomas semanales y estrés alto o muy alto (chi-cuadrado) | 44.2 % frente a 27.1 % | 0.0001 |
| Síntomas semanales y cena tardía frecuente (chi-cuadrado) | 45.0 % con cena tardía 5 o más veces por semana frente a 28.2 % | 0.0003 |
| Síntomas semanales y desayuno (chi-cuadrado) | 72.0 % en quienes nunca desayunan (n = 25) y 28.0 % en quienes desayunan a diario | < 0.001 |
| Síntomas semanales y uso frecuente de AINE (chi-cuadrado) | 45.7 % con uso semanal o mayor frente a 31.6 % | 0.029 |
| Síntomas semanales y tabaco (chi-cuadrado) | 49.1 % en consumidores actuales y 31.7 % en quienes nunca fumaron | 0.036 |
| Síntomas semanales y alcohol (chi-cuadrado) | 24.7 % en quienes nunca beben, con valores más altos en los demás grupos | 0.028 |
| Síntomas semanales y género (chi-cuadrado) | 35.4 % en mujeres y 31.1 % en varones; sin asociación | 0.365 |
| Síntomas semanales y categoría de IMC (chi-cuadrado) | Sin asociación | 0.634 |

**Correlaciones (Spearman)**

| Par de variables | Coeficiente | Valor p |
|---|---|---|
| Puntaje de síntomas y número de síntomas | 0.89 | < 0.001 |
| Puntaje de síntomas y comidas por día | -0.15 | < 0.001 |
| Puntaje de síntomas y horas de sueño | -0.12 | 0.006 |
| Puntaje de síntomas y tiempo de comida | -0.10 | 0.030 |
| Puntaje de síntomas y edad | 0.09 | 0.045 |
| Horas de sueño y días de actividad física | 0.09 | 0.037 |
| Puntaje de síntomas y actividad física | -0.07 | 0.109 |
| Puntaje de síntomas y IMC | -0.04 | 0.438 |

## Conclusiones

1. Cerca de un tercio de la muestra (33.6 %) presenta síntomas centrales semanales, y casi 9 de cada 10 estudiantes (87.6 %) tienen al menos un síntoma dispéptico. Las molestias más frecuentes son la distensión abdominal, los eructos y la plenitud posprandial.
2. Un mayor nivel de estrés se asocia con más síntomas: los síntomas semanales son más frecuentes con estrés alto o muy alto (44.2 % frente a 27.1 %), y el puntaje aumenta de forma gradual con el nivel de estrés.
3. Los estudiantes con estrés alto o muy alto duermen unos 0.40 horas menos (cerca de 24 minutos) que los demás. El promedio general de sueño (6.58 horas) está por debajo de las 7 horas que se recomiendan para adultos.
4. La cena tardía frecuente (45.0 % frente a 28.2 %) y no desayunar (72 % en quienes nunca desayunan) se asocian con más síntomas semanales; la asociación con el desayuno se basa en solo 25 estudiantes que nunca desayunan.
5. El uso frecuente de AINE, el consumo diario de café y el consumo actual de tabaco se asocian con mayores puntajes o proporciones de síntomas, pero las diferencias son moderadas y deben confirmarse en datos reales.
6. El género, el IMC y los antecedentes familiares no mostraron asociación con los síntomas centrales semanales.
7. Las correlaciones del puntaje de síntomas con las horas de sueño, las comidas por día y el tiempo de comida son débiles (entre -0.10 y -0.15). La correlación alta con el número de síntomas (0.89) es esperable porque ambas variables se construyen con los mismos síntomas.
8. Para replicar el estudio con datos reales se necesitarían unos 132 casos y 132 controles para detectar la asociación entre cena tardía y síntomas semanales con 80 % de poder.

### Limitaciones

* La base es **simulada** y las relaciones entre variables dependen de la programación de la simulación, por lo que los resultados no se pueden generalizar a una población real de estudiantes.
* El diseño transversal permite describir asociaciones, pero no demostrar causa y efecto; por ejemplo, el estrés podría ser causa o consecuencia de los síntomas.
* Los síntomas y los hábitos son autorreferidos y no se confirmaron con evaluación médica ni con pruebas diagnósticas. Los signos de alarma y los antecedentes clínicos no sustituyen una valoración clínica.
* Se hicieron muchas comparaciones sin ajustar por comparaciones múltiples, por lo que los valores p cercanos a 0.05 (tabaco, alcohol, AINE) deben interpretarse con cautela.
* Algunas categorías tienen pocos participantes (por ejemplo, 25 estudiantes que nunca desayunan o 20 que consumen alcohol a diario), lo que da estimaciones poco precisas.
* Los análisis son bivariados; no se ajustó por variables de confusión (por ejemplo, el estrés con el sueño y la cena tardía).
* La prevalencia de referencia del 30 % usada en el chi-cuadrado es ilustrativa; en un estudio real debe tomarse de un estudio previo en población similar.

## Referencias bibliográficas

1. Stanghellini V, Chan FKL, Hasler WL, Malagelada JR, Suzuki H, Tack J, et al. Gastroduodenal disorders. Gastroenterology. 2016;150(6):1380-92.
2. Ford AC, Mahadeva S, Carbone MF, Lacy BE, Talley NJ. Functional dyspepsia. Lancet. 2020;396(10263):1689-702.
3. Ford AC, Marwaha A, Sood R, Moayyedi P. Global prevalence of, and risk factors for, uninvestigated dyspepsia: a meta-analysis. Gut. 2015;64(7):1049-57.
4. Moayyedi PM, Lacy BE, Andrews CN, Enns RA, Howden CW, Vakil N. ACG and CAG clinical guideline: management of dyspepsia. Am J Gastroenterol. 2017;112(7):988-1013.
5. Hirshkowitz M, Whiton K, Albert SM, Alessi C, Bruni O, DonCarlos L, et al. National Sleep Foundation's sleep time duration recommendations: methodology and results summary. Sleep Health. 2015;1(1):40-3.
6. Shapiro SS, Wilk MB. An analysis of variance test for normality (complete samples). Biometrika. 1965;52(3-4):591-611.
7. R Core Team. R: A language and environment for statistical computing. Vienna: R Foundation for Statistical Computing; [citado 2026 dic 4]. Disponible en: https://www.R-project.org/
8. Stevenson M, Sergeant E. epiR: Tools for the Analysis of Epidemiological Data. Paquete de R. Disponible en: https://CRAN.R-project.org/package=epiR
9. Quarto. Sistema de publicación científica y técnica de código abierto. Disponible en: https://quarto.org/

> Las referencias están en formato Vancouver. Verifica los datos de cada una y ajústalas al estilo que pida tu curso (Vancouver o APA).
