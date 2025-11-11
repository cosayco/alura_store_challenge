# Desafío Data Science - Alura Store

Este proyecto corresponde al **primer desafío de Data Science** de Alura Latam. El objetivo es ayudar al Sr. Juan a decidir **qué tienda de la cadena Alura Store debe vender** para iniciar un nuevo emprendimiento.

## 🎯 Objetivo
Analizar datos de ventas, rendimiento y reseñas de **4 tiendas** de Alura Store para identificar la tienda menos eficiente y presentar una recomendación final basada en los datos.

## 📂 Datos
Cada tienda tiene un archivo CSV con las siguientes columnas:
- `Producto`
- `Categoría del Producto`
- `Precio`
- `Costo de envío`
- `Fecha de Compra`
- `Vendedor`
- `Lugar de Compra`
- `Calificación`
- `Método de pago`
- `Cantidad de cuotas`
- `lat`, `lon`

## 🔍 Análisis realizado
1. **Facturación total y por tienda**  
   - Se calcula como `Precio + Costo de envío`.
2. **Ventas por categoría**  
   - Identificación de categorías más vendidas.
3. **Calificación promedio por tienda**  
   - Evaluación de reseñas de clientes.
4. **Productos más y menos vendidos por tienda**  
   - Ranking por cantidad de ventas.
5. **Costo de envío promedio por tienda**  
   - Comparación de costos logísticos.
6. **Ranking final y recomendación**  
   - Basado en facturación, calificación y costos de envío.

## 📊 Visualizaciones
Se incluyen gráficos generados con **Matplotlib**:
- Gráfico de barras: Facturación por tienda.
- Gráfico de barras horizontales: Ventas por categoría.
- Gráfico de barras: Calificación promedio por tienda.
- (Opcional) Gráfico adicional para costos de envío.

## ✅ Recomendación
La tienda menos eficiente se determina considerando:
- Menor facturación.
- Peor calificación promedio.
- Mayor costo de envío.

El resultado se muestra en el notebook con un **ranking y recomendación automática**.