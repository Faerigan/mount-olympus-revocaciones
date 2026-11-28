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

Código: [Faerigan/mount-olympus](https://github.com/Faerigan/mount-olympus)
(`src/mount_olympus/revocation/`). Licencia AGPL v3.
