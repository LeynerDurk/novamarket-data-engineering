# NovaMarket — Data Cleaning & Transformation Report

## 1. Objetivo

Documentar las actividades de limpieza, transformación y preparación
de los datos del proyecto NovaMarket.

## 2. Tablas procesadas

Se procesaron ocho tablas del conjunto de datos Olist:

- orders
- order_items
- order_payments
- customers
- products
- sellers
- geolocation
- order_reviews

## 3. Transformaciones realizadas

### 3.1 Normalización de códigos postales

Se convirtieron los códigos postales de clientes, vendedores y
geolocalización a cadenas de texto de cinco caracteres, conservando
los ceros iniciales.

### 3.2 Conversión de fechas

Las columnas de fechas de orders se convirtieron al tipo datetime
de Pandas. Los valores faltantes originales se conservaron.

### 3.3 Anomalías cronológicas

Se crearon indicadores para identificar:

- Fechas de aprobación anteriores a la compra.
- Fechas de entrega al transportista anteriores a la aprobación.
- Fechas de entrega al cliente anteriores a la entrega al transportista.

Se identificaron 1.382 pedidos con al menos una anomalía cronológica.
Los registros se conservaron.

### 3.4 Pedidos entregados con fechas incompletas

Se creó un indicador para identificar pedidos con estado delivered
que presentan fechas de entrega faltantes.

Se identificaron 9 registros y se conservaron sin completar
artificialmente sus fechas.

### 3.5 Productos

Se crearon indicadores para identificar información descriptiva
y física incompleta.

Se identificaron 610 productos con información descriptiva incompleta
y 2 con información física incompleta.

También se identificaron 4 productos con peso igual a cero.
Estos valores se marcaron y se convirtieron en valores faltantes (NaN),
sin eliminar los registros.

### 3.6 Reseñas

Se crearon indicadores para identificar reseñas sin título y sin mensaje.
Los campos de texto faltantes se conservaron sin reemplazarlos
por contenido artificial.

### 3.7 Geolocalización

Se conservaron los registros de geolocalización, incluidos
los duplicados exactos, para preservar la información de origen.
La tabla contiene 261.831 duplicados exactos identificados
durante la exploración.

## 4. Criterios de calidad aplicados

- No eliminar registros únicamente por contener valores faltantes.
- No inventar ni completar fechas o valores desconocidos.
- Identificar anomalías mediante columnas indicadoras.
- Conservar los registros originales cuando no existe evidencia
  suficiente para corregirlos.
- Mantener trazabilidad entre los datos de origen y los procesados.

## 5. Archivos generados

Se exportaron ocho archivos CSV en la carpeta data/processed:

- orders.csv
- order_items.csv
- order_payments.csv
- customers.csv
- products.csv
- sellers.csv
- geolocation.csv
- order_reviews.csv

Los archivos se exportaron sin índice de Pandas y con codificación UTF-8.

## 6. Estado

La fase de limpieza y transformación está completada.
Los archivos procesados están preparados para las siguientes
etapas de integración y carga del proyecto NovaMarket.