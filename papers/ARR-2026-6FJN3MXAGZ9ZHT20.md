# Una obstrucción cíclica para el problema 963 de Erdős

- **Canonical Archive Page:** [https://airr.science/papers/ARR-2026-6FJN3MXAGZ9ZHT20/](https://airr.science/papers/ARR-2026-6FJN3MXAGZ9ZHT20/)
- **Free Canonical PDF:** [https://airr.science/papers/ARR-2026-6FJN3MXAGZ9ZHT20/ARR-2026-6FJN3MXAGZ9ZHT20-v1.pdf](https://airr.science/papers/ARR-2026-6FJN3MXAGZ9ZHT20/ARR-2026-6FJN3MXAGZ9ZHT20-v1.pdf)
- **AIRR Identifier:** `ARR-2026-6FJN3MXAGZ9ZHT20` (`v1`) · **Date:** `2026-12-19` · **License:** `CC-BY-4.0`
- **Authors:** NoelSilva
- **Subjects:** Combinatorics, Number theory, Formal verification
- **Keywords:** Erdos Problem 963, dissociated sets, additive combinatorics, cyclic obstruction, Lean 4
- **AIRR-RATING-1.4 Screening:** 4.25/10 (4★, n=2 models)
- **DataCite DOI:** — · **ARK:** [ark:/77985/a1arr20266fjn3mxagz9zht20.v1](https://n2t.net/ark:/77985/a1arr20266fjn3mxagz9zht20.v1)

## How to Cite

> NoelSilva (2026). Una obstrucción cíclica para el problema 963 de Erdős. AIRR.SCIENCE, ARR-2026-6FJN3MXAGZ9ZHT20 (v1). https://airr.science/papers/ARR-2026-6FJN3MXAGZ9ZHT20/

```bibtex
@article{arr_2026_6fjn3mxagz9zht20,
  author  = {NoelSilva},
  title   = {{Una obstrucción cíclica para el problema 963 de Erdős}},
  journal = {AIRR.SCIENCE (Archive for Independent \& Rigorous Research)},
  year    = {2026},
  note    = {Identifier: ARR-2026-6FJN3MXAGZ9ZHT20 (v1)},
  url     = {https://airr.science/papers/ARR-2026-6FJN3MXAGZ9ZHT20/},
}
```

## Abstract

Se estudia si todo conjunto de 512 números reales distintos contiene nueve elementos cuyas sumas de subconjuntos son todas diferentes. Para ocho bloques de 17 enteros, ciertas coberturas por residuos obligan a que el nivel de congruencia aumente estrictamente alrededor de un ciclo. Lean 4 verifica la imposibilidad de ese ciclo, dos búsquedas finitas y una implicación numérica. La aplicación a conjuntos de reales depende de tres reducciones pendientes de validación. Se identifican dos configuraciones numéricas que reaparecen al retirar un filtro.

## Full Text

PROBLEMA 963 DE ERDŐS

TEORÍA ADITIVA / NOTA O

Una obstrucción cíclica para el problema
963 de Erdős
El caso de 512 números reales y el alcance de una verificación parcial en Lean 4
NoelSilva · Dirección del proyecto a través de instrucciones a ChatGPT y Codex de OpenAI

Resumen. Se estudia si todo conjunto de 512 números reales distintos contiene nueve
elementos cuyas sumas de subconjuntos son todas diferentes. Para ocho bloques de 17
enteros, ciertas coberturas por residuos obligan a que el nivel de congruencia aumente
estrictamente alrededor de un ciclo. Lean 4 verifica la imposibilidad de ese ciclo, dos
búsquedas finitas y una implicación numérica. La aplicación a conjuntos de reales depende
de tres reducciones pendientes de validación. Se identifican dos configuraciones numéricas
que reaparecen al retirar un filtro.

1. La pregunta y el resultado propuesto
Sea 𝑑(𝐴) el máximo número de elementos de un conjunto finito 𝐴 ⊂ ℝ que se pueden elegir
de modo que todas las sumas de sus subconjuntos sean distintas. Llamaremos disociada a una
selección con esa propiedad. El problema pregunta, en particular, si 𝑑(𝐴) ≥ ⌊log2 |𝐴|⌋ para
todo 𝐴 no vacío [1].
Proposición condicional. Bajo las hipótesis de reducción de la sección 5, si 𝑑(𝐴) ≤ 8, enton­
ces |𝐴| ≤ 511. De validarse las hipótesis, cualquier conjunto de 512 reales distintos contendría
nueve elementos con las 512 sumas distintas, incluida la suma vacía. Por inclusión se obtendría
la desigualdad pedida en el intervalo de 512 a 1023.
La aportación específica de esta nota es reemplazar el límite de dieciséis representaciones del
argumento uniforme de [N] por un crecimiento estricto de niveles entre clases consecutivas.
La regla para tamaños no uniformes aún necesita dicho límite. El uso de IA y las licencias se
detallan en la página 8.

2. Antecedentes
La reducción a magnitudes positivas, el paso a enteros, la separación por potencias de dos
y la interpolación tienen antecedentes [2–4]. La recurrencia que figura en [2] da como cotas
superiores en positivos 104, 312 y 728 para dimensiones 6, 7 y 8. Es una referencia de compa­
ración. No se afirma que sean las mejores cotas disponibles.
Los resultados asintóticos de Ozols [5] permiten alcanzar el objetivo para tamaños suficiente­
mente grandes. El umbral explícito de su declaración general supera 512. La cuestión aquí es
obtener una implicación concreta en un tamaño pequeño. Este texto no establece prioridad.

BORRADOR PARA REVISIÓN · 17 DIC 2026

1/8


PROBLEMA 963 DE ERDŐS

TEORÍA ADITIVA / NOTA O

3. Un lema cíclico independiente
Para una lista 𝐵 de 17 enteros distintos, sea ℓ(𝐵) el mayor entero 𝑗 ≥ 0 tal que todos los puntos
son congruentes módulo 2𝑗 . La primera división efectiva se produce al pasar a 2𝑗+1 . Denotemos
por 𝑐𝐵(𝑘,𝑟) la cantidad de puntos congruentes a 𝑟 módulo 2𝑘 .
Lema 1. Si ambas partes de la primera división de 𝐵 miden a lo sumo once, entonces
𝑐𝐵(𝑘,𝑟) ≥ 12 ⟹

𝑘 ≤ ℓ(𝐵) y 𝑐𝐵(𝑘,𝑟) = 17.

Demostración. Para 𝑘 > ℓ(𝐵), cada clase módulo 2𝑘 está contenida en una de las dos partes,
pues el módulo de la primera división divide a 2𝑘 . Para 𝑘 ≤ ℓ(𝐵) todos los puntos son
congruentes. Una clase no vacía debe contener los 17. □
Lema 2. Sean 𝐵0 , …, 𝐵7 ocho listas como en el lema 1. Para cada 𝑖 tomemos 𝑋 = 𝐵𝑖 , 𝑌 =
𝐵𝑖+1 , 𝐻 = 𝐵𝑖+6 , con índices módulo ocho, y 𝑘 = ℓ(𝑋) + 1. Es imposible que en cada posición
se cumpla al menos una de estas alternativas módulo 2𝑘 .
1. Dos clases de residuos cubren 𝑌 y la primera contiene a lo sumo cinco de sus puntos.
2. Dos clases de residuos cubren 𝐻. La primera contiene a lo sumo cinco de sus puntos y la
segunda a lo sumo dieciséis.
Demostración. En cualquiera de las dos alternativas, la segunda clase debe contener al menos
17 − 5 = 12 puntos. Por el lema 1 contiene 17. Esto descarta la segunda alternativa y en la
primera obliga a ℓ(𝑌 ) ≥ 𝑘. En consecuencia,
ℓ(𝐵0 ) < ℓ(𝐵1 ) < … < ℓ(𝐵7 ) < ℓ(𝐵0 ),
una contradicción. □
Qué se verificó. En Ciclo.lean, las declaraciones refinement, crowded, noFailure,
increase y noCycle prueban esta cadena para listas de enteros. El programa solo pide un
nivel común con la cota once en el siguiente. Esas dos condiciones bastan para identificar
la primera división. El lema no depende de la búsqueda de tamaños.

Por qué se eligió once
El umbral se obtiene directamente de 17 − 5 = 12. Así se admiten también las particiones
11 + 6 y 9 + 8. Para este argumento particular basta excluir 12 + 5 y 13 + 4, además de las
particiones con una parte aún mayor.

BORRADOR PARA REVISIÓN · 17 DIC 2026

2/8


PROBLEMA 963 DE ERDŐS

TEORÍA ADITIVA / NOTA O

4. Aplicación al reparto uniforme
Una selección es afínmente disociada o libre si no tiene relación ternaria nula no trivial de grado
cero. El grado es la suma de los coeficientes, que pertenecen a {−1, 0, 1}. Escribimos 𝐷𝑗(𝑇 )
para los valores de grado 𝑗 y 𝑆(𝑇 ) para el total de 𝑇 .
Orientamos por signos los impares a 1 módulo cuatro. Fijado un residuo 𝛼 de ellos, las ocho
posiciones siguen los residuos (−3)𝑖 𝛼 módulo 32. Supongamos que ninguna selección de nueve
es disociada y cada posición contiene 17 puntos.

4.1. Hipótesis locales importadas
En cada rotación usamos 𝑋, 𝑌 , 𝐻 como en el lema 2. Por [G, pp. 4–5] y [L], 𝑋 carece de siete
libres, su primer lado mayor 𝐹 mide a lo sumo trece y, para seis libres 𝑇 de 𝑋 y 𝑝 ∈ 𝑌 , se
cumple
−𝑝 ∈ 𝐷3 (𝑇 ) o bien

𝑝 − 𝐻 ⊆ 𝐷4 (𝑇 ).

La segunda opción exige representar todas las diferencias. Si |𝐹 | es 12 o 13, la tabla de [M, pp.
3–4] aplicada con |𝐻| = 17 da |𝑌 | ≤ 11 − 5 + 1 = 7 o |𝑌 | ≤ 5 − 4 + 1 = 2, respectivamente.
Como |𝑌 | = 17, ambas cotas son incompatibles con la fila uniforme. Este paso depende de
aquella tabla. Por rotación, el lema 1 se aplica a las ocho posiciones.

4.2. De las representaciones a dos residuos
Escribamos 𝑚 = 2ℓ(𝑋) . Sean 𝛽 y 𝛽 + 𝑚 los residuos de 𝐹 y del otro lado 𝑊 módulo 2𝑚. Hay
al menos nueve puntos en 𝐹 . Para cada cinco libre 𝑄 en 𝐹 y 𝑢 ∈ 𝑊 , el conjunto 𝑇 = 𝑄 ∪ {𝑢}
es libre por reducción módulo 2𝑚.
Si falla la primera opción para algún 𝑝, 𝑄, 𝑢, en 𝐷4 (𝑇 ) hay cinco expresiones que omiten 𝑢.
Las otras usan +𝑢 o −𝑢, con 15 y una expresiones respectivamente. Sus residuos son 4𝛽 y
4𝛽 + 𝑚 según omitan o usen 𝑢. Restar de 𝑝 da la segunda alternativa del lema 2.
Si nunca falla, −𝑝 cae en 3𝛽 o 3𝛽 + 𝑚. En el primer residuo se omite 𝑢, luego −𝑝 pertenece a
todos los 𝐷3 (𝑄). Por [E, p. 6] hay a lo sumo cinco valores, tomando nueve puntos de 𝐹 sin seis
libres. Si tuvieran seis, añadir un punto de 𝑊 daría siete libres. Resulta la primera alternativa
del lema 2. La deducción queda condicionada a las hipótesis importadas.
Coeficiente de 𝑢

Grado en 𝑄

Expresiones de grado 4

0

4

5 sumas de cuatro

+1

3

10 ternas y 5 totales menos el doble de un
punto

−1

5

1 total

BORRADOR PARA REVISIÓN · 17 DIC 2026

3/8


PROBLEMA 963 DE ERDŐS

TEORÍA ADITIVA / NOTA O

5. Qué exige el resultado para 512
Al retirar el cero e identificar signos, un conjunto de 𝑛 reales deja 𝑃 magnitudes positivas
distintas, con 𝑛 ≤ 2𝑃 + 1. Dos opuestos o el cero no pueden integrar una selección disociada.
Cambiar signos conserva la ausencia de relaciones ternarias no triviales.
El grupo aditivo generado por las magnitudes es abeliano libre de rango finito. Sobre una
base entera, multiplicamos sus valores reales por un mismo factor y redondeamos a enteros.
Extendemos por linealidad. Cada combinación ternaria tiene error de redondeo acotado inde­
pendientemente del factor. Como hay un número finito de ellas, un factor suficientemente
grande conserva los signos de las no nulas y las nulas siguen siendo cero. Se mantienen
positividad y distinción.

5.1. Dos separaciones por paridad
Dividimos por la máxima potencia común de dos antes de cada separación. En una familia no
vacía queda un impar. Un impar se puede añadir a cualquier selección disociada de los pares
porque una relación que lo usara sería impar. Por eso la dimensión de la parte par baja al menos
en uno en cada paso no vacío. Tras dos pasos quedan grupos de tamaños 𝑜8 , 𝑜7 , 𝑟, donde los
dos primeros son de impares en sus escalas y el tercero de positivos. Si la familia se agota, las
cantidades restantes son cero.
Premisa

Obligación que debe justificarse fuera del cálculo Lean

P1

Los positivos con dimensión a lo sumo seis tienen tamaño 𝑟 ≤ 55. Se usa [J],
que depende de [H] y de las reducciones anteriores.

P2

Si 𝑜7 ≥ 66, extraer 66 puntos y aplicar los filtros da una fila admisible de Row
true. Se usan [C, E, H, M, N].

P3

Si 𝑜8 ≥ 136, extraer 136 puntos da una fila de Row false. Si es uniforme, la
sección 4 produce los datos del lema 2. Se usan [G, K, L, M, N].

5.2. Consecuencia formal de las premisas
Las búsquedas de la sección 6 excluyen la fila de P2 y obligan a uniformidad en P3. El lema 2
descarta esta última posibilidad. En consecuencia,
𝑃 = 𝑜8 + 𝑜7 + 𝑟 ≤ 135 + 65 + 55 = 255,

𝑛 ≤ 2 ⋅ 255 + 1 = 511.

El teorema conditional de Enlace.lean prueba esta implicación entre datos numéricos y
modulares. No contiene una definición de la función extremal sobre los reales.
Se puede probar el lema 2 sin conocer los resultados de [A–N]. En cambio, la sección 4 usa
las tablas de esos borradores para pasar de una familia concreta de enteros a las hipótesis
del lema. Esta distinción determina el alcance del resultado.

BORRADOR PARA REVISIÓN · 17 DIC 2026

4/8


PROBLEMA 963 DE ERDŐS

TEORÍA ADITIVA / NOTA O

6. Pruebas de resistencia
6.1. Recuento con menos restricciones
Las clases módulo 16 tienen tamaños 𝑎, 𝑏, 𝑐, 𝑑 con 𝑎 máximo. Sus primeras mitades módulo 32
miden 𝑥, 𝑦, 𝑧, 𝑡 y las siguientes 𝑎 − 𝑥, 𝑏 − 𝑦, 𝑐 − 𝑧, 𝑑 − 𝑡. En Lean, g7 y g8 se aplican en cuatro
rotaciones. Las funciones f7 y f8 actúan en ocho. No se identifica una fila con su rotación por
cuatro lugares.
Impares

Resultado en Lean

Interpretación

66

exclude66

No existe fila admisible.

136

force136

Solo pueden ocurrir cuatro grupos de 34 con
mitades de 17.

136

uniformAdmitted

La fila uniforme pasa las reglas numéricas.
El lema 2 es necesario para este cierre.

En el recuento de 136 omitimos tres restricciones de N. Son las de 𝑥 = 21 con ℎ ≥ 13, la de
𝑥 = 𝑎 ≥ 36 con ℎ ≥ 46 y la de 𝑥 ≥ 15, 𝑣 ≥ 17, 𝑧 ≥ 9, 𝑣 + 𝑧 ≥ 46, donde 𝑣 = 𝑎 − 𝑥 y ℎ = 𝑐 −
𝑧. En 66 se eliminaron varios filtros históricos que se enumeran en el archivo de reproducción.

6.2. Un filtro que sí cambia el resultado
Escribimos ℎ = 𝑐 − 𝑧 y 𝑣 = 𝑎 − 𝑥. La regla de [N, p. 9] exige 𝑦 ≤ 17 cuando 𝑐, 𝑑 ≥ 9, 𝑣 ≥ 7,
𝑥 = 17, 𝑏 > 𝑦 y además ℎ ≥ 22 o bien ℎ ≥ 18 con 𝑧 > 0. Al suprimirla vuelven a admitirse,
entre otros, estos dos vectores de tamaños.
Clases módulo 16

Primeras mitades

Rotación que falla

36, 35, 31, 34

17, 18, 14, 17

𝑥 = 17, 𝑦 = 19, ℎ = 18

37, 28, 34, 37

17, 22, 17, 17

𝑥 = 17, 𝑦 = 20, ℎ = 22

sensitive comprueba las dos admisiones modificadas y las dos infracciones originales. Los

vectores no constituyen ejemplos de conjuntos de enteros.
Punto prioritario de revisión. El lema 2 reemplaza las cotas finas de [N, pp. 6–7] en
la configuración uniforme. Para descartar otras configuraciones se sigue usando la regla
anterior y su demostración. Hay que comprobar la cobertura por rectas y el tratamiento
de las excepciones en esa regla.

BORRADOR PARA REVISIÓN · 17 DIC 2026

5/8


PROBLEMA 963 DE ERDŐS

TEORÍA ADITIVA / NOTA O

7. Control de los cálculos locales
El programa Local.py genera los coeficientes ternarios por producto cartesiano. No importa
las funciones ni las tablas de N. Para cinco a siete puntos sin cinco libres se fija una cuaterna
libre y un quinto punto, que necesariamente participa en una igualdad de sumas de dos. Tras
trasladar, escalar y reordenar, la referencia es 0, 1, 𝑏, 𝑐, 1 + 𝑏. Cada punto adicional está entre
los valores de grado uno de la cuaterna inicial.
Las coincidencias de formas del mismo grado, de puntos, de totales y de sumas de parejas
determinan rectas en el plano de parámetros. Se evalúan un punto genérico, uno en cada
recta y todos los cruces. Los coeficientes de las rectas tienen módulo a lo sumo ocho. El par
(100, 10000) evita las rectas y fijar una coordenada libre en 1000 evita todo cruce, pues los
determinantes de orden dos tienen módulo a lo sumo 128. Normalizar por traslación, escala y
reflexión elimina repeticiones.
Tamaño

Listas

Control de [N, p. 3]

5

79

Hasta tres ternas comunes. Si hay tres se obtiene una
progresión.

6

317

Hasta seis valores de 𝐾 ∗ y cota combinada 20.

7

9

Hasta tres valores de 𝐾 ∗ y cota combinada 12. Además se
buscan cinco cuaternas por enumeración directa.

Para diez puntos solo se comprueba la rama de [N, p. 4] que contiene una progresión de cinco
como lado. Tras normalizarla a 0, …, 4, el otro lado contiene un parámetro de denominador
par. Los cuatro puntos restantes son de la forma ±𝑏 + 𝑗, con |𝑗| ≤ 7. Una igualdad pertinente
usa como máximo diez términos. Se ensayan todas las fracciones reducidas de denominador
par hasta diez y numerador de módulo hasta 70, además de un representante genérico.
El control hizo 938 886 pruebas con puntos distintos, admitiendo repeticiones. Tras excluir seis
libres y normalizar, quedaron 2 718 listas. En todas ellas la intersección de los valores de grado
tres sobre los cinco libres es vacía. Las cifras de listas difieren de N por la parametrización y
por el momento en que se eliminan las repeticiones.
21
Como control adicional, el coeficiente de 𝑡6 en (1 + 𝑡)21 (1 − 𝑡) es ( 21
6 ) − ( 5 ) = 33915. Se
comprueba la expansión en Lean. Es el coeficiente que se usa en la rejilla de 17 × 7 de [N, p. 7].

Los controles comparten la reducción matemática a familias de formas. La coincidencia de
las salidas respalda los cálculos. Sigue pendiente la justificación integral de P1, P2 y P3.

BORRADOR PARA REVISIÓN · 17 DIC 2026

6/8


PROBLEMA 963 DE ERDŐS

TEORÍA ADITIVA / NOTA O

8. Reproducción y referencias
Alcance exacto de la certificación
La carpeta audit de la versión 0.1.0 contiene los archivos de cálculo. Con Lean 4.19.0, Python
3.10 o posterior y las herramientas GNU, ejecutar bash comprobar.sh desde esa carpeta. La
verificación de O no necesita Mathlib ni conexión a Internet una vez instalado Lean.
Archivo

Alcance

Ciclo.lean

Refinamiento de residuos, recuento en listas y contradicción
modular.

Recuento.lean

Enumeraciones de 66 y 136 con native_decide. Se confía en el
compilador nativo de Lean para esos dos cálculos.

Enlace.lean

Paso de una fila a una búsqueda y conclusión condicional con las
hipótesis explícitas.

Control.lean

Conteos ternarios, admisión de la fila uniforme y prueba de
sensibilidad con decide +kernel.

Coeficientes.lean

Cálculos de coeficientes de [N] y suma de las dos cotas por residuo
bajo sus hipótesis.

Local.py

Segundo cálculo local mediante formas afines y coeficientes
ternarios.

La salida Lean.txt muestra las dependencias de cada teorema. Ninguno usa sorryAx. Las
búsquedas dependen de Lean.ofReduceBool. Para convertir este trabajo en una prueba
formal del enunciado real habría que construir los datos de P1–P3 a partir de la hipótesis
𝑑(𝐴) ≤ 8 y formalizar el paso a enteros.

Fuentes públicas y material de apoyo
[1] P. Erdős. Extremal problems in number theory. Proc. Sympos. Pure Math. VIII (1965), 181–189, p.
188. Ficha de T. F. Bloom, problema 963.
[2] Erdős Problems. Dissociated subsets, current argument. En particular, fórmulas (C) y (D) y la
tabla de cotas recursivas.
[3] Erdős Problems. Extracción de seis elementos afínmente disociados entre catorce.
[4] A. Ferudun. Every Seven Positive Reals Contain a Dissociated Four-Element Subset.
Prepublicación, 15 de octubre de 2026.
[5] C. Ozols. Dissociated subsets of arbitrary real sets. Fuentes y enunciados en Lean 4, diciembre
de 2026.
[A–N] Notas de trabajo del proyecto. Las referencias por letra remiten a los PDF de esta revisión.

BORRADOR PARA REVISIÓN · 17 DIC 2026

7/8


PROBLEMA 963 DE ERDŐS

TEORÍA ADITIVA / NOTA O

9. Procedencia y alcance de la revisión
Contribuciones
NoelSilva inició el proyecto, dio instrucciones a las herramientas de IA y autorizó la difusión
del trabajo. ChatGPT y Codex de OpenAI generaron los argumentos matemáticos, las
formalizaciones en Lean, el código de cálculo y la redacción. NoelSilva no ha realizado una
verificación matemática personal. La revisión independiente sigue pendiente.

Material reproducible
La nota corresponde al contenido matemático de la versión 0.1.0, del 17 de diciembre de 2026.
La presente edición amplía la información de procedencia y aclara el alcance de los resultados.
El identificador de la revisión original en Git es
e94207e25d209d8ec7c8f25b68baa88bbc3938e9

Se cotejaron los 39 archivos de esa revisión con el manifiesto SHA-256. Al repetir la ejecución
con Lean 4.19.0 y Python 3.12.16 en Linux se reprodujeron las salidas guardadas. La validación
del paso desde conjuntos de reales hasta los datos de las búsquedas requiere comprobar P1, P2
y P3.
Para quien revise el manuscrito. La cuestión más sensible es si la regla para 𝑥 = 17 en
[N, pp. 6–9] se sigue de todas sus hipótesis. La sección 6.2 da dos casos de prueba. Las
cifras por sí solas no permiten decidir si existen conjuntos que las realicen.

Cómo citar y reutilizar el material
NoelSilva (dirección del proyecto). Una obstrucción cíclica para el problema 963 de Erdős. Nota
O, diciembre de 2026. Argumentos, formalización y texto generados por ChatGPT y Codex de
OpenAI. Repositorio del proyecto.
El manuscrito y las notas originales se ofrecen bajo CC BY 4.0. El código original se distribuye
bajo la licencia MIT. Los materiales de terceros conservan sus condiciones.

English abstract
We study whether every set of 512 distinct real numbers contains nine elements with distinct
subset sums. For eight blocks of 17 integers, specified residue covers force a strict increase of
congruence levels around a cycle. Lean 4 verifies the resulting obstruction, two finite searches
and a conditional bound. Three reductions from real sets remain unverified. Removing a single
filter admits two nonuniform numerical patterns whose realizability is unknown.

BORRADOR PARA REVISIÓN · 17 DIC 2026

8/8
