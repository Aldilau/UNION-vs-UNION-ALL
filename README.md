# RetailChain — UNION vs UNION ALL

## 1. ¿Cuántas filas devuelve cada consulta y por qué son distintas?

- Consulta 1 (UNION): **11 filas**
- Consulta 2 (UNION ALL): **14 filas**

Entre Norte (7 productos) y Sur (7 productos) hay 14 filas en total si las juntamos sin más, y eso es justo lo que hace `UNION ALL`.

`UNION` en cambio revisa fila por fila y si encuentra dos que son exactamente iguales (mismo id, mismo nombre, misma categoría), las junta en una sola. Eso pasa con los productos 103 (Monitor 4K), 104 (Teclado Mecánico) y 106 (SSD Externo), que están repetidos igual en ambas sucursales. Por eso el resultado baja de 14 a 11 (se sacan 3 filas repetidas).

Ojo con un caso raro: la Webcam está en las dos sucursales pero con un id distinto (107 en Norte, 111 en Sur). Como no son filas 100% iguales, `UNION` no las junta y quedan como dos productos distintos en el catálogo.

## 2. ¿Por qué UNION ALL es más eficiente que UNION?

`UNION ALL` solo pega los resultados de las dos consultas, uno abajo del otro, sin revisar nada más.

`UNION` en cambio tiene que comparar todas las filas entre sí para ver cuáles están repetidas y sacarlas. Ese paso extra de comparar y filtrar duplicados hace que `UNION` trabaje más y tarde más, sobre todo si las tablas son grandes. Por eso, si sabés que no va a haber duplicados o no te importa si los hay, conviene usar `UNION ALL`.

## 3. ¿En qué casos de negocio usarías cada uno?

**UNION** (cuando no querés repetidos):
- Juntar los mails de clientes que compraron online y en el local, para mandar una promo sin repetir el mismo mail a la misma persona dos veces.
- Armar una lista única de proveedores a partir de las bases de distintas sucursales, sin que el mismo proveedor aparezca varias veces.

**UNION ALL** (cuando cada fila es un registro real y no querés perder ninguna):
- Sumar las ventas del mes juntando las ventas online y las de local: aunque dos ventas sean del mismo producto y mismo importe, son dos ventas distintas y las dos cuentan.
- Juntar los registros de error de varios servidores: si dos servidores tuvieron el mismo error a la misma hora, son dos problemas distintos, no uno solo.

## 4. ¿Qué pasa si las columnas no coinciden en número o tipo?

Para poder usar `UNION` o `UNION ALL`, las dos consultas tienen que traer la misma cantidad de columnas, en el mismo orden.

Si una trae 4 columnas y la otra 3, SQL tira error y no deja ejecutar la consulta. Si la cantidad de columnas coincide pero el tipo de dato es muy distinto (por ejemplo texto contra número), también puede dar error, o en algunos casos la base de datos intenta convertir el dato sola.

Por eso antes de escribir un UNION conviene fijarse que ambos SELECT tengan las mismas columnas, en el mismo orden.

## Resultado

| Consulta | Filas |
|---|---|
| UNION (catálogo) | 11 |
| UNION ALL (auditoría) | 14 |

Se cumple lo pedido: la consulta con UNION devuelve menos filas que la de UNION ALL.
