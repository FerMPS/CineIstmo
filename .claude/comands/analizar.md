---
description: Analiza los ingresos, películas, ocupación y ventas de CineIstmo
agent: agente-analista
---

Usa el agente `agente-analista` definido en `.claude/agents/agente-analista.md`.

Ejecuta el análisis completo de CineIstmo con los datos de `.claude/datos/CineIstmo_datos.xlsx.ods` y guarda el reporte en `.claude/reportes/analisis.md`.

Incluye obligatoriamente:

1. Ingresos de taquilla y de dulcería: en total y por país.
2. Las 5 películas que más dinero generaron.
3. El cine con menor ocupación, calculado como boletos vendidos ÷ butacas del cine.
4. Los días de la semana que más venden y los que menos venden.
5. La comparación de ingresos entre octubre y noviembre.
6. Tres recomendaciones para la gerencia de CineIstmo.

Reglas:

- Responde en español sencillo.
- Usa montos en dólares con 2 decimales.
- Indica la hoja y las columnas de origen de cada número.
- Excluye las ventas anuladas del ingreso de taquilla e indica cuántas fueron.
- No inventes datos ni modifiques el archivo original.
- No muestres nombres completos de empleados ni números de tarjeta.
- Cumple las políticas de la hoja `LEEME`.
