# Proyecto Clase 6: Ana decide qué delegar del reporte semanal de ventas

## 1. Descripción del proyecto

Este proyecto consiste en diseñar un flujo de trabajo con inteligencia artificial para automatizar la elaboración del reporte semanal de ventas de Distribuidora Solmar.

El objetivo es reducir el trabajo manual de Ana, gerente de ventas, sin perder el control sobre la información que se entrega al Director Comercial.

## 2. Flujo de trabajo

El proceso se divide en cinco etapas:

### 1. Disparador
Todos los lunes a las 9:00 a. m. comienza la consolidación de los reportes. El resultado debe estar listo antes de las 11:00 a. m.

### 2. Registro
La IA recibe los reportes de los tres vendedores:
- Beto Ríos.
- Carla Núñez.
- Mauricio Pérez.

Organiza los folios, clientes, montos y estatus de cada venta.

### 3. Decisión
La IA aplica las siguientes reglas:
- Solo cuentan pedidos facturados.
- Se excluyen pedidos cancelados.
- Se excluyen cotizaciones.
- No se cuentan folios repetidos.
- Los pedidos en proceso no cuentan como ventas.
- Los casos sin estatus confirmado pasan a revisión de Ana.

### 4. Respuesta
La IA prepara un borrador que incluye:
- Ventas por vendedor.
- Porcentaje de cumplimiento de la meta individual.
- Total del equipo.
- Porcentaje de cumplimiento de la meta del equipo.
- Operaciones excluidas y sus motivos.

Ana debe aprobar el reporte antes de enviarlo al Director Comercial.

### 5. Evidencia
Se conservan los reportes originales, la tabla consolidada y el reporte final. Ana revisa los resultados cada lunes antes de las 11:00 a. m.

## 3. Lo que no delegaría

No delegaría la autorización final ni el envío del reporte al Director Comercial.

Ana debe comprobar que los montos, folios y estatus sean correctos para evitar errores en la información de la empresa.

## 4. Prueba con los reportes de este lunes

Se analizaron los reportes de los tres vendedores utilizando las reglas establecidas.

### Resultados

| Vendedor | Ventas | Cumplimiento |
|---|---:|---:|
| Beto Ríos | $58,600 | 97.67% |
| Carla Núñez | $69,300* | 115.50% |
| Mauricio Pérez | $41,700 | 69.50% |

*Las ventas de Carla están pendientes de confirmar porque su reporte no especifica el estatus de facturación.*

### Resumen del equipo

- Total confirmado: $100,300.
- Total pendiente de confirmar: $69,300.
- Total posible: $169,600.
- Meta del equipo: $180,000.
- Cumplimiento confirmado: 55.72%.
- Cumplimiento posible: 94.22%.

## 5. Operaciones excluidas

| Vendedor | Operación | Motivo | Monto |
|---|---|---|---:|
| Beto Ríos | Miscelánea Norte | Cancelado | $9,500 |
| Carla Núñez | F-2211 Mercado Verde | Folio duplicado | $22,500 |
| Mauricio Pérez | Hoteles del Valle | En proceso de cierre | $33,000 |

## 6. Revisión del resultado

Se compararon los tres reportes originales con el resultado de la IA.

Se detectó que Beto incluyó una venta cancelada, Carla registró dos veces el mismo folio y Mauricio incluyó un pedido que todavía estaba en proceso.

Se corrigieron las operaciones excluidas y se dejaron las ventas de Carla pendientes de confirmación para evitar errores en el reporte definitivo.

## 7. Conclusión

La inteligencia artificial puede facilitar el trabajo repetitivo de organizar, clasificar y calcular las ventas semanales.

Sin embargo, la supervisión humana sigue siendo necesaria para comprobar los datos y autorizar el reporte final.

De esta manera, Ana ahorra tiempo y mantiene el control de la información que recibe el Director Comercial.

---

**Proyecto:** Clase 6 - Agentes y automatización  
**Empresa:** Distribuidora Solmar  
**Rol:** Ana (Ventas)
