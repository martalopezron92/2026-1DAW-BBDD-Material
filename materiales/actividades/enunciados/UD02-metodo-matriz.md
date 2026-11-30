# Método de la matriz: algoritmo y ejemplos de clase

## Algoritmo del triángulo (método de la matriz)

La matriz entidad × entidad solo representa relaciones de dos en dos. Por eso una ternaria aparece en ella partida en tres casillas y forma el mismo triángulo que un ciclo de binarias. La matriz sirve para encontrar triángulos; este algoritmo sirve para decidir qué es cada uno.

### Pasos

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

## G1 — Biblioteca 

Una biblioteca municipal quiere gestionar sus préstamos. De cada libro se guarda el ISBN, título, autor y año de edición. La biblioteca tiene varios ejemplares de cada libro; los ejemplares se numeran 1, 2, 3… dentro de cada libro, y de cada uno se guarda su estado. Si un libro se da de baja del catálogo, se eliminan todos sus ejemplares. De los socios se guarda el número de carné, nombre, teléfono y dirección. Un socio puede llevarse muchos ejemplares y un ejemplar puede prestarse a muchos socios a lo largo del tiempo, aunque nunca a dos a la vez. Se quiere saber la fecha de préstamo y la de devolución.

## G2 — Academia de idiomas

### Versión A. 
Una academia ofrece varios idiomas. Cada idioma lo imparte un único profesor, y un profesor puede impartir varios idiomas. Los alumnos se matriculan en uno o varios idiomas. El alumno tendrá tantos profesores como idiomas curse.

### Versión B. 
Una academia ofrece varios idiomas. Cada idioma lo imparten varios profesores. Al matricularse, el alumno elige con qué profesor cursa cada idioma. Un alumno puede cursar varios idiomas, cada uno con un solo profesor. Además, se quiere saber qué idiomas está capacitado para impartir cada profesor.

## G3 — Empresa con sedes 

### Versión A. 
Una empresa tiene varias sedes. Cada sede tiene varios departamentos y cada departamento está en una sola sede. Cada empleado pertenece a un departamento. Se quiere saber en qué sede trabaja cada empleado.

### Versión B. 
Igual que la A, pero algunos empleados están desplazados temporalmente a una sede distinta de la de su departamento.

## G5 - Red de talleres

Una red de talleres de reparación tiene varios talleres (código, dirección). Los mecánicos (DNI, nombre, teléfono) pueden trabajar en varios talleres de la red, y en cada taller trabajan varios mecánicos. De las marcas de vehículos (código, nombre) se quiere saber en cuáles está certificado cada mecánico; un mecánico puede estar certificado en varias marcas. Cada taller tiene contrato con varias marcas. Para organizar las citas, el responsable de cada taller decide qué marcas atiende cada uno de sus mecánicos en ese taller. Así, un mecánico puede encargarse de Seat en un taller y de Renault en otro.


## G6 - Conservatorio

Un conservatorio organiza su enseñanza por departamentos (código, nombre), como cuerda, viento o percusión. Cada profesor (código, nombre, teléfono) pertenece a un único departamento. Cada instrumento (código, nombre) pertenece a un único departamento. Un profesor está habilitado para enseñar uno o varios instrumentos, que pueden ser de un departamento distinto al suyo. Los alumnos (expediente, nombre, fecha de nacimiento) estudian uno o varios instrumentos y, para cada instrumento que estudian, tienen un único profesor. Un mismo profesor puede dar clase a un alumno de varios instrumentos, y un instrumento lo enseñan varios profesores. Se quiere saber a qué departamentos está adscrito cada alumno: un alumno está adscrito a los departamentos de los instrumentos que estudia. Además, el conservatorio organiza audiciones (código, fecha). Cada audición está dedicada a un único instrumento y en ella participan varios alumnos. Se quiere saber qué alumnos tocan qué instrumento en cada audición.