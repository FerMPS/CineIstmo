# Análisis de ingresos y ventas — CineIstmo

**Período analizado:** 1 de octubre al 30 de noviembre de 2026  
**Moneda:** dólares estadounidenses (USD)  
**Archivo analizado:** `.claude/datos/CineIstmo_datos.xlsx.ods` (solo lectura; no se modificó)

## Resumen ejecutivo

- **Ingresos totales del período: $72,399.74.**
- **Taquilla:** $48,417.65.
- **Dulcería:** $23,982.09.
- **Boletos vendidos:** 8,347.
- **Cine con menor ocupación:** CI-NI01 (CineIstmo Managua), con 31.56 %.
- **Día con mayor venta promedio:** domingo, con $1,688.82 por día.
- **Día con menor venta promedio:** lunes, con $776.36 por día.
- **Comparación mensual:** noviembre vendió $1,859.26 menos que octubre, una caída de 5.01 %.

> **Fuente general:** hoja `Taquilla`, columnas `fecha`, `pais`, `boletos`, `total` y `estado`; hoja `Dulceria`, columnas `fecha`, `pais` y `total`; hoja `Cines`, columnas `id_cine` y `butacas`.
> **Cálculo:** se sumaron las ventas de taquilla con `estado = Completada` y todos los registros de dulcería. Se excluyeron 67 ventas `Anulada` de taquilla, por un total de $921.20.

---

## 1. Ingresos de taquilla y de dulcería

### Total del período

| Concepto | Ingresos |
|---|---:|
| Taquilla | $48,417.65 |
| Dulcería | $23,982.09 |
| **Total** | **$72,399.74** |

La taquilla aportó el 66.88 % de los ingresos y la dulcería el 33.12 %. Se usaron 3,194 ventas de taquilla completadas. Las 67 ventas anuladas no se contaron como ingreso.

> **Fuente:** hoja `Taquilla`, columnas `total` y `estado`; hoja `Dulceria`, columna `total`.
> **Cálculo:** suma de `total` de las ventas con `estado = Completada`; para dulcería, suma de `total` de sus 3,688 registros. Se comprobó que ningún registro de dulcería está vinculado a una venta anulada.

### Ingresos por país

| País | Taquilla | Dulcería | Total | Boletos |
|---|---:|---:|---:|---:|
| Costa Rica | $11,003.45 | $5,761.29 | $16,764.74 | 1,502 |
| El Salvador | $10,876.70 | $5,822.32 | $16,699.02 | 2,183 |
| Panamá | $9,329.45 | $4,464.00 | $13,793.45 | 1,390 |
| Guatemala | $8,507.85 | $3,511.75 | $12,019.60 | 1,537 |
| Honduras | $7,496.95 | $3,734.84 | $11,231.79 | 1,451 |
| Nicaragua | $1,203.25 | $687.89 | $1,891.14 | 284 |
| **Total** | **$48,417.65** | **$23,982.09** | **$72,399.74** | **8,347** |

> **Fuente:** hoja `Taquilla`, columnas `pais`, `boletos`, `total` y `estado`; hoja `Dulceria`, columnas `pais` y `total`.
> **Cálculo:** suma de `total` por país. En taquilla solo se incluyeron ventas con `estado = Completada`.

---

## 2. Las 5 películas que más dinero generaron

| Nº | Película | Taquilla | Dulcería | Total | Boletos |
|---:|---|---:|---:|---:|---:|
| 1 | Guardianes del Volcán (P01) | $13,971.35 | $6,841.25 | $20,812.60 | 2,371 |
| 2 | La Última Pupusa (P02) | $7,280.80 | $3,040.43 | $10,321.23 | 1,255 |
| 3 | Robots de la Selva (P06) | $5,553.55 | $3,181.68 | $8,735.23 | 952 |
| 4 | Misión Cayo Perdido (P04) | $4,612.60 | $2,671.34 | $7,283.94 | 810 |
| 5 | El Grito del Cadejo (P05) | $4,210.25 | $1,911.96 | $6,122.21 | 730 |

Las 5 películas concentran **$53,275.21**, el 73.59 % de los ingresos totales. Las dos primeras concentran el 43.00 %.

> **Fuente:** hoja `Taquilla`, columnas `id_pelicula`, `total` y `estado`; hoja `Dulceria`, columnas `id_venta_relacionada` y `total`; hoja `Peliculas`, columnas `id_pelicula` y `titulo`.
> **Cálculo:** ingresos de taquilla por película con ventas `Completada`; dulcería asignada a la película mediante `id_venta_relacionada`. Se verificó que no hay enlaces huérfanos ni enlaces a ventas anuladas.

---

## 3. Cine con menor ocupación

La ocupación se calculó como **boletos vendidos en el período ÷ butacas del cine × 100**. No hay datos de funciones ni de horarios por sala, por lo que no se puede calcular una ocupación por función; esta es una medida del período completo.

| Cine | Butacas | Boletos vendidos | Ocupación |
|---|---:|---:|---:|
| **CI-NI01 — CineIstmo Managua** | **900** | **284** | **31.56 %** |
| CI-PA01 — CineIstmo Costa del Este | 1,700 | 885 | 52.06 % |
| CI-CR01 — CineIstmo Escazú | 1,600 | 875 | 54.69 % |
| Promedio de la cadena | 14,210 | 8,347 | 58.74 % |

**El cine con menor ocupación es CI-NI01 (CineIstmo Managua), con 31.56 %.** Su ocupación es 27.18 puntos porcentuales menor que el promedio de la cadena y menos de la mitad del cine con mayor ocupación (CI-GT02, con 73.78 %).

> **Fuente:** hoja `Taquilla`, columnas `id_cine`, `boletos` y `estado`; hoja `Cines`, columnas `id_cine`, `nombre` y `butacas`.
> **Cálculo:** suma de `boletos` de ventas `Completada` por cine ÷ `butacas` del cine × 100.

---

## 4. Días de la semana que más y menos venden

Para comparar de forma justa se usa el **promedio por día**, porque algunos días de la semana aparecen 8 veces y otros 9 en el período.

| Día | Días en el período | Taquilla | Dulcería | Total | Promedio por día | Boletos |
|---|---:|---:|---:|---:|---:|---:|
| Lunes | 9 | $4,614.55 | $2,372.70 | $6,987.25 | $776.36 | 791 |
| Martes | 8 | $4,404.05 | $2,221.01 | $6,625.06 | $828.13 | 760 |
| Miércoles | 8 | $4,761.80 | $2,372.84 | $7,134.64 | $891.83 | 819 |
| Jueves | 9 | $4,762.60 | $2,580.94 | $7,343.54 | $815.95 | 839 |
| Viernes | 9 | $10,221.45 | $4,815.20 | $15,036.65 | $1,670.74 | 1,722 |
| Sábado | 9 | $9,669.25 | $4,403.94 | $14,073.19 | $1,563.69 | 1,690 |
| Domingo | 9 | $9,983.95 | $5,215.46 | $15,199.41 | $1,688.82 | 1,726 |

- **Los que más venden:** domingo y viernes. El domingo tiene el mayor promedio ($1,688.82 por día) y el viernes queda muy cerca ($1,670.74).
- **Los que menos venden:** lunes y martes. El lunes tiene el menor promedio ($776.36 por día); el martes tiene el menor total ($6,625.06) porque solo hay 8 martes en el período.
- El domingo vende 2.18 veces más por día que el lunes.

> **Fuente:** hoja `Taquilla`, columnas `fecha`, `total` y `estado`; hoja `Dulceria`, columnas `fecha` y `total`.
> **Cálculo:** ingreso diario = taquilla `Completada` + dulcería. Promedio por día = suma del día de la semana ÷ cantidad de veces que aparece ese día en el período.

---

## 5. Comparación de ingresos entre octubre y noviembre

| Mes | Días | Taquilla | Dulcería | Total | Promedio por día | Boletos |
|---|---:|---:|---:|---:|---:|---:|
| Octubre 2026 | 31 | $24,815.00 | $12,314.50 | $37,129.50 | $1,197.73 | 4,311 |
| Noviembre 2026 | 30 | $23,602.65 | $11,667.59 | $35,270.24 | $1,175.67 | 4,036 |
| **Diferencia** | -1 | **-$1,212.35** | **-$646.91** | **-$1,859.26** | **-$22.05** | **-275** |
| **Variación** | — | **-4.89 %** | **-5.25 %** | **-5.01 %** | **-1.84 %** | **-6.38 %** |

Noviembre vendió **$1,859.26 menos** que octubre (-5.01 %). La caída se dio tanto en taquilla (-4.89 %) como en dulcería (-5.25 %).

La diferencia de días explica parte de la caída: octubre tuvo 31 días y noviembre 30. Al comparar el promedio por día, la reducción es menor: **-1.84 %**.

> **Fuente:** hoja `Taquilla`, columnas `fecha`, `boletos`, `total` y `estado`; hoja `Dulceria`, columnas `fecha` y `total`.
> **Cálculo:** suma de `total` por mes. Variación = (noviembre − octubre) ÷ octubre × 100.

---

## 6. Tres recomendaciones para la gerencia de CineIstmo

1. **Hacer un plan específico para CI-NI01 (Managua).** Es el cine con menor ocupación: 31.56 %, frente a 58.74 % del promedio de la cadena. Conviene revisar la cartelera y los horarios locales, hacer promociones con empresas y universidades de la zona y medir la ocupación cada semana. La meta inicial puede ser acercarse al promedio de la cadena.

2. **Reforzar las ventas de lunes a jueves.** El lunes promedia $776.36 por día, menos de la mitad que el domingo ($1,688.82). Se recomiendan promociones familiares, combos de taquilla y dulcería, funciones especiales y convenios con colegios o empresas para esos días. Viernes, sábado y domingo ya concentran la mayor demanda.

3. **Aumentar el gasto de dulcería por boleto.** La dulcería aporta $23,982.09, el 33.12 % del ingreso total, con un promedio de $2.87 por boleto vendido. Conviene impulsar combos, venta sugerida en taquilla y promociones en Web y App, y medir el gasto por boleto cada semana. Esto también ayuda a compensar la caída de noviembre.

---

## 7. Fuentes, método y controles

- **Período:** 2026-10-01 a 2026-11-30, según las columnas `fecha` de `Taquilla` y `Dulceria`.
- **Taquilla:** 3,261 registros; 3,194 `Completada` y 67 `Anulada`. Solo las completadas se contaron como ingreso.
- **Dulcería:** 3,688 registros; todos tienen `total` y todos están vinculados a una venta de taquilla existente. Ninguno está vinculado a una venta anulada.
- **Control de fórmulas:** se verificó `total = boletos × precio_unitario × (1 − descuento_pct ÷ 100)` en las 3,261 filas de taquilla, sin diferencias. También se verificó `total = cantidad × precio_unitario` en las 3,688 filas de dulcería, sin diferencias.
- **Ocupación:** se calculó con boletos del período y butacas del cine. El archivo no contiene funciones ni horarios por sala, así que no es una ocupación por función.
- **Privacidad:** no se incluyen nombres completos de empleados ni números de tarjeta. Para el personal se usaría únicamente `id_empleado`.
- **Cifras:** todos los montos están en USD con 2 decimales. Las sumas y porcentajes se calcularon a partir de los datos y pueden presentar diferencias mínimas por redondeo.
- **Archivo original:** no se modificó, renombró ni borró.
