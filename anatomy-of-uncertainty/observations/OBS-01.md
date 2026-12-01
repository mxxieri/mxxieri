# OBS-01 — Una respuesta, varias perspectivas

**Procedencia:** control rechazado en un laboratorio local autorizado de Booking and Rental Manager 2.8.6. Esta ficha no describe un hallazgo.  
**Formato:** proyección de campos reales; [JSON seleccionado](OBS-01.json). Identificadores originales, ruta, parámetros, mensaje de negocio, relojes, PID, UID y hashes originales omitidos.

## 1. Perspectiva exterior

```text
http: 200
```

```json
{"success": false}
```

`http` procede de la celda de matriz. `success` es el único campo seleccionado del cuerpo JSON real; el cuerpo contenía otros campos.

## 2. Efectos registrados en la misma celda

```json
{"verdict": "deny", "state_changed": {}, "db_writes": []}
```

`verdict` es una interpretación guardada por el adaptador. Los otros campos indican ausencia de cambios y escrituras registrados dentro de la cobertura del ensayo; no certifican ausencia absoluta de efectos.

## 3. Dos acontecimientos internos del mismo contexto

| Alias editorial de petición | Orden original | Acontecimiento | Campos seleccionados |
|---|---|---|---|
| request-A | 1 | request_start | phase = bootstrap |
| request-A | 2 | capability_check | phase = bootstrap; asked = edit_others_shop_orders; granted = false; caller.name = current_user_can; caller.origin = plugin; caller.plugin = woocommerce |

Los dos originales comparten `request_id`. La coincidencia no se dedujo de cercanía temporal. No se publican marcas de tiempo ni se propone una duración. La consulta de permisos de arranque no demuestra por sí sola la causa del rechazo de negocio.

## 4. Lo que se puede sostener

| Nivel | Alcance |
|---|---|
| Observado | HTTP 200; `success: false`; los dos acontecimientos; la matriz sin cambios ni escrituras registrados. |
| Inferido | La lectura de un rechazo sin efecto observado concuerda con el cuerpo y los campos de la matriz. |
| Comprobado en esta edición | Los hashes enumerados en el manifiesto del ensayo coinciden con sus archivos; la cadena recalculada y su cabecera final coinciden con el manifiesto. |
| No demostrado | Que esa consulta de capacidad causara el rechazo; que el sistema completo careciera de efectos; un fallo de seguridad; equivalencia con el CVE público de versiones anteriores. |

El manifiesto es una referencia local, no una certificación externa de la veracidad del sensor. La matriz se consultó como fuente histórica y se identificó por hash en el inventario privado; no se afirma una autenticación externa de su origen.

## English reading notes

This is a real rejected control from a local authorized 2.8.6 laboratory, not a vulnerability claim. The response projection preserves only `success: false`; the matrix preserves HTTP 200 and no recorded state changes or database writes. Two selected internal records share the original request identifier, replaced here with the editorial alias `request-A`.

The startup capability query names WooCommerce as its caller's plugin. It does not establish the cause of the business rejection. Original trial file hashes and the event chain were recalculated during editorial preparation and matched their manifest. That check concerns integrity relative to a local reference, not sensor truth, completeness, or independent provenance. Public files are edited derivatives.
