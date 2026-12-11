---
description: Audita la seguridad de los datos de CineIstmo contra las políticas del LEEME
agent: agente-seguridad
---

Usa el agente `agente-seguridad` definido en `.claude/agents/agente-seguridad.md`.

Ejecuta la auditoría de seguridad de CineIstmo con los datos de `.claude/datos/CineIstmo_datos.xlsx.ods` y guarda el reporte en `.claude/reportes/seguridad.md`.

Revisa como mínimo:

- Intentos de inicio de sesión fallidos repetidos y accesos desde direcciones IP fuera de la empresa.
- Empleados dados de baja que siguen usando el sistema.
- Ventas fuera del horario de los cines, anulaciones fuera de lo normal y descuentos no permitidos.
- Cambios de precio y exportaciones de datos hechas por quien no tiene permiso.
- Datos sensibles expuestos: números de tarjeta completos, contraseñas escritas en archivos y usuarios compartidos.

El reporte debe incluir una tabla con número, hallazgo, hoja y registros (ID), gravedad (alta, media o baja), qué podría pasar y qué recomienda. Al final incluye las 3 acciones más urgentes y una nota de seguridad del 1 al 10.

**Regla obligatoria:** solo analiza los datos de CineIstmo. Nunca ataques, escanees, pruebes ni contactes sistemas reales, direcciones IP, redes o servicios. No reproduzcas números de tarjeta ni contraseñas en el reporte. No modifiques el archivo original.
