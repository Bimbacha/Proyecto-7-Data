# Proyecto-7-Data
Analizador de sentimiento y frecuencia de reseñas (NLP)


Nivel: Intermedio / Alto

OBJETIVO DE NEGOCIO
Procesar opiniones escritas por clientes para medir el nivel general de satisfacción y detectar las
palabras que más se repiten.

QUÉ DEBE HACER TU CÓDIGO (GUÍA DE TRABAJO)
Normalizar texto: Convertir cada reseña a minúsculas, eliminar signos de puntuación (., ,, !, :) y dividir las
frases en palabras sueltas.
Clasificar sentimiento: Comparar las palabras de cada reseña contra las listas de referencia
(palabras_positivas y palabras_negativas) para etiquetar la opinión como Positiva, Negativa o
Neutra/Mixta.
Contar frecuencias: Construir un diccionario que cuente cuántas veces aparece cada palabra clave en todo
el conjunto de reseñas.

DATASET SIMULADO (PYTHON PURO)
palabras_positivas = ["excelente", "rapido", "bueno", "genial", "recomiendo",
"perfecto", "amable"]
palabras_negativas = ["lento", "malo", "pesimo", "roto", "caro", "demora", "horrible"]
resenas = [
"El envio fue super rapido y el producto llego perfecto!",
"Pesimo servicio, el paquete llego roto y con mucha demora.",
"Buen producto, aunque un poco caro para lo que ofrece.",
"Excelente atencion, el personal fue muy amable. Lo recomiendo!",
"Horrible experiencia: lento, malo y nadie responde.",
"El producto es bueno y rapido de instalar, pero el soporte es lento.",
"Todo genial, volveria a comprar sin dudarlo."
]
