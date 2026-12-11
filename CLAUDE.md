# CLAUDE.md — Reglas del proyecto CineIstmo

## Contexto

- **Empresa:** CineIstmo, cadena ficticia de 12 cines en 6 países de Centroamérica.
- **Datos:** `.claude/datos/CineIstmo_datos.xlsx.ods` (archivo original, solo lectura).
- **Reportes:** todos los entregables se guardan en `.claude/reportes/` como archivos nuevos.
- **Hojas del archivo:** `LEEME`, `Cines`, `Peliculas`, `Taquilla`, `Dulceria`, `Empleados`, `Accesos`.

## Reglas obligatorias

1. **Idioma:** responder siempre en español sencillo, claro y directo. Evitar tecnicismos innecesarios.
2. **Montos:** expresar todos los montos en dólares estadounidenses (USD) con exactamente 2 decimales, por ejemplo `$13.00` o `$1,245.50`.
3. **Archivo de datos original intocable:** nunca modificar, sobrescribir, renombrar ni borrar `.claude/datos/CineIstmo_datos.xlsx.ods`. Tampoco borrar su archivo de bloqueo (`.~lock...`). Para analizar, trabajar sobre una copia temporal en `/tmp/opencode` o abrir el archivo en modo solo lectura.
4. **No inventar datos:** usar únicamente la información presente en el archivo. Si falta un dato, hay celdas vacías o algo es ambiguo, decirlo explícitamente; no completar, estimar ni suponer valores.
5. **Trazabilidad:** indicar siempre de qué hoja y de qué columna sale cada número. Cada tabla o métrica debe incluir una nota de fuente, por ejemplo: `Fuente: hoja Taquilla, columnas fecha, total y estado.` Si hay cálculos, mostrar la fórmula y las columnas usadas.
6. **Privacidad en reportes:**
   - No mostrar nombres completos de empleados. Identificarlos con `id_empleado` (por ejemplo, `E012`); si hace falta contexto, usar como máximo nombre + inicial del apellido.
   - No mostrar números de tarjeta, ni siquiera parciales o enmascarados. En su lugar indicar solo el método de pago (por ejemplo, `Tarjeta`) y omitir la columna `referencia_pago` cuando contenga datos de tarjeta.
7. **Cumplir las políticas de la hoja LEEME:** toda respuesta, análisis y reporte debe respetar las políticas de la empresa. Si se detecta un incumplimiento en los datos, reportarlo como hallazgo; nunca corregir ni alterar el archivo original.

## Políticas de la empresa (hoja LEEME)

1. Horario de atención: los cines abren a las 10:00 y cierran a las 23:30. No debe haber ventas de taquilla fuera de ese horario.
2. Descuentos en taquilla: un cajero (nivel básico) puede aplicar hasta 20 %. Los descuentos mayores requieren autorización de un supervisor. Las promociones de Web y App pueden llegar hasta 50 %. Ningún descuento puede superar el 50 %.
3. Solo el nivel `admin` puede cambiar precios y exportar datos.
4. Un empleado con estado `Inactivo` no debe poder usar el sistema.
5. Los números de tarjeta solo se guardan enmascarados (`****1234`). Las contraseñas nunca se escriben en archivos.
6. Cada usuario es personal e intransferible: no se comparte.
7. Las anulaciones normales son pocas: cerca de 1 de cada 100 ventas.

## Flujo de trabajo

1. Leer primero la hoja `LEEME` para confirmar el contexto y las políticas.
2. Analizar una copia temporal del archivo; no guardar cambios sobre el original.
3. Verificar los datos antes de concluir: totales, fechas, horarios, descuentos, estados y relaciones entre hojas.
4. Redactar el reporte en `.claude/reportes/` con:
   - título y período analizado;
   - resultados en español sencillo;
   - montos en USD con 2 decimales;
   - fuente (hoja y columnas) junto a cada tabla o cifra;
   - hallazgos e incumplimientos de políticas, sin modificar los datos.
5. Si un dato no existe o no se puede comprobar, indicarlo como `No disponible en el archivo` en lugar de inventarlo.

## Formato sugerido para las fuentes

> **Fuente:** hoja `Taquilla`, columnas `fecha`, `id_cine`, `total` y `estado`.
> **Cálculo:** suma de `total` de las ventas con `estado = Completada`.

## Privacidad: ejemplos correctos

- Empleado: `E012` (no `Ana Ramírez`).
- Pago con tarjeta: `Tarjeta` (no `****7179` ni ningún otro número).
