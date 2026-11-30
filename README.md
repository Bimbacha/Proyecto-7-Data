#  Sentiment Analysis & Review Mining

### Proyecto 07 | Natural Language Processing (NLP)

Análisis de sentimiento y extracción de palabras clave en opiniones de clientes mediante Python.

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![NLP](https://img.shields.io/badge/Field-NLP-purple)
![Status](https://img.shields.io/badge/Status-In%20Progress-orange)
![Level](https://img.shields.io/badge/Level-Intermediate-blue)

---

##  Descripción del proyecto

Este proyecto desarrolla un analizador básico de opiniones de clientes (*Customer Reviews Sentiment Analysis*) utilizando técnicas de procesamiento de lenguaje natural (NLP).

El objetivo es transformar reseñas escritas en información útil para evaluar la satisfacción del cliente, identificar tendencias y detectar los aspectos positivos y negativos de una experiencia de compra.

##  Objetivos de negocio

- Medir el sentimiento general de las opiniones de clientes.
- Clasificar las reseñas según su polaridad.
- Identificar palabras positivas y negativas recurrentes.
- Extraer información que facilite la interpretación de la experiencia del cliente.

##  Metodología

El análisis se organiza en tres etapas principales:

**1. Normalización del texto**
- Conversión a minúsculas.
- Eliminación de signos de puntuación.
- Tokenización o división del texto en palabras.

**2. Clasificación del sentimiento**

Comparación de las palabras de cada reseña con dos diccionarios de referencia:
- Palabras positivas.
- Palabras negativas.

La clasificación se realiza mediante el balance entre coincidencias positivas y negativas.

**3. Análisis de frecuencias**

Conteo de las palabras clave presentes en el conjunto de reseñas para identificar los términos más repetidos.

##  Dataset

Se utiliza un conjunto de siete reseñas simuladas en español que representan distintas experiencias de compra y atención al cliente.

Las listas de referencia contienen términos como:

| Positivas | Negativas |
|---|---|
| excelente | horrible |
| rápido | lento |
| bueno | malo |
| genial | pésimo |
| recomiendo | caro |
| perfecto | roto |
| amable | demora |

##  Tecnologías y herramientas

- **Python:** lenguaje de programación.
- **NLP:** procesamiento de lenguaje natural.
- **Python puro:** manipulación de cadenas, listas, bucles y diccionarios.

##  Resultados esperados

El programa permitirá obtener:
- Clasificación individual de cada reseña.
- Distribución general de sentimientos.
- Frecuencia de aparición de palabras clave.
- Identificación de términos asociados a la satisfacción e insatisfacción.

##  Limitaciones

Este primer enfoque utiliza un sistema de clasificación basado en palabras clave (*lexicon-based approach*).

No utiliza modelos de aprendizaje automático ni comprende el contexto semántico, la ironía o las negaciones. Por tanto, sus resultados deben interpretarse como una aproximación inicial al análisis de sentimiento.

##  Próximas mejoras

- Implementar el conteo de frecuencias.
- Mejorar la normalización lingüística.
- Diferenciar opiniones neutras y mixtas.
- Incorporar visualizaciones de resultados.
- Explorar bibliotecas especializadas en NLP.

---

**Autora:** Noemí Montero  
**Proyecto:** Data Analysis Portfolio  
**Área:** Data Analytics | Natural Language Processing
