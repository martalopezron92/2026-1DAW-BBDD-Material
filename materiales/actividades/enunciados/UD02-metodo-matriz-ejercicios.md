# Método de la matriz - Ejercicios para practicar

## E1 — Hospital

Un hospital se organiza en plantas, identificadas por su número (1, 2, 3…), de las que se guarda la especialidad. Cada planta tiene habitaciones numeradas desde el 1 dentro de cada planta; de cada habitación se guarda el número de camas. De los pacientes se guarda el número de historia clínica, nombre y fecha de nacimiento. Cada paciente ingresado ocupa una habitación, y una habitación puede tener varios pacientes. Se quiere saber en qué planta está ingresado cada paciente. Cada paciente tiene un médico responsable (número de colegiado, nombre, especialidad), y un médico es responsable de muchos pacientes.

## E2 — Constructora

Una constructora compra piezas (código, descripción, precio) a proveedores (CIF, nombre, teléfono) para sus obras (código, dirección, fecha de inicio). Un proveedor puede suministrar la misma pieza a varias obras, una obra puede recibir la misma pieza de varios proveedores, y un proveedor puede suministrar varias piezas a la misma obra. Se quiere saber cuántas unidades de cada pieza ha suministrado cada proveedor a cada obra. Cada proveedor tiene su sede en una provincia (código, nombre).

## E3 — Liga de baloncesto

Una federación gestiona una liga de baloncesto. De cada equipo se guarda código, nombre y ciudad; de cada jugador, número de licencia, nombre, fecha de nacimiento y posición; de cada temporada, su nombre (por ejemplo, 2025-26), fecha de inicio y fecha de fin. En cada temporada, un jugador juega en un único equipo, aunque puede cambiar de equipo de una temporada a otra. Un equipo tiene muchos jugadores en cada temporada. Se quiere saber el dorsal que lleva cada jugador en cada temporada.

## E4 — Centro de investigación

Un centro de investigación tiene departamentos (código, nombre). Cada investigador (DNI, nombre, categoría) pertenece a un único departamento. Los investigadores participan en proyectos (código, título, presupuesto); en cada proyecto, un investigador participa con un número de horas semanales. Se quiere saber qué investigadores de qué departamento trabajan en cada proyecto. Cada proyecto lo dirige un departamento, aunque en él pueden participar investigadores de otros departamentos.

## E5 — Taller mecánico
Un taller lleva el mantenimiento de vehículos (matrícula, marca, modelo). Cada vehículo pertenece a un cliente (DNI, nombre, teléfono), y un cliente puede tener varios vehículos. Las revisiones de cada vehículo se numeran 1, 2, 3… para ese vehículo; de cada una se guarda la fecha, el kilometraje y el importe. Cada revisión la realiza un mecánico (código, nombre). Cada revisión se factura a un cliente: normalmente al propietario del vehículo, pero en vehículos de empresa o de renting puede facturarse a otra persona.

## E6 — Cadena de cines 
Una cadena tiene varios cines (código, nombre, dirección). Cada cine tiene salas numeradas desde el 1 dentro de ese cine; de cada sala se guarda el aforo. De las películas se guarda código, título, duración y director. Una película se proyecta en varias salas y una sala proyecta varias películas; se quiere saber la fecha y hora de cada sesión. En una sala, a una fecha y hora, solo se proyecta una película. También se quiere saber en qué cines se proyecta cada película.