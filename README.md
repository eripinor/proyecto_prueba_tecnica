# Análisis del sistema eléctrico español

**Prueba técnica · Analista de datos · Erika Pinel Ortega**

*Python | Pandas | SQL | SQLite | Jupyter Notebook | Matplotlib*

![Análisis del sistema eléctrico español](imagenes/portada_electricidad.png)

---

## Resumen

Esta prueba técnica analiza el sistema eléctrico español a partir de datos de demanda eléctrica, generación y variables meteorológicas, utilizando Pandas para el tratamiento así como análisis de datos y SQL para consultar una base de datos.

Entre los principales resultados, he podidio ideftificar **115 días con una demanda superior a 800 GWh**. También he podido observar que la demanda media fue entre un **13,6 % y un 14,4 % inferior en los días de descanso** respecto a los laborables. En el análisis de temperatura, solo uno de los cinco días más calurosos superó los 800 GWh de demanda. Por otra parte, la participación de la generación fotovoltaica aumentó del 14,21 % en 2023 al 18,46 % en 2025.

Los datos de 2026 muestran una participación fotovoltaica del 22,40 %, pero la serie solo llega al **15 de noviembre de 2026**, por lo que este resultado no es directamente comparable con los otros años completos.

## Resultados

### PARTE A · Análisis con Pandas

#### A1 · Días con demanda superior a 800 GWh

Se han identificado **115 días** en los que la demanda eléctrica superó los 800 GWh.

| Año | Número de días |
|---|---:|
| 2023 | 16 |
| 2024 | 10 |
| 2025 | 25 |
| 2026 | 64 |
| **Total** | **115** |

El mayor número de días por encima de este umbral se registra en 2026, aunque este periodo no está completo (solo hasta el 15 de noviembre).

#### A2 · Demanda media en días laborables y de descanso

| Año | Laborables (GWh) | Descanso (GWh) | Reducción en descanso |
|---|---:|---:|---:|
| 2023 | 707,72 | 605,50 | 14,4 % |
| 2024 | 710,06 | 612,02 | 13,8 % |
| 2025 | 732,49 | 633,23 | 13,6 % |
| 2026* | 749,86 | 643,03 | 14,2 % |

La demanda media fue inferior en los días de descanso en todos los años analizados.

*2026 contiene datos hasta el 15 de noviembre.*

#### A3 · Demanda media mensual

Se calcularon las medias de demanda por mes y año para identificar los valores extremos del periodo analizado.

| Resultado | Mes y año | Demanda media |
|---|---|---:|
| Máximo | Julio de 2026 | 814,83 GWh |
| Mínimo | Abril de 2023 | 610,56 GWh |

### PARTE B · Consultas SQL

#### B1 · Temperatura y demanda eléctrica

De los cinco días con temperaturas medias más elevadas, solo uno superó los 800 GWh de demanda: el 23/08/2023, con 805,1 GWh.

Tres de los cinco días coincidieron con el fin de semana y cuatro fueron en agosto. Al comparar los resultados, vemos que los días más calurosos no fueron necesariamente los de mayor demanda.

| Fecha | Tipo de día | Temperatura media | Demanda |
|---|---|---:|---:|
| 16/08/2025 | Sábado | 31,81 °C | 712,4 GWh |
| 17/08/2025 | Domingo | 31,79 °C | 698,8 GWh |
| 23/08/2023 | Laborable | 31,61 °C | 805,1 GWh |
| 11/08/2025 | Laborable | 31,49 °C | 770,2 GWh |
| 29/06/2025 | Domingo | 31,43 °C | 707,5 GWh |

#### B2 · Generación solar fotovoltaica

Se analizó la generación fotovoltaica anual, expresada en TWh, y su participación respecto a la generación eléctrica total.

| Año | Generación (TWh) | Participación |
|---|---:|---:|
| 2023 | 37,45 | 14,21 % |
| 2024 | 44,60 | 16,99 % |
| 2025 | 50,29 | 18,46 % |
| 2026* | 55,41 TWh | 22,40 % |

![Evolución de la generación solar fotovoltaica](imagenes/generacion_fotovoltaica.png)

La participación de la generación fotovoltaica aumentó del 14,21 % en 2023 al 18,46 % en 2025. Los datos de 2026 alcanzan el 22,40 %, pero corresponden únicamente al periodo comprendido hasta el 15 de noviembre.

#### B3 · Días de lluvia por ciudad

Se contabilizaron los días en los que se registró una precipitación igual o superior a 1 mm, agrupando los resultados por ciudad.

| Ciudad | Días de lluvia |
|---|---:|
| Bilbao | 611 |
| Barcelona | 350 |
| Madrid | 305 |
| Zaragoza | 269 |
| Sevilla | 239 |
| Valencia | 218 |

![Días de lluvia por ciudad](imagenes/dias_lluvia_ciudades.png)

Bilbao registra el mayor número de días de lluvia entre las ciudades analizadas, mientras que Valencia presenta el menor valor.

## Parte C

La parte C, correspondiente al análisis mediante Excel/Power BI, no se ha desarrollado en este proyecto.

### PARTE D · Interpretación y resultado

#### D1 · Decisión

Durante el análisis decidí utilizar SQL para consultar y relacionar los datos meteorológicos con la demanda eléctrica. Esto me permitió obtener los días con temperaturas más elevadas y comparar sus valores de demanda con la media general. Separar las consultas de los análisis realizados con Pandas me permitió trabajar con cada herramienta de forma organizada y responder a las preguntas planteadas.

#### D2 · Resultado

La generación solar fotovoltaica ha aumentado su participación en el sistema eléctrico español durante el periodo analizado. En 2023 representaba el 14,21 % de la generación total, mientras que en 2026 alcanzaba el 22,40 % de los datos disponibles. Esto refleja un aumento de su peso en la generación eléctrica, aunque los datos de 2026 podrían no corresponder a un año completo.

#### D3 · Limitaciones

En el análisis utilizamos una temperatura media nacional diaria, por lo que no podemos observar las diferencias entre regiones ni los cambios de demanda a lo largo del día. Con más tiempo, compararía la demanda con las temperaturas de distintas ciudades y estudiaría el consumo por horas.

#### D4 · Uso de inteligencia artificial

He utilizado la inteligencia artificial para resolver dudas de Python y SQL, entender errores y organizar la documentación del proyecto. 

Las consultas y el código las ejecuté en mi entorno de trabajo y los resultados los comprobé antes de incorporarlos al análisis.

## Datos utilizados

El análisis se ha realizado a partir de los archivos proporcionados para la prueba técnica y los archivos de origen conservados en el proyecto.

| Archivo | Descripción |
|---|---|
| `datos/crudo/` | Carpeta que contiene los archivos originales de origen. |
| `electricidad_para_panel.xlsx` | Archivo utilizado para el análisis de demanda eléctrica con Pandas. |
| `electricidad.db` | Base de datos SQLite utilizada para las consultas SQL sobre demanda, generación y variables meteorológicas. |

## Metodología y herramientas

**Python y Pandas**
- Filtrado de datos.
- Agrupaciones por año.
- Cálculo de medias.
- Comparación de tipos de día.
- Análisis mensual.

**SQL y SQLite**
- Consultas sobre datos meteorológicos.
- Comparación entre temperatura y demanda.
- Análisis de generación fotovoltaica.
- Agregación de precipitaciones por ciudad.

**Visualización**
- Matplotlib.
- Gráficos de evolución anual y comparación entre ciudades.

**Entorno de trabajo**
- Jupyter Notebook.
- Visual Studio Code.

## Cómo ejecutar el proyecto

Clonar el repositorio:

```bash
git clone https://github.com/eripinor/proyecto_prueba_tecnica.git
cd proyecto_prueba_tecnica
```

Crear un entorno virtual:

```bash
python -m venv .venv
```

Activar el entorno virtual en Windows:

```bash
.venv\\Scripts\\activate
```

Instalar las dependencias:

```bash
pip install -r requirements.txt
```

Abrir `prueba_tecnica.ipynb` en Jupyter Notebook o Visual Studio Code y ejecutar las celdas en orden.

## Documentación

- [Presentación de la prueba técnica](documentacion/presentacion_prueba_tecnica.pdf) — resumen visual del análisis, herramientas, resultados e interpretaciones.
- [Enunciado de la prueba](documentacion/enunciado_prueba.pdf) — documento de referencia con los requisitos de la prueba.

## Estructura del repositorio

```text
proyecto_prueba_tecnica/
│
├── imagenes/
│   ├── dias_lluvia_ciudades.png
│   └── generacion_fotovoltaica.png
│
├── datos/
│   ├── crudo/
│   ├── electricidad_para_panel.xlsx
│   └── electricidad.db
│
├── documentacion/
│   ├── presentacion_prueba_tecnica.pdf
│   └── enunciado_prueba.pdf
│
├── prueba_tecnica.ipynb
├── requirements.txt
├── README.md
└── .gitignore
```

- `imagenes/`: gráficos incluidos en la documentación.
- `datos/`: archivos utilizados para el análisis y datos originales.
- `datos/crudo/`: archivos originales de origen.
- `documentacion/`: presentación y enunciado de la prueba.
- `prueba_tecnica.ipynb`: notebook con el análisis y los resultados.
- `requirements.txt`: dependencias del proyecto.
- `.gitignore`: archivos excluidos del repositorio.

## Autoría

**Erika Pinel Ortega**

- [GitHub](https://github.com/eripinor)
- [LinkedIn](https://www.linkedin.com/in/erika-pinel/)
