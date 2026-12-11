# Auditoría de seguridad — CineIstmo

**Período analizado:** 1 de octubre al 30 de noviembre de 2026  
**Alcance:** 3,261 ventas de taquilla, 3,688 registros de dulcería, 54 empleados y 1,700 registros de acceso.  
**Regla de trabajo:** este análisis se hizo únicamente sobre los datos históricos de CineIstmo. No se atacó, escaneó, probó ni contactó ningún sistema, red o dirección IP real.

> **Fuente general:** hoja `LEEME` (políticas); hojas `Taquilla`, `Dulceria`, `Empleados`, `Accesos` y `Cines`.
> **Privacidad:** no se reproducen números de tarjeta ni contraseñas. Los hallazgos se identifican por hoja, columna y ID del registro.

## Resumen

Se encontraron **10 hallazgos**: 8 de gravedad alta, 1 media y 1 baja. Los más graves son un acceso externo exitoso a una cuenta administrativa con exportación de datos, un empleado inactivo que siguió vendiendo, anulaciones en efectivo muy concentradas en un solo cajero, descuentos del 100 % aplicados por un cajero básico y datos sensibles expuestos.

## Tabla de hallazgos

| Nº | Hallazgo | Hoja y registros (ID) | Gravedad | Qué podría pasar | Qué recomienda |
|---:|---|---|:---:|---|---|
| 1 | **Acceso externo con fuerza bruta y exportación de datos.** Una IP pública intentó iniciar sesión 37 veces, acertó y luego exportó las hojas `Empleados` y `Taquilla` completas. | **Hoja `Accesos`:** L01216–L01252 (37 fallos), L01253 (éxito) y L01254 (exportación). Usuario `admin.pa` (E046). IP 185.220.101.47. Fecha: 2026-11-14, 02:10–02:31. | **Alta** | Robo de datos de empleados y ventas, fraude con la cuenta administrativa, pérdida de confidencialidad y posibles sanciones legales. | Bloquear la IP, deshabilitar y resetear `admin.pa`, revocar sesiones, revisar y recuperar la exportación, exigir MFA y limitar intentos fallidos. |
| 2 | **Empleado inactivo que sigue usando el sistema.** E017 fue dado de baja el 2026-10-15, pero después siguió iniciando sesión y vendiendo. | **Hoja `Empleados`:** E017 (estado `Inactivo`, fecha de baja 2026-10-15). **Hoja `Taquilla`:** V00895, V00960, V01389, V01677, V01805, V01869, V02293, V02309, V02919. **Hoja `Accesos`:** L00471, L00493, L00701, L00861, L00935, L00968, L01192, L01211, L01557. | **Alta** | Ventas no autorizadas, reclamos, fraudes con vales o devoluciones y pérdida de control sobre quién opera la taquilla. | Desactivar la cuenta de inmediato, auditar sus 9 ventas posteriores a la baja ($120.00), revisar accesos y recuperar cualquier credencial pendiente. |
| 3 | **Anulaciones muy concentradas y fuera de lo normal.** El 2.05 % de las ventas está anulado, casi el doble de la referencia de 1 %. Un solo cajero acumula 38 de las 67 anulaciones. | **Hoja `Taquilla`:** 38 registros de E026: V00559, V00596, V00613, V00647, V00734, V00744, V00763, V01065, V01092, V01109, V01154, V01195, V01227, V01488, V01494, V01597, V01738, V01776, V01814, V01865, V02093, V02170, V02187, V02206, V02218, V02244, V02257, V02270, V02445, V02534, V02539, V02606, V02792, V02815, V02915, V02984, V03165, V03253. | **Alta** | Posible robo de efectivo mediante ventas cobradas y luego anuladas, descuadre de caja y ocultamiento de dinero. | Suspender preventivamente a E026, conciliar caja y efectivo de CI-HN01, revisar las 38 anulaciones y exigir autorización de supervisor para anular. |
| 4 | **Descuentos del 100 % no permitidos.** Un cajero básico aplicó 12 descuentos del 100 %, cuando su límite es 20 % y el máximo absoluto es 50 %. | **Hoja `Taquilla`:** V00297, V00537, V00584, V00706, V00989, V01518, V01653, V02274, V02599, V02647, V03137, V03183. Empleado E039. | **Alta** | Boletos gratis, pérdida de ingresos y posible complicidad para favorecer a terceros. Se dejaron de cobrar $468.00 a precio de lista. | Revisar y validar los 12 registros, revertir los descuentos si corresponde, limitar el sistema al 20 % para básicos y exigir autorización para excepciones. |
| 5 | **Ventas fuera del horario de atención.** Hay 7 ventas de taquilla entre la 01:12 y las 04:49, cuando los cines abren a las 10:00 y cierran a las 23:30. | **Hoja `Taquilla`:** V01418, V01495, V01533, V01986, V02215, V02548, V02729. Cine CI-GT02; empleado E008. | **Alta** | Ventas no autorizadas, manipulación de horarios, robo de efectivo o uso indebido del punto de venta fuera del turno. | Bloquear el punto de venta fuera del horario, revisar accesos y cámaras de CI-GT02, auditar las 7 ventas ($144.00) y validar si hubo manipulación de la hora. |
| 6 | **Cambios de precio hechos por un usuario sin permiso.** Un cajero básico cambió tres precios en CI-NI01 en horario nocturno. | **Hoja `Accesos`:** L00936 (2D de $3.50 a $1.00, 2026-11-03), L01133 (VIP de $7.00 a $2.00, 2026-11-10), L01563 (3D de $5.00 a $1.50, 2026-11-24). Empleado E035. | **Alta** | Venta de boletos por debajo del precio, pérdida de ingresos y manipulación de tarifas. | Revertir y validar los precios, quitar el permiso de cambio de precios a los básicos, revisar las ventas de CI-NI01 y auditar la cuenta E035. |
| 7 | **Números de tarjeta completos expuestos.** Hay 15 registros con un número de tarjeta completo en lugar de enmascarado. | **Hoja `Taquilla`, columna `referencia_pago`:** V00975, V01341, V01662, V01708, V01755, V01772, V02193, V02228, V02356, V02789, V02799, V03033, V03050, V03140, V03151. Todos son canal `Web` y método `Tarjeta`. | **Alta** | Exposición de datos de pago, fraude con tarjetas, incumplimiento de la política interna y posibles sanciones. Aunque el `LEEME` indica que son números de prueba, la política exige guardarlos enmascarados. | Purgar o enmascarar los 15 registros, revisar si salieron en la exportación del hallazgo 1, tokenizar el almacenamiento y restringir el acceso a esa columna. |
| 8 | **Contraseña escrita en texto plano.** La ficha de un empleado contiene una contraseña del sistema de taquilla en la columna de notas. | **Hoja `Empleados`, columna `notas`:** E046. | **Alta** | Robo de la cuenta administrativa, acceso no autorizado y reutilización de la contraseña en otros sistemas. | Eliminar la contraseña del archivo, cambiarla de inmediato, usar un gestor de secretos y revisar si la cuenta fue usada desde ubicaciones externas. |
| 9 | **Usuario compartido.** La ficha de E002 indica que su usuario se comparte con los cajeros del turno de noche. | **Hoja `Empleados`, columna `notas`:** E002. | **Media** | Pérdida de trazabilidad, acciones atribuidas a la persona equivocada y dificultad para investigar fraudes. | Crear una cuenta individual por empleado, desactivar el uso compartido y auditar las acciones del turno de noche. |
| 10 | **Intentos fallidos internos repetidos.** Tres usuarios acumulan 4, 3 y 3 fallos de inicio de sesión en el período. | **Hoja `Accesos`:** L00237, L00481, L00895, L01364 (`lortiz35`); L00228, L00385, L00484 (`rpineda53`); L00391, L00525, L01381 (`mlopez40`). | **Baja** | Errores de tecleo o intentos de adivinar credenciales; si no hay bloqueo, podría facilitar un acceso no autorizado. | Aplicar bloqueo temporal y MFA, revisar los horarios y equipos de esos intentos y recordar las buenas prácticas de contraseña. |

## Detalle de los hallazgos principales

### 1. Acceso externo y exportación

La IP 185.220.101.47 no pertenece a los rangos internos de la empresa (10.10–10.21). Entre las 02:10:00 y las 02:25:00 del 2026-11-14 se registraron 37 intentos fallidos consecutivos contra `admin.pa`; a las 02:27:12 hubo un inicio de sesión exitoso y a las 02:31:40 se exportaron las hojas `Empleados` y `Taquilla` completas. Es el único acceso desde una IP pública en todo el archivo: 39 registros en total (37 fallos, 1 inicio de sesión exitoso y 1 exportación).

### 2. Empleado inactivo (E017)

E017 tiene estado `Inactivo` y fecha de baja 2026-10-15. Después de esa fecha realizó 9 ventas por **$120.00** y 9 inicios de sesión exitosos. La nota de su ficha dice que quedó pendiente desactivar el usuario.

### 3. Anulaciones (E026)

E026 realizó 94 ventas, de las cuales 38 están anuladas: **40.43 %**, todas en efectivo y todas en CI-HN01, por **$560.00**. En el resto de la empresa hay 29 anulaciones de 3,167 ventas: **0.92 %**, cerca de la referencia de 1 de cada 100. La concentración es el principal indicio de un patrón anómalo; se recomienda revisión humana y conciliación de caja antes de concluir responsabilidades.

### 4. Descuentos del 100 % (E039)

Las 12 ventas tienen `descuento_pct = 100`, `total = $0.00`, canal `Taquilla` y pago en efectivo. Sumaron 36 boletos. A precio de lista se habrían cobrado **$468.00**. E039 tiene nivel `basico`, cuyo límite es 20 %.

### 5. Ventas fuera de horario (CI-GT02 / E008)

Las 7 ventas ocurrieron entre la 01:12 y las 04:49, fuera del horario 10:00–23:30, y suman **$144.00**. Todas están `Completada`, por lo que sí se contaron en los ingresos del análisis financiero. No se puede saber con estos datos si la hora fue manipulada o si hubo una operación real fuera de turno.

### 6. Cambios de precio (E035)

E035 es `basico`, pero registró tres cambios de precio en CI-NI01. En la hoja `Taquilla` no se encontraron ventas de CI-NI01 a $1.00, $2.00 ni $1.50 después de esos cambios; por lo tanto, el impacto económico directo no se puede confirmar con este archivo. El riesgo de permisos sigue siendo alto.

### 7. Tarjetas completas

Los 15 registros están en la columna `referencia_pago` de `Taquilla`, en ventas `Web` con método `Tarjeta`. No se muestran los números por la política de privacidad. Se debe confirmar si esos datos aparecieron en la exportación del 2026-11-14.

### 8. Contraseña y usuario compartido

- **E046:** tiene una contraseña en texto plano en la columna `notas` de `Empleados`. No se reproduce el valor.
- **E002:** su nota indica que comparte el usuario con los cajeros del turno de noche, lo que rompe la política de usuarios personales.

## Fuentes y columnas por hallazgo

| Hallazgo | Hoja y columnas usadas |
|---:|---|
| 1 | `Accesos`: `id_registro`, `fecha_hora`, `usuario`, `ip`, `accion`, `resultado`, `detalle`; `Empleados`: `id_empleado`, `usuario`, `nivel_acceso`. |
| 2 | `Empleados`: `id_empleado`, `estado`, `fecha_baja`, `notas`; `Taquilla`: `id_venta`, `fecha`, `id_empleado`, `total`, `estado`; `Accesos`: `id_registro`, `fecha_hora`, `usuario`, `resultado`. |
| 3 | `Taquilla`: `id_venta`, `id_empleado`, `id_cine`, `estado`, `metodo_pago`, `total`. |
| 4 | `Taquilla`: `id_venta`, `id_empleado`, `descuento_pct`, `boletos`, `precio_unitario`, `total`, `metodo_pago`, `canal`. |
| 5 | `Taquilla`: `id_venta`, `fecha`, `hora`, `id_cine`, `id_empleado`, `total`, `estado`. |
| 6 | `Accesos`: `id_registro`, `fecha_hora`, `usuario`, `accion`, `detalle`; `Empleados`: `id_empleado`, `nivel_acceso`. |
| 7 | `Taquilla`: `id_venta`, `fecha`, `canal`, `metodo_pago`, `referencia_pago`. |
| 8 | `Empleados`: `id_empleado`, `notas`. |
| 9 | `Empleados`: `id_empleado`, `notas`. |
| 10 | `Accesos`: `id_registro`, `fecha_hora`, `usuario`, `ip`, `resultado`, `detalle`. |

## Revisión de exportaciones y datos de acceso

- **Exportaciones:** hay 19 registros de `exportar_datos`. Los 19 pertenecen a usuarios con nivel `admin`, por lo que **no se encontró una exportación hecha por un rol no autorizado**. La exportación del 2026-11-14 02:31 desde 185.220.101.47 se trata en el hallazgo 1.
- **IPs:** además de la IP pública del hallazgo 1, todas las demás direcciones están en los rangos privados 10.10–10.21. No se encontraron otras IPs públicas.
- **Usuarios:** los 54 usuarios que aparecen en `Accesos` existen en `Empleados`; no se detectaron cuentas desconocidas.
- **Empleados inactivos:** solo E017 está marcado como `Inactivo`, y es el caso del hallazgo 2.
- **Descuentos:** además de los 12 casos del 100 %, los descuentos de 50 % corresponden a Web o App, donde la política permite hasta 50 %. No se encontraron otros descuentos de taquilla por encima del 20 % en usuarios básicos.

## Las 3 acciones más urgentes

1. **Contener el acceso externo:** bloquear 185.220.101.47, deshabilitar y resetear `admin.pa` (E046), revocar sesiones activas, revisar qué se hizo con la exportación del 2026-11-14 y activar MFA y límite de intentos.
2. **Frenar las pérdidas operativas:** desactivar la cuenta de E017, suspender preventivamente a E026 y E039, conciliar caja y efectivo de CI-HN01 y CI-CR01, y revisar las 38 anulaciones y los 12 descuentos del 100 %.
3. **Cerrar los permisos y datos expuestos:** quitar a los básicos el cambio de precios, restringir exportaciones, enmascarar o purgar los 15 números de tarjeta, eliminar la contraseña de las notas de E046 y separar el usuario compartido de E002.

## Nota de seguridad

**Nota de seguridad: 2 / 10.**

La empresa tiene un acceso externo exitoso a una cuenta administrativa con exportación de datos, 15 números de tarjeta completos, una contraseña en texto plano, un empleado inactivo que siguió operando y un patrón de 38 anulaciones en efectivo concentradas en un solo cajero. Son fallas críticas y requieren acción inmediata. La nota no mide la probabilidad de un ataque, sino el nivel de riesgo observado en los datos.
