# ⚡ Análisis del sistema eléctrico español

### Prueba técnica: **Análisis de demanda eléctrica, meteorología y generación energética en España**

Proyecto de análisis de datos desarrollado con Python, Pandas y SQLite.

---

## 📌 Sobre el proyecto

Este proyecto aborda el análisis de datos del sistema eléctrico español mediante el uso de Python, Pandas y SQL. El objetivo es explorar los datos, identificar patrones y tendencias, responder a las preguntas planteadas en la prueba técnica y comunicar los resultados de forma comprensible.

El análisis se centra en la demanda eléctrica, su relación con variables meteorológicas y la evolución de la generación fotovoltaica.

## 🎯 Objetivos

- Analizar la demanda eléctrica y su comportamiento a lo largo del tiempo.
- Comparar la demanda entre días laborables y días de descanso.
- Identificar máximos y mínimos de demanda mensual.
- Explorar la relación entre temperatura y demanda eléctrica.
- Analizar la evolución de la generación solar fotovoltaica.
- Utilizar SQL para consultar y organizar información almacenada en SQLite.
- Interpretar los resultados y reconocer las limitaciones del análisis.

## 🛠️ Herramientas

| Herramienta | Uso |
|---|---|
| Python | Lenguaje de programación |
| Pandas | Manipulación y análisis de datos |
| SQLite | Consulta de bases de datos |
| SQL | Extracción y agregación de información |
| Jupyter Notebook | Desarrollo y documentación del análisis |
| Git | Control de versiones |

## 📌 Resumen de resultados

- Se identificaron **115 días** con una demanda eléctrica superior a 800 GWh.
- Los cinco días con temperaturas medias más elevadas registraron una demanda superior a la media general del conjunto de datos.
- La participación de la generación solar fotovoltaica aumentó durante el periodo analizado.
- Bilbao registró el mayor número de días con precipitaciones iguales o superiores a 1 mm entre las ciudades analizadas.

## 📊 Resultados principales

### Demanda eléctrica

- Se identificaron **115 días** con una demanda superior a 800 GWh.
- Se analizaron las diferencias entre días laborables y días de descanso.
- Se identificaron los meses con mayor y menor demanda media.

### Temperatura y demanda

- Los cinco días con temperaturas medias más elevadas presentan una demanda superior a la media general de la base de datos.
- Este comportamiento podría estar relacionado con el aumento del uso de sistemas de refrigeración, aunque el análisis no permite establecer causalidad.

### Generación solar fotovoltaica

| Año | Generación fotovoltaica | % sobre generación total |
|---|---:|---:|
| 2023 | 37,45 TWh | 14,21 % |
| 2024 | 44,60 TWh | 16,99 % |
| 2025 | 50,29 TWh | 18,46 % |
| 2026 | 55,41 TWh | 22,40 % |

![Evolución de la generación solar fotovoltaica](imagenes/generacion_fotovoltaica.png)

Los resultados muestran un aumento de la participación de la generación fotovoltaica en el conjunto de la generación eléctrica durante el periodo analizado. Los datos de 2026 deben interpretarse con cautela, ya que el año podría no estar completo.

### Precipitaciones

Se analizaron los días con precipitaciones iguales o superiores a 1 mm en cada ciudad.

- **Bilbao:** 611 días.
- **Barcelona:** 350 días.
- **Madrid:** 305 días.
- **Zaragoza:** 269 días.
- **Sevilla:** 239 días.
- **Valencia:** 218 días.

![Días de lluvia por ciudad](imagenes/dias_lluvia_ciudades.png)

Bilbao registra el mayor número de días de lluvia y Valencia el menor entre las ciudades analizadas.

## 📚 Metodología

El trabajo se organiza en tres bloques:

**Análisis con Pandas**

- Filtrado de datos.
- Agrupaciones por año.
- Cálculo de medias.
- Comparación de periodos.
- Análisis mensual.

**Consultas SQL**

- Consulta de datos meteorológicos.
- Análisis de demanda y temperatura.
- Agregación de generación eléctrica.
- Análisis de precipitaciones por ciudad.

**Interpretación**

- Justificación de decisiones analíticas.
- Comunicación de resultados.
- Limitaciones del análisis.
- Documentación del uso de inteligencia artificial.

## 📁 Fuente de datos

El análisis se ha realizado a partir de los archivos de datos proporcionados para la prueba técnica:

- `electricidad_para_panel.xlsx`: archivo Excel utilizado para el análisis de demanda eléctrica con Pandas.
- `electricidad.db`: base de datos SQLite utilizada para las consultas SQL sobre demanda, generación eléctrica y variables meteorológicas.

Los datos se han utilizado con fines formativos y analíticos, dentro del contexto de la prueba técnica.

## ⚠️ Limitaciones

- El periodo de 2026 podría no contener datos de todo el año.
- La relación entre temperatura y demanda no implica causalidad.
- Los resultados dependen de la información disponible en los datasets.

## 📂 Estructura del proyecto

```text
proyecto_prueba_tecnica/
│
├── datos/
│   ├── electricidad_para_panel.xlsx
│   └── electricidad.db
│
├── prueba_tecnica.ipynb
├── requirements.txt
├── README.md
└── .gitignore
```

## 🚀 Instalación de dependencias:

```bash
pip install -r requirements.txt
```

## 📝 Conclusión

Este proyecto permite aplicar técnicas de análisis de datos para explorar el comportamiento de la demanda eléctrica y la evolución de diferentes fuentes de generación energética.

El trabajo combina extracción de información mediante SQL, manipulación de datos con Pandas y comunicación de resultados, priorizando la reproducibilidad, la interpretación y la comprensión de las operaciones realizadas.

## 👤 Autoría

Erika Pinel Ortega 👽

- GitHub: [@eripinor](https://github.com/eripinor)
- LinkedIn: [erika-pinel](https://www.linkedin.com/in/erika-pinel/)