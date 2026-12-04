# Mount Olympus · Lista pública de revocaciones

Lista de **llaves personales revocadas** de Mount Olympus (incluida la versión
Lite: llaves `.molk` P001-P999). Cada equipo la consulta al arrancar y anula esas
llaves; sin internet, sigue funcionando con la última lista que conoció.

## Qué contiene `revocaciones.json`

| Campo | Qué es |
|---|---|
| `formato` | Versión del formato (1). |
| `serie` | Número que sólo sube: un equipo ignora una lista igual o más antigua que la última que aplicó. |
| `emitida` | Fecha de emisión. |
| `huellas` | SHA-256 de cada llave pública revocada. **No** revela el PIN, el nombre ni el número de llave del profesional. |
| `firma` | Firma Ed25519 del autor. Una lista sin firma válida se ignora. |

No contiene datos de pacientes, de profesionales ni de los equipos. La consulta
es una descarga simple: los equipos **no envían ningún dato**.

La lista sólo puede **quitar** accesos; agregar a alguien exige una llave firmada
por el autor. La llave de firma se guarda fuera de línea y sólo el autor publica
en este repositorio.

## Descargas · Mount Olympus Lite

Los instaladores (`MountOlympusLite_<versión>_windows.zip` y `_linux.zip`) están en
[Releases](https://github.com/Faerigan/mount-olympus-revocaciones/releases). Para usarlos
se necesita una llave personal, que se solicita al autor.

`version.json` es el aviso de la última versión, **firmado** con la misma llave que la
lista. MO Lite lo revisa al abrir y cada 30 minutos, y baja la versión nueva sólo desde
estas Releases, comprobando el tamaño y el SHA-256 firmados.

**Código fuente:** Mount Olympus se distribuye bajo la licencia AGPL v3. El repositorio
del código aún no es público; quien reciba el programa puede pedir al autor, sin costo,
una copia del código fuente de su versión (por el correo indicado en el `LEEME.txt` del
zip o en el programa).

La verificación de la lista está en el módulo `src/mount_olympus/revocation/` de ese código.
