# Método de la matriz

## Algoritmo del triángulo (método de la matriz)

La matriz entidad × entidad solo representa relaciones de dos en dos. Por eso una ternaria aparece en ella partida en tres casillas y forma el mismo triángulo que un ciclo de binarias. La matriz sirve para encontrar triángulos; este algoritmo sirve para decidir qué es cada uno.

### Pasos

![imagen-algoritmo](./img/diagrama-algoritmo.png)

1. **Construir la matriz con verbos.** En cada casilla se escribe el verbo (o la frase) de la relación, nunca una cruz. Si entre dos entidades hay dos relaciones distintas, se escriben las dos por separado en la misma casilla.
2. **Localizar los triángulos.** Un triángulo son tres entidades A, B, C con las casillas A–B, B–C y A–C ocupadas. Se apuntan todos.
3. **Primero, los triángulos de un solo hecho.** Para cada triángulo, intentar escribir **una sola frase-fila** que use las tres entidades y las tres casillas. Si se puede, las tres casillas son trozos del mismo hecho:
   1. ¿Alguna entidad queda determinada por **una sola** de las otras? → **Caso 4, falsa ternaria.** Quedan dos binarias: la que une la entidad dependiente con aquella de la que depende, y la otra pareja. La tercera casilla se borra.
   2. Si no, **prueba de datos**: inventar 3 o 4 filas, partir en binarias y volver a unir.
      - Salen filas espurias → **Caso 1, ternaria.** Se borran las tres casillas y se apunta una relación de grado 3. Sus cardinalidades se obtienen fijando dos entidades y contando la tercera.
      - No salen → **Caso 4.**
4. **Después, los triángulos de hechos distintos.** Con la matriz ya limpia, para cada triángulo que quede y para cada una de sus tres casillas, preguntar: ¿se deduce siempre de las otras dos?
   - Para que se deduzca, se cumplen las tres condiciones: se llega por el camino, el camino da una respuesta única (o exactamente el mismo conjunto si la relación es N:M) y significa lo mismo, sin excepciones en el enunciado.
   - Alguna casilla se deduce → **Caso 2, ciclo redundante.** Se borra esa casilla.
   - Ninguna se deduce → **Caso 3, ciclo no redundante.** Se mantienen las tres.
5. **Repasar.** Cada casilla borrada puede deshacer otros triángulos que la usaban: se tachan y no se analizan. El camino de un ciclo puede pasar por una ternaria ya resuelta.
6. **Tabla de hechos.** Pasar el resultado a una tabla con una fila por relación: nombre, frase-fila, entidades y grado. Esta tabla, no la matriz, es la que se convierte en el diagrama E/R.

**Por qué este orden:** si se buscan ciclos antes de resolver las ternarias, los tres trozos de una ternaria parecen un ciclo, y el alumno acaba borrando uno de ellos como "redundante". Es el error más frecuente con este método.

---

## Convenciones y pruebas de datos

Una sola regla sirve para las participaciones, las cardinalidades y la prueba de datos: **se fija lo que hay al otro lado y se cuenta cuántas ocurrencias de esta entidad pueden aparecer**.

### 1. Cómo leer los esquemas

| Elemento | Significado |
| --- | --- |
| (mín,máx) junto a una entidad | Cuántas ocurrencias de **esa** entidad se relacionan con **una** ocurrencia de la otra. En una ternaria: con **una pareja fija** de las otras dos |
| Tipo bajo el nombre del rombo (1:N, N:M, N:N:1) | Cardinalidad: se obtiene de los máximos de las participaciones |
| Rectángulo doble | Entidad débil |
| Rombo doble | Relación identificadora (une la débil con su dueña) |
| Rombo resaltado en color | Relación ternaria |
| Línea discontinua | Relación descartada por redundante (se dibuja solo para explicarla) |
| Atributo subrayado | Clave primaria |

### 2. La prueba de datos en 4 pasos

1. **Rellenar.** Se hace una tabla con una columna por entidad del triángulo (y otra por cada atributo de la relación). Se escriben 3 a 5 filas que cumplan el enunciado. Las filas tienen que tener **cruces**: cada valor de cada columna aparece al menos dos veces, combinado con valores distintos. Con datos sin repeticiones nunca salen filas espurias, aunque la relación sea ternaria.
2. **Partir.** Se eligen dos parejas de columnas que compartan una columna (la *columna común*). Para cada pareja se copian esas dos columnas y se eliminan las filas repetidas. Cada tabla resultante es una binaria.
3. **Recomponer.** Para cada fila de la primera binaria se buscan en la segunda todas las filas con el mismo valor en la columna común, y se escribe una fila por cada coincidencia.
4. **Comparar.** Si la tabla recompuesta tiene alguna fila que no estaba en la original, esa fila es **espuria**: la partición pierde información.

### 3. Cómo se rellenan los datos

Los datos se construyen a partir de las cardinalidades del enunciado. Los máximos **1** son límites que los datos no pueden romper; los máximos **N** son libertades que los datos tienen que aprovechar para crear cruces. Se hace siempre con el mismo patrón de tres filas.

**Paso A — Apuntar las restricciones de máximo 1.** Para cada pareja de entidades del triángulo, se pregunta: ¿una X tiene una sola Y? Solo importan las respuestas "sí". Por ejemplo, en G2-A: *un idioma tiene un solo profesor*.

**Paso B — Escribir el patrón de cruce** con tres entidades A, B y C:

| Fila | A | B | C | Qué aprovecha |
| --- | --- | --- | --- | --- |
| F1 | a1 | b1 | c1 | Punto de partida |
| F2 | a1 | b2 | c2 | El mismo A con otro B y otro C |
| F3 | a2 | b1 | c2 | El mismo B que F1 y el mismo C que F2 |

El patrón está pensado como una trampa: a1 está con b1 (F1), a1 está con c2 (F2) y b1 está con c2 (F3). Las tres parejas existen, pero la fila **a1–b1–c2 no**. Al partir en binarias, esa fila aparece en las tres particiones, y también al juntar las tres binarias.

**Paso C — Sustituir por nombres reales y comprobar cada fila** contra las restricciones de máximo 1:

- Si ninguna fila incumple nada, el patrón queda completo.
- Si una fila incumple una restricción, se corrige cambiando el valor que la incumple por el que obliga el enunciado.
- Las restricciones sobre una **pareja** (por ejemplo, "un alumno en un idioma tiene un solo profesor") nunca obligan a corregir, porque en el patrón ninguna pareja se repite.

**Paso D (opcional) — Añadir una o dos filas** para mostrar algún "varios" del enunciado que el patrón no enseña, por ejemplo un profesor que imparte dos idiomas.

**Qué dice el resultado**

| Al rellenar… | Al partir y recomponer… | Conclusión |
| --- | --- | --- |
| El patrón se completa sin corregir | Salen espurias en las tres particiones | Ternaria (caso 1) |
| Hubo que corregir una fila | La partición por la entidad que obliga a corregir es exacta | Dos binarias (caso 4): esa restricción dice cuáles |

La última comprobación es sobre la ternaria: **¿puede ser falsa en la realidad la fila trampa a1–b1–c2?** Si el enunciado obliga a que sea verdadera (los dos datos son independientes, como los idiomas que habla un empleado y sus aficiones), no hay un solo hecho y no es ternaria.

#### Ejemplo: el mismo patrón en G2-A y G2-B

A = Alumno, B = Idioma, C = Profesor.

| Fila | Alumno | Idioma | Profesor | G2-A (un idioma, un profesor) | G2-B (un idioma, varios profesores) |
| --- | --- | --- | --- | --- | --- |
| F1 | Luis | Inglés | Ana | ✓ | ✓ |
| F2 | Luis | Francés | Pedro | ✓ | ✓ |
| F3 | Eva | Inglés | Pedro | ✗ Inglés ya tiene a Ana: se corrige a Eva–Inglés–**Ana** | ✓ se permite |

- **G2-A:** el patrón no se puede completar. La restricción "idioma → un profesor" obliga a corregir, y por eso la partición con columna común Idioma es exacta. Dos binarias.
- **G2-B:** el patrón se completa. Al partir aparece Luis–Inglés–Pedro (la fila trampa), y puede ser falsa: Luis eligió a Ana para Inglés. Ternaria.

En cada ejercicio, la explicación de *Rellenar* indica qué restricciones se han usado y si el patrón se ha completado o se ha corregido.

### 4. Qué se concluye

- Con tres columnas hay **tres formas de partir**, una por cada posible columna común.
- Si **una** forma de partir recompone exactamente la tabla, no es ternaria. Esa partición indica qué dos binarias hay que quedarse.
- Es ternaria solo si **fallan las tres** (y también falla juntar las tres binarias).
- La partición que funciona es la que usa como columna común la entidad **de la que depende** la tercera. Una partición mal elegida da espurias aunque la relación no sea ternaria (se ve en G1 y G2-A).

---

## Resolucion de ejercicios paso a paso

### G1 — Biblioteca 

Una biblioteca municipal quiere gestionar sus préstamos. De cada libro se guarda el ISBN, título, autor y año de edición. La biblioteca tiene varios ejemplares de cada libro; los ejemplares se numeran 1, 2, 3… dentro de cada libro, y de cada uno se guarda su estado. Si un libro se da de baja del catálogo, se eliminan todos sus ejemplares. De los socios se guarda el número de carné, nombre, teléfono y dirección. Un socio puede llevarse muchos ejemplares y un ejemplar puede prestarse a muchos socios a lo largo del tiempo, aunque nunca a dos a la vez. Se quiere saber la fecha de préstamo y la de devolución.

<details>
<summary> <strong> Resolución </strong> </summary>

**Filtro previo (débiles).** "Los ejemplares se numeran 1, 2, 3… dentro de cada libro": el ejemplar 2 existe para cada ISBN, así que EJEMPLAR es débil por identificación. "Si un libro se da de baja, se eliminan sus ejemplares": también por existencia. Su clave es (isbn, num\_ejemplar).

**Paso 1 — Matriz con verbos**

|  | EJEMPLAR | SOCIO |
| --- | --- | --- |
| **LIBRO** | ① tiene (ejemplares numerados) | ② se lleva (un ejemplar de) |
| **EJEMPLAR** |  | ③ se presta a (fecha de préstamo y de devolución) |

**Paso 2 — Triángulos.** Uno: LIBRO–EJEMPLAR–SOCIO (①②③).

**Paso 3 — ¿Un solo hecho?** Frase-fila: *"El socio X se lleva el ejemplar Y del libro Z el día D"*. Usa las tres casillas, así que es un solo hecho. ¿Alguna entidad depende de una sola de las otras? **Sí: el libro depende solo del ejemplar.** Caso 4: se quedan ① (EJEMPLAR–LIBRO) y ③ (SOCIO–EJEMPLAR), y se borra ②.

### Prueba de datos

**1. Rellenar.** Con cruces: S1 y S2 se repiten, Quijote-1 se presta a dos socios y el Quijote tiene dos ejemplares.

**Cómo se ha rellenado** (A = Socio, B = Ejemplar, C = Libro). Restricción de máximo 1: *un ejemplar es de un solo libro*. Patrón: F1 S1–Quijote-1–Quijote, F2 S1–Lazarillo-1–Lazarillo, F3 S2–Quijote-1–**Lazarillo** ✗, porque Quijote-1 es del Quijote. Se corrige a S2–Quijote-1–Quijote. El patrón no se completa, así que la partición buena es la que usa el ejemplar como columna común. La fila de Quijote-2 se añade (paso D) para mostrar un libro con dos ejemplares.

| Socio | Ejemplar | Libro | Fecha préstamo |
| --- | --- | --- | --- |
| S1 | Quijote-1 | Quijote | 01/10 |
| S2 | Quijote-1 | Quijote | 15/10 |
| S1 | Quijote-2 | Quijote | 20/10 |
| S2 | Lazarillo-1 | Lazarillo | 20/10 |

**2. Partir por la columna común Ejemplar.** Se copian las columnas y se quitan repetidas:

| PRÉSTAMO: Socio | Ejemplar | Fecha |
| --- | --- | --- |
| S1 | Quijote-1 | 01/10 |
| S2 | Quijote-1 | 15/10 |
| S1 | Quijote-2 | 20/10 |
| S2 | Lazarillo-1 | 20/10 |

| EJEMPLAR: Ejemplar | Libro |
| --- | --- |
| Quijote-1 | Quijote |
| Quijote-2 | Quijote |
| Lazarillo-1 | Lazarillo |

(La fila Quijote-1–Quijote aparecía dos veces; se deja una.)

**3. Recomponer.** Cada fila de PRÉSTAMO encuentra **una sola** fila en EJEMPLAR con el mismo ejemplar, porque cada ejemplar tiene un único libro. Salen exactamente las 4 filas originales.

**4. Comparar.** Sin espurias: la partición no pierde nada. No es ternaria.

**Contraste: una partición mal elegida.** Si se parte por la columna común Libro, en (Socio, Libro) y (Libro, Ejemplar), al recomponer S1–Quijote se combina con Quijote-1 y con Quijote-2, y S2–Quijote también. Sale **S2–Quijote-2**, que es falsa. No significa que sea ternaria: significa que la columna común tiene que ser el ejemplar, porque es la entidad de la que depende el libro.

**Paso 5 — Fechas.** El mismo ejemplar se presta varias veces, así que fecha\_prestamo entra en la clave. Como un ejemplar nunca está con dos socios a la vez, (ejemplar, fecha) ya identifica el préstamo y el socio queda fuera de la clave.

**Paso 6 — Tabla de hechos**

| Relación | Frase-fila | Entidades | Grado | Cardinalidad |
| --- | --- | --- | --- | --- |
| TIENE | El libro X tiene el ejemplar número N | LIBRO, EJEMPLAR | 2 (identificadora) | 1:N |
| PRÉSTAMO | El socio X se lleva el ejemplar Y el día D | SOCIO, EJEMPLAR | 2 | N:M |

### Esquema E/R

![diagrama-G1](./img/G1.png)

Supuesto: todo libro del catálogo tiene al menos un ejemplar (1,N). Si se admiten libros sin ejemplares, la participación de EJEMPLAR pasa a (0,N).

</details>

###  G2 — Academia de idiomas

#### Versión A. 
Una academia ofrece varios idiomas. Cada idioma lo imparte un único profesor, y un profesor puede impartir varios idiomas. Los alumnos se matriculan en uno o varios idiomas. El alumno tendrá tantos profesores como idiomas curse.

<details>
<summary> <strong> Resolución </strong> </summary>

**Paso 1 — Matriz con verbos**

|  | IDIOMA | PROFESOR |
| --- | --- | --- |
| **ALUMNO** | ① se matricula en | ③ tiene como profesor |
| **IDIOMA** |  | ② lo imparte |

**Paso 2 — Triángulos.** Uno: ALUMNO–IDIOMA–PROFESOR (①②③).

**Paso 3 — ¿Un solo hecho?** Frase-fila: *"El alumno X cursa el idioma Y con el profesor Z"*. Es un solo hecho. ¿Alguna entidad depende de una sola de las otras? **Sí: el profesor depende solo del idioma** ("cada idioma lo imparte un único profesor"). Caso 4: se quedan ① y ②, y se borra ③.

#### Prueba de datos

**1. Rellenar.** Cruces: Luis y Eva cursan dos idiomas cada uno, Inglés tiene dos alumnos y Pedro imparte dos idiomas.

**Cómo se ha rellenado** (A = Alumno, B = Idioma, C = Profesor). Restricción de máximo 1: *un idioma tiene un solo profesor*. Es el ejemplo del apartado de convenciones: F3 Eva–Inglés–Pedro se corrige a Eva–Inglés–Ana. La fila Eva–Alemán–Pedro se añade (paso D) para mostrar que un profesor imparte varios idiomas.

| Alumno | Idioma | Profesor |
| --- | --- | --- |
| Luis | Inglés | Ana |
| Eva | Inglés | Ana |
| Luis | Francés | Pedro |
| Eva | Alemán | Pedro |

**2. Partir por la columna común Idioma** (la entidad de la que depende el profesor):

| MATRÍCULA: Alumno | Idioma |
| --- | --- |
| Luis | Inglés |
| Eva | Inglés |
| Luis | Francés |
| Eva | Alemán |

| IMPARTE: Idioma | Profesor |
| --- | --- |
| Inglés | Ana |
| Francés | Pedro |
| Alemán | Pedro |

**3. Recomponer.** Cada matrícula encuentra una sola fila en IMPARTE, porque cada idioma tiene un único profesor. Salen las 4 filas originales.

**4. Comparar.** Sin espurias. Dos binarias bastan.

**Contraste: partir por la columna común Alumno.** Con (Alumno, Profesor) = Luis–Ana, Luis–Pedro, Eva–Ana, Eva–Pedro y (Alumno, Idioma), al recomponer salen 8 filas:

| Alumno | Idioma | Profesor | ¿Original? |
| --- | --- | --- | --- |
| Luis | Inglés | Ana | ✓ |
| Luis | Inglés | Pedro | ✗ espuria |
| Luis | Francés | Ana | ✗ espuria |
| Luis | Francés | Pedro | ✓ |
| Eva | Inglés | Ana | ✓ |
| Eva | Inglés | Pedro | ✗ espuria |
| Eva | Alemán | Ana | ✗ espuria |
| Eva | Alemán | Pedro | ✓ |

Esta partición falla, pero la de Idioma funcionaba: **basta una partición que funcione para que no sea ternaria**.

**Paso 6 — Tabla de hechos**

| Relación | Frase-fila | Entidades | Grado | Cardinalidad |
| --- | --- | --- | --- | --- |
| MATRÍCULA | El alumno X se matricula en el idioma Y | ALUMNO, IDIOMA | 2 | N:M |
| IMPARTE | El idioma X lo imparte el profesor Y | IDIOMA, PROFESOR | 2 | N:1 |

#### Esquema E/R

![imagen-G2-A](./img/G2-A.png)

Los códigos de alumno, idioma y profesor son un supuesto: el enunciado no da atributos.

</details>


#### Versión B. 
Una academia ofrece varios idiomas. Cada idioma lo imparten varios profesores. Al matricularse, el alumno elige con qué profesor cursa cada idioma. Un alumno puede cursar varios idiomas, cada uno con un solo profesor. Además, se quiere saber qué idiomas está capacitado para impartir cada profesor.

<details>
<summary> <strong> Resolución </strong> </summary>

**Paso 1 — Matriz con verbos.** La casilla IDIOMA–PROFESOR tiene dos relaciones distintas.

|  | IDIOMA | PROFESOR |
| --- | --- | --- |
| **ALUMNO** | ① cursa (con un profesor) | ② cursa con |
| **IDIOMA** |  | ③ está capacitado para · ④ lo imparte (a un alumno) |

**Paso 2 — Triángulos.** Dos sobre las mismas entidades: ①②④ y ①②③.

**Paso 3 — ¿Un solo hecho? (①②④)** Frase-fila: *"El alumno X cursa el idioma Y con el profesor Z"*. ¿Alguna entidad depende de una sola? **No**: "el alumno elige con qué profesor cursa cada idioma", así que el profesor depende de la pareja (alumno, idioma). Hay que hacer la prueba de datos.

#### Prueba de datos

**1. Rellenar.** Cruces: Luis cursa dos idiomas, Inglés tiene dos profesores y Pedro tiene dos alumnos y dos idiomas.

**Cómo se ha rellenado** (A = Alumno, B = Idioma, C = Profesor). No hay restricciones de máximo 1 entre entidades sueltas: un alumno cursa varios idiomas, un idioma tiene varios profesores y un profesor tiene varios alumnos. La restricción «un alumno en un idioma tiene un solo profesor» es de pareja y no obliga a corregir. El patrón se completa tal cual. Fila trampa: Luis–Inglés–Pedro.

| Alumno | Idioma | Profesor |
| --- | --- | --- |
| Luis | Inglés | Ana |
| Luis | Francés | Pedro |
| Eva | Inglés | Pedro |

**2 y 3. Partir y recomponer de las tres formas.**

*Partición 1, columna común Idioma.* (Alumno, Idioma) = Luis–Inglés, Luis–Francés, Eva–Inglés. (Idioma, Profesor) = Inglés–Ana, Francés–Pedro, Inglés–Pedro.

| Alumno | Idioma | Profesor | ¿Original? |
| --- | --- | --- | --- |
| Luis | Inglés | Ana | ✓ |
| Luis | Inglés | Pedro | ✗ espuria |
| Luis | Francés | Pedro | ✓ |
| Eva | Inglés | Ana | ✗ espuria |
| Eva | Inglés | Pedro | ✓ |

*Partición 2, columna común Alumno.* (Alumno, Profesor) = Luis–Ana, Luis–Pedro, Eva–Pedro, con (Alumno, Idioma). Espurias: Luis–Inglés–Pedro y Luis–Francés–Ana.

*Partición 3, columna común Profesor.* (Idioma, Profesor) con (Alumno, Profesor). Espurias: Luis–Inglés–Pedro y Eva–Francés–Pedro.

*Las tres binarias juntas.* Luis–Inglés–Pedro sigue apareciendo: Luis cursa Inglés, Pedro imparte Inglés y Luis tiene a Pedro.

**4. Comparar.** Fallan todas: **caso 1, ternaria MATRÍCULA.** Se borran ①, ② y ④.

**Cardinalidades** (fijar dos y contar la tercera):

| Se fija | Se cuenta | Participación |
| --- | --- | --- |
| Alumno + Idioma | Profesores | (1,1) |
| Alumno + Profesor | Idiomas | (0,N) |
| Idioma + Profesor | Alumnos | (0,N) |

Ternaria N:N:1. La clave es (alumno, idioma): el profesor, lado 1, queda fuera.

**Paso 4 — Hechos distintos (③ + MATRÍCULA).** ¿Se deduce CAPACITADO de las matrículas? No: un profesor puede estar capacitado para un idioma en el que todavía no tiene alumnos. **Caso 3**, se mantiene.

**Paso 6 — Tabla de hechos**

| Relación | Frase-fila | Entidades | Grado | Cardinalidad |
| --- | --- | --- | --- | --- |
| MATRÍCULA | El alumno X cursa el idioma Y con el profesor Z | ALUMNO, IDIOMA, PROFESOR | 3 | N:N:1 |
| CAPACITADO | El profesor X está capacitado para el idioma Y | PROFESOR, IDIOMA | 2 | N:M |

#### Esquema E/R

![imagen-G2-B](./img/G2-B.png)

En la ternaria, cada (mín,máx) cuenta esa entidad para una pareja fija de las otras dos: para un alumno en un idioma hay exactamente un profesor (1,1).

</details>


### G3 — Empresa con sedes 

#### Versión A. 
Una empresa tiene varias sedes. Cada sede tiene varios departamentos y cada departamento está en una sola sede. Cada empleado pertenece a un departamento. Se quiere saber en qué sede trabaja cada empleado.

<details>
<summary> <strong> Resolución </strong> </summary>

**Paso 1 — Matriz con verbos**

|  | DEPARTAMENTO | SEDE |
| --- | --- | --- |
| **EMPLEADO** | ① pertenece a | ③ trabaja en |
| **DEPARTAMENTO** |  | ② está en |

**Paso 2 — Triángulos.** Uno: EMPLEADO–DEPARTAMENTO–SEDE (①②③).

**Paso 3 — ¿Un solo hecho?** No: son tres hechos distintos. Un departamento está en una sede aunque no tenga empleados, y la pertenencia no dice nada de sedes. Se pasa al paso 4.

Si un alumno lo trata como un solo hecho (*"El empleado X del departamento Y trabaja en la sede Z"*), el filtro le lleva al mismo sitio: la sede depende solo del departamento, caso 4, y se borra ③. Los dos caminos coinciden.

**Paso 4 — ¿Alguna casilla se deduce?** ③: el camino EMPLEADO → DEPARTAMENTO → SEDE pasa por dos lados 1 (respuesta única), significa lo mismo y el enunciado no da excepciones. **Caso 2: se borra ③.** ① y ② no se deducen de las otras.

#### Prueba de datos

**1. Rellenar.** Cruces: Ventas tiene dos empleados y Madrid tiene dos departamentos.

**Cómo se ha rellenado** (A = Empleado, B = Departamento, C = Sede). Restricciones de máximo 1: *un empleado pertenece a un solo departamento* y *un departamento está en una sola sede*. F2 (Ana con otro departamento) incumple la primera y F3 (Ventas en otra sede) la segunda. El patrón no se puede completar: no hay ternaria. Los datos solo pueden repetir un departamento con varios empleados (Ventas) y una sede con varios departamentos (Madrid), que son los «varios» del enunciado.

| Empleado | Departamento | Sede |
| --- | --- | --- |
| Ana | Ventas | Madrid |
| Luis | Ventas | Madrid |
| Eva | I+D | Bilbao |
| Juan | Compras | Madrid |

**2. Partir por la columna común Departamento.** PERTENECE (Empleado, Departamento) = las 4 parejas. ESTÁ EN (Departamento, Sede) = Ventas–Madrid, I+D–Bilbao, Compras–Madrid.

**3. Recomponer.** Cada empleado encuentra una sola sede a través de su departamento. Salen las 4 filas originales.

**4. Comparar.** Exacta: la columna Sede se reconstruye con el camino, así que guardarla aparte sería repetir el dato.

**Paso 6 — Tabla de hechos**

| Relación | Frase-fila | Entidades | Grado | Cardinalidad |
| --- | --- | --- | --- | --- |
| PERTENECE | El empleado X pertenece al departamento Y | EMPLEADO, DEPARTAMENTO | 2 | N:1 |
| ESTÁ EN | El departamento X está en la sede Y | DEPARTAMENTO, SEDE | 2 | N:1 |

#### Esquema E/R

![imagen-G3-A](./img/G3-A.png)

Supuestos: todo departamento tiene al menos un empleado y toda sede al menos un departamento (1,N). Los códigos de departamento y sede no aparecen en el enunciado.

</details>

#### Versión B. 
Igual que la A, pero algunos empleados están desplazados temporalmente a una sede distinta de la de su departamento.

<details>
<summary> <strong> Resolución </strong> </summary>

**Paso 1 — Matriz.** Igual que A, pero ③ *trabaja en* puede ser una sede distinta de la de su departamento.

**Paso 3.** Igual que A: tres hechos distintos.

**Paso 4 — ¿Alguna casilla se deduce?**

| Casilla | ¿Se deduce? | Por qué |
| --- | --- | --- |
| ③ trabaja en | No | Falla "sin excepciones": los desplazados trabajan en otra sede |
| ② está en | No | Departamento → sus empleados → sus sedes pasa por un lado N y, con desplazados, da sedes que no son la del departamento |
| ① pertenece a | No | Por la sede no se sabe el departamento |

**Caso 3: se mantienen las tres.**

#### Prueba de datos

**1. Rellenar.** Luis está desplazado.

**Cómo se ha rellenado.** Mismas restricciones que en A, salvo que la sede de trabajo ya no depende del departamento. Cuando el enunciado da una excepción, siempre se mete una fila con ella: aquí, Luis, de Ventas, desplazado a Bilbao. Se sigue cumpliendo que *un empleado tiene una sola sede de trabajo*, y por eso la partición con columna común Empleado es exacta.

| Empleado | Departamento | Sede donde trabaja |
| --- | --- | --- |
| Ana | Ventas | Madrid |
| Luis | Ventas | Bilbao |
| Eva | I+D | Bilbao |

**2. Partir por la columna común Departamento.** (Empleado, Departamento) = Ana–Ventas, Luis–Ventas, Eva–I+D. (Departamento, Sede) = Ventas–Madrid, Ventas–Bilbao, I+D–Bilbao. Ya aquí se ve un problema: Ventas aparece en dos sedes, cuando cada departamento está en una sola.

**3. Recomponer.**

| Empleado | Departamento | Sede | ¿Original? |
| --- | --- | --- | --- |
| Ana | Ventas | Madrid | ✓ |
| Ana | Ventas | Bilbao | ✗ espuria |
| Luis | Ventas | Madrid | ✗ espuria |
| Luis | Ventas | Bilbao | ✓ |
| Eva | I+D | Bilbao | ✓ |

**4. Comparar.** Por el departamento no se recupera la sede de trabajo. En cambio, partiendo por la columna común **Empleado** —(Empleado, Departamento) y (Empleado, Sede)— la recomposición es exacta, porque cada empleado tiene un solo departamento y una sola sede de trabajo. No es ternaria, pero hace falta una relación EMPLEADO–SEDE propia.

**Dos modelos válidos:**

1. TRABAJA EN (EMPLEADO–SEDE, N:1) para todos. Es sencillo, pero repite la sede del departamento en la mayoría de empleados.
2. **DESPLAZADO (EMPLEADO–SEDE, N:1) solo para las excepciones**, con participación (0,1). Es el recomendado: el dato de la mayoría no se duplica. Es el que muestra el esquema.

**Paso 6 — Tabla de hechos**

| Relación | Frase-fila | Entidades | Grado | Cardinalidad |
| --- | --- | --- | --- | --- |
| PERTENECE | El empleado X pertenece al departamento Y | EMPLEADO, DEPARTAMENTO | 2 | N:1 |
| ESTÁ EN | El departamento X está en la sede Y | DEPARTAMENTO, SEDE | 2 | N:1 |
| DESPLAZADO | El empleado X está desplazado a la sede Y | EMPLEADO, SEDE | 2 | N:1 |

#### Esquema E/R

![imagen-G3-B](./img/G3-B.png)

(0,1) junto a SEDE: un empleado está desplazado a ninguna sede o a una. (0,N) junto a EMPLEADO: una sede puede recibir varios desplazados o ninguno.

</details>

### G5 - Red de talleres (Difícil)

Una red de talleres de reparación tiene varios talleres (código, dirección). Los mecánicos (DNI, nombre, teléfono) pueden trabajar en varios talleres de la red, y en cada taller trabajan varios mecánicos. De las marcas de vehículos (código, nombre) se quiere saber en cuáles está certificado cada mecánico; un mecánico puede estar certificado en varias marcas. Cada taller tiene contrato con varias marcas. Para organizar las citas, el responsable de cada taller decide qué marcas atiende cada uno de sus mecánicos en ese taller. Así, un mecánico puede encargarse de Seat en un taller y de Renault en otro.

<details>
<summary> <strong> Resolución </strong> </summary>
**Paso 1 — Matriz con verbos**

|  | TALLER | MARCA |
| --- | --- | --- |
| **MECÁNICO** | ① trabaja en · ④ atiende (una marca) en | ② está certificado en · ⑤ atiende (en un taller) |
| **TALLER** |  | ③ tiene contrato con · ⑥ se atiende (por un mecánico) |

**Paso 2 — Triángulos.** Las mismas tres entidades forman dos triángulos: ①②③ y ④⑤⑥.

**Paso 3 — ¿Un solo hecho? (④⑤⑥)** Frase-fila: *"El mecánico X atiende la marca Y en el taller Z"*. ¿Alguna entidad depende de una sola? **No**: "un mecánico puede encargarse de Seat en un taller y de Renault en otro", así que la marca depende de la pareja (mecánico, taller). Hay que hacer la prueba de datos.

### Prueba de datos

**1. Rellenar.** Cruces: Ana trabaja en dos talleres, T1 tiene dos mecánicos y Renault aparece en los dos talleres.

**Cómo se ha rellenado** (A = Mecánico, B = Taller, C = Marca). No hay ninguna restricción de máximo 1: un mecánico trabaja en varios talleres y atiende varias marcas, y un taller tiene varios mecánicos y varias marcas. El patrón se completa tal cual. Fila trampa: Ana–T1–Renault. Puede ser falsa, porque el enunciado dice que un mecánico puede atender Seat en un taller y Renault en otro.

| Mecánico | Taller | Marca |
| --- | --- | --- |
| Ana | T1 | Seat |
| Ana | T2 | Renault |
| Luis | T1 | Renault |

**2 y 3. Partir y recomponer de las tres formas.**

*Partición 1, columna común Mecánico.* (Mecánico, Taller) = Ana–T1, Ana–T2, Luis–T1. (Mecánico, Marca) = Ana–Seat, Ana–Renault, Luis–Renault.

| Mecánico | Taller | Marca | ¿Original? |
| --- | --- | --- | --- |
| Ana | T1 | Seat | ✓ |
| Ana | T1 | Renault | ✗ espuria |
| Ana | T2 | Seat | ✗ espuria |
| Ana | T2 | Renault | ✓ |
| Luis | T1 | Renault | ✓ |

*Partición 2, columna común Taller.* (Mecánico, Taller) con (Taller, Marca) = T1–Seat, T2–Renault, T1–Renault. Espurias: Ana–T1–Renault y Luis–T1–Seat.

*Partición 3, columna común Marca.* (Mecánico, Marca) con (Taller, Marca). Espurias: Ana–T1–Renault y Luis–T2–Renault.

*Las tres binarias juntas.* Ana–T1–Renault sigue apareciendo: Ana trabaja en T1, Ana tiene Renault y T1 tiene Renault.

**4. Comparar.** Fallan todas: **caso 1, ternaria ATIENDE.**

Ojo: en la prueba se usan las binarias que salen de los datos de ATIENDE. Las relaciones reales TRABAJA, CERTIFICADO y CONTRATO tienen como mínimo esas parejas (y pueden tener más), así que recomponer con ellas da todavía más espurias.

**Cardinalidades** (fijar dos y contar la tercera):

| Se fija | Se cuenta | Participación |
| --- | --- | --- |
| Mecánico + Taller | Marcas | (0,N) |
| Mecánico + Marca | Talleres | (0,N) |
| Taller + Marca | Mecánicos | (0,N) |

Ternaria N:N:N: la clave son las tres.

**Paso 4 — Hechos distintos (①②③ + ATIENDE)**

| Casilla | ¿Se deduce? | Decisión |
| --- | --- | --- |
| ② certificado | No: un mecánico puede estar certificado en una marca que no atiende en ningún taller | Se mantiene |
| ③ contrato | No: un taller puede tener contrato con una marca sin mecánico asignado | Se mantiene |
| ① trabaja en | Solo si todo mecánico atiende alguna marca en cada taller donde trabaja | Supuesto: puede haber mecánicos sin marcas asignadas (aprendices). Se mantiene |

Entre ①, ② y ③ ninguna se deduce de las otras dos: **caso 3**.

**Paso 6 — Tabla de hechos**

| Relación | Frase-fila | Entidades | Grado | Cardinalidad |
| --- | --- | --- | --- | --- |
| TRABAJA | El mecánico X trabaja en el taller Y | MECÁNICO, TALLER | 2 | N:M |
| CERTIFICADO | El mecánico X está certificado en la marca Y | MECÁNICO, MARCA | 2 | N:M |
| CONTRATO | El taller X tiene contrato con la marca Y | TALLER, MARCA | 2 | N:M |
| ATIENDE | El mecánico X atiende la marca Y en el taller Z | MECÁNICO, TALLER, MARCA | 3 | N:N:N |

### Esquema E/R

![imagen-G5](./img/G5.png)

Participaciones de las binarias según el enunciado: un mecánico trabaja en 1 o más talleres y en cada taller trabajan varios (1,N); un taller tiene contrato con varias marcas (1,N); la certificación es opcional en los dos sentidos (0,N).

</details>


### G6 - Conservatorio (Muy difícil)

Un conservatorio organiza su enseñanza por departamentos (código, nombre), como cuerda, viento o percusión. Cada profesor (código, nombre, teléfono) pertenece a un único departamento. Cada instrumento (código, nombre) pertenece a un único departamento. Un profesor está habilitado para enseñar uno o varios instrumentos, que pueden ser de un departamento distinto al suyo. Los alumnos (expediente, nombre, fecha de nacimiento) estudian uno o varios instrumentos y, para cada instrumento que estudian, tienen un único profesor. Un mismo profesor puede dar clase a un alumno de varios instrumentos, y un instrumento lo enseñan varios profesores. Se quiere saber a qué departamentos está adscrito cada alumno: un alumno está adscrito a los departamentos de los instrumentos que estudia. Además, el conservatorio organiza audiciones (código, fecha). Cada audición está dedicada a un único instrumento y en ella participan varios alumnos. Se quiere saber qué alumnos tocan qué instrumento en cada audición.

<details>
<summary> <strong> Resolución </strong> </summary>

**Paso 1 — Matriz con verbos.** Dos casillas tienen dos relaciones cada una.

|  | PROFESOR | INSTRUMENTO | ALUMNO | AUDICIÓN |
| --- | --- | --- | --- | --- |
| **DEPARTAMENTO** | ① pertenece | ② pertenece | ③ está adscrito | — |
| **PROFESOR** |  | ④ está habilitado · ⑤ enseña (a un alumno) | ⑥ da clase | — |
| **INSTRUMENTO** |  |  | ⑦ estudia (con un profesor) · ⑧ toca (en una audición) | ⑨ está dedicada a |
| **ALUMNO** |  |  |  | ⑩ participa |

**Paso 2 — Triángulos:** PROF–INST–ALU, INST–ALU–AUD, DEP–PROF–INST, DEP–INST–ALU y DEP–PROF–ALU.

**Paso 3 — Triángulos de un solo hecho**

| Triángulo | Frase-fila | ¿Depende de una sola? | Resultado |
| --- | --- | --- | --- |
| PROF–INST–ALU (⑤⑥⑦) | El alumno X estudia el instrumento Y con el profesor Z | No: el alumno tiene varios profesores y el instrumento también | Prueba de datos A |
| INST–ALU–AUD (⑧⑨⑩) | El alumno X toca el instrumento Y en la audición Z | Sí: el instrumento depende solo de la audición | Caso 4 (prueba B para comprobarlo) |

### Prueba de datos A — Clases

**1. Rellenar.** Cruces: Luis estudia dos instrumentos, el violín tiene dos profesores y Pedro tiene dos alumnos.

**Cómo se ha rellenado** (A = Alumno, B = Instrumento, C = Profesor). No hay restricciones de máximo 1 entre entidades sueltas. La restricción «un alumno en un instrumento tiene un solo profesor» es de pareja y no obliga a corregir. El patrón se completa tal cual. Fila trampa: Luis–Violín–Pedro.

| Alumno | Instrumento | Profesor |
| --- | --- | --- |
| Luis | Violín | Ana |
| Luis | Piano | Pedro |
| Eva | Violín | Pedro |

**2 y 3. Partir y recomponer de las tres formas.**

*Partición 1, columna común Instrumento.* (Alumno, Instrumento) = Luis–Violín, Luis–Piano, Eva–Violín. (Instrumento, Profesor) = Violín–Ana, Piano–Pedro, Violín–Pedro.

| Alumno | Instrumento | Profesor | ¿Original? |
| --- | --- | --- | --- |
| Luis | Violín | Ana | ✓ |
| Luis | Violín | Pedro | ✗ espuria |
| Luis | Piano | Pedro | ✓ |
| Eva | Violín | Ana | ✗ espuria |
| Eva | Violín | Pedro | ✓ |

*Partición 2, columna común Alumno.* (Alumno, Profesor) = Luis–Ana, Luis–Pedro, Eva–Pedro, con (Alumno, Instrumento). Espurias: Luis–Violín–Pedro y Luis–Piano–Ana.

*Partición 3, columna común Profesor.* (Instrumento, Profesor) con (Alumno, Profesor). Espurias: Luis–Violín–Pedro y Eva–Piano–Pedro.

*Las tres binarias juntas.* Luis–Violín–Pedro sigue apareciendo.

**4. Comparar.** Fallan todas: **caso 1, ternaria CLASE.** Se borran ⑤, ⑥ y ⑦; ④ *habilitado* se queda, porque es otro hecho.

| Se fija | Se cuenta | Participación |
| --- | --- | --- |
| Alumno + Instrumento | Profesores | (1,1) |
| Alumno + Profesor | Instrumentos | (0,N) |
| Instrumento + Profesor | Alumnos | (0,N) |

Ternaria N:N:1; la clave es (alumno, instrumento).

### Prueba de datos B — Audiciones

**1. Rellenar.** Cruces: Luis y Eva tocan en dos audiciones, Au1 tiene dos alumnos y el violín tiene dos audiciones.

**Cómo se ha rellenado** (A = Alumno, B = Audición, C = Instrumento). Restricción de máximo 1: *una audición está dedicada a un solo instrumento*. Patrón: F1 Luis–Au1–Violín, F2 Luis–Au2–Piano, F3 Eva–Au1–**Piano** ✗, porque Au1 es de violín. Se corrige a Eva–Au1–Violín. El patrón no se completa, así que la partición buena es la que usa la audición como columna común. La fila Eva–Au3–Violín se añade (paso D) para mostrar un instrumento con dos audiciones.

| Alumno | Audición | Instrumento |
| --- | --- | --- |
| Luis | Au1 | Violín |
| Eva | Au1 | Violín |
| Luis | Au2 | Piano |
| Eva | Au3 | Violín |

**2. Partir por la columna común Audición.** PARTICIPA (Alumno, Audición) = las 4 parejas. DEDICADA (Audición, Instrumento) = Au1–Violín, Au2–Piano, Au3–Violín.

**3. Recomponer.** Cada participación encuentra un solo instrumento, porque cada audición está dedicada a uno. Salen las 4 filas originales.

**4. Comparar.** Exacta: **caso 4**. Se quedan ⑨ y ⑩, y se borra ⑧. Como contraste, partiendo por la columna común Instrumento sale Luis–Au3–Violín, que es falsa: la columna común tiene que ser la audición.

**Paso 4 — Triángulos de hechos distintos**

| Triángulo | Casilla | ¿Se deduce de las otras dos? | Caso |
| --- | --- | --- | --- |
| DEP–PROF–INST (①②④) | ④ habilitado | No: un departamento tiene varios instrumentos (lado N) y hay profesores habilitados para instrumentos de otros departamentos |  |
|  | ① y ② | No: un profesor puede estar habilitado para instrumentos de varios departamentos | **3: no redundante** |
| DEP–INST–ALU (②③ + CLASE) | ③ adscrito | Sí: alumno → instrumentos que estudia (por CLASE) → su departamento da un conjunto, y el enunciado define la adscripción exactamente así | **2: se borra ③** |

**Paso 5 — Repaso.** Al borrar ③ desaparece el triángulo DEP–PROF–ALU y no se analiza. El camino del caso 2 pasa por la ternaria CLASE, ya resuelta.

**Paso 6 — Tabla de hechos**

| Relación | Frase-fila | Entidades | Grado | Cardinalidad |
| --- | --- | --- | --- | --- |
| PERTENECE (profesor) | El profesor X pertenece al departamento Y | PROFESOR, DEPARTAMENTO | 2 | N:1 |
| PERTENECE (instrumento) | El instrumento X pertenece al departamento Y | INSTRUMENTO, DEPARTAMENTO | 2 | N:1 |
| HABILITADO | El profesor X está habilitado para el instrumento Y | PROFESOR, INSTRUMENTO | 2 | N:M |
| CLASE | El alumno X estudia el instrumento Y con el profesor Z | ALUMNO, INSTRUMENTO, PROFESOR | 3 | N:N:1 |
| DEDICADA | La audición X está dedicada al instrumento Y | AUDICIÓN, INSTRUMENTO | 2 | N:1 |
| PARTICIPA | El alumno X participa en la audición Y | ALUMNO, AUDICIÓN | 2 | N:M |

### Esquema E/R

![imagen-G6](./img/G6.png)

Supuestos: todo departamento tiene al menos un profesor y un instrumento (1,N). Un alumno puede no haber participado en ninguna audición (0,N junto a AUDICIÓN). Que todo alumno estudia al menos un instrumento no se ve en la notación de la ternaria; se anota como restricción.

</details>