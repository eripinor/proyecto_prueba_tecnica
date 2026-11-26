# Análisis del sistema eléctrico español

**Prueba técnica · Analista de datos · Erika Pinel Ortega**

*Python · Pandas · SQL · SQLite · Jupyter Notebook · Matplotlib*

![Generación solar fotovoltaica](imagenes/portada_electricidad.jpg)

---

## Resumen

Esta prueba técnica aborda el análisis del sistema eléctrico español a partir de datos de demanda eléctrica, generación y variables meteorológicas, utilizando Pandas para el tratamiento y análisis de datos y SQL para realizar consultas sobre una base de datos.

Entre los resultados obtenidos, se identificaron **115 días con una demanda superior a 800 GWh**, se observó un aumento de la participación de la generación fotovoltaica durante los años analizados y se comparó el número de días con precipitaciones entre seis ciudades.

El análisis permite identificar patrones y diferencias en los datos, aunque los resultados correspondientes a 2026 deben interpretarse con cautela, ya que el periodo podría no estar completo. Asimismo, las coincidencias observadas entre variables no permiten establecer relaciones causales.

## Resultados

### PARTE A · Análisis con Pandas

#### A1 · Días con demanda superior a 800 GWh

Se identificaron **115 días** en los que la demanda eléctrica superó los 800 GWh.

| Año | Número de días |
|---|---:|
| 2023 | 16 |
| 2024 | 10 |
| 2025 | 25 |
| 2026 | 64 |
| **Total** | **115** |

El mayor número de días por encima de este umbral se registra en 2026, aunque este periodo podría no contener datos de todo el año.

#### A2 · Demanda media en días laborables y de descanso

Se comparó la demanda media anual entre días laborables y días de descanso. También se calculó el porcentaje de disminución de la demanda en los días de descanso.

El análisis permite observar las diferencias en el comportamiento de la demanda según el tipo de día. Los cálculos y resultados detallados se presentan en el notebook.

#### A3 · Demanda media mensual

Se calcularon las medias de demanda por mes y año para identificar los valores extremos del periodo analizado.

| Resultado | Mes y año | Demanda media |
|---|---|---:|
| Máximo | Julio de 2026 | 814,83 GWh |
| Mínimo | Abril de 2023 | 610,56 GWh |

### PARTE B · Consultas SQL

#### B1 · Temperatura y demanda eléctrica

Se consultaron los cinco días con las temperaturas medias nacionales más elevadas y se comparó la demanda registrada en esas fechas con la demanda media general de la base de datos.

**Demanda media general: 693,18 GWh**

| Fecha | Temperatura media | Demanda |
|---|---:|---:|
| 16/08/2025 | 31,81 °C | 712,44 GWh |
| 17/08/2025 | 31,79 °C | 698,79 GWh |
| 23/08/2023 | 31,61 °C | 805,11 GWh |
| 11/08/2025 | 31,49 °C | 770,15 GWh |
| 29/06/2025 | 31,43 °C | 707,45 GWh |

Los cinco días seleccionados registraron una demanda superior a la media general. Este comportamiento podría estar relacionado con las necesidades de refrigeración, aunque los resultados no permiten establecer una relación causal.

#### B2 · Generación solar fotovoltaica

Se analizó la generación fotovoltaica anual, expresada en TWh, y su participación respecto a la generación eléctrica total.

| Año | Generación (TWh) | Participación |
|---|---:|---:|
| 2023 | 37,45 | 14,21 % |
| 2024 | 44,60 | 16,99 % |
| 2025 | 50,29 | 18,46 % |
| 2026* | 55,41 | 22,40 % |

![Evolución de la generación solar fotovoltaica](imagenes/generacion_fotovoltaica.png)

Se observa un incremento de la generación fotovoltaica y de su participación en la generación total durante el periodo analizado.

*2026 podría ser un periodo incompleto.*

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

La parte C, correspondiente al análisis mediante Excel/Power BI, no se ha desarrollado.

### PARTE D · Interpretación y resultado

#### D1 · Decisión

Durante el análisis decidí utilizar SQL para consultar y relacionar los datos meteorológicos con la demanda eléctrica. Esto me permitió obtener los días con temperaturas más elevadas y comparar sus valores de demanda con la media general. Separar las consultas de los análisis realizados con Pandas me permitió trabajar con cada herramienta de forma organizada y responder a las preguntas planteadas.

#### D2 · Resultado

La generación solar fotovoltaica ha aumentado su participación en el sistema eléctrico español durante el periodo analizado. En 2023 representaba el 14,21 % de la generación total, mientras que en 2026 alcanzaba el 22,40 % de los datos disponibles. Esto refleja un aumento de su peso en la generación eléctrica, aunque los datos de 2026 podrían no corresponder a un año completo.

#### D3 · Limitaciones

Una de las limitaciones del análisis es que los datos de 2026 podrían no abarcar el año completo, por lo que las comparaciones anuales deben interpretarse con cautela. Además, observar que los días más calurosos presentan una demanda superior a la media no permite establecer una relación causal. Sería necesario incorporar más variables y realizar un análisis más específico para comprobar esa relación.

#### D4 · Uso de inteligencia artificialcisión

Se ha utilizado inteligencia artificial como apoyo durante el desarrollo del proyecto para resolver dudas sobre código, consultas SQL, organización del análisis y documentación. Los resultados obtenidos se han contrastado con las salidas de las consultas, los datos y las comprobaciones realizadas en el notebook, utilizando la IA como herramienta de apoyo y no como sustituto del análisis.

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

- [Presentación de la prueba técnica](documentacion/presentacion_prueba_tecnica.pptx) — resumen visual del análisis, herramientas, resultados e interpretaciones.
- [Enunciado de la prueba](documentacion/enunciado_prueba.pdf) — documento de referencia con los requisitos de la prueba, si está autorizado compartirlo.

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
