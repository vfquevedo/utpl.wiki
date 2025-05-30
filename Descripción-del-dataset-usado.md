# 📊 3. Descripción del dataset usado

El conjunto de datos es una versión simulada denominada `Carseats`, que representa las ventas de sillas de auto para niños en 400 ubicaciones. Los datos fueron divididos en dos fuentes:

- **30% en formato CSV**: descargado desde un repositorio en GitHub.
- **70% en formato SQL**: script ejecutado en una base de datos SQLite.

## Variables incluidas:

| Variable              | Descripción                                                               |
|-----------------------|---------------------------------------------------------------------------|
| `Sales`              | Ventas unitarias (en miles)                                                |
| `PriceComp`          | Precio de la competencia                                                   |
| `Income`             | Ingreso promedio de la comunidad                                           |
| `Advertising`        | Presupuesto de publicidad local                                            |
| `Population`         | Tamaño de la población local                                               |
| `Price`              | Precio del producto                                                        |
| `ShelfLocation`      | Ubicación en la estantería (Mala, Media, Buena)                            |
| `Age`                | Edad promedio de la población local                                        |
| `Education`          | Nivel educativo promedio                                                   |
| `Urban`              | Zona urbana (`Yes` / `No`)                                                 |
| `US`                 | Ubicación en EE. UU. (`Yes` / `No`)                                        |
| `HighSales`          | Ventas altas (> 8 unidades): 1, bajas: 0 (generada a partir de `Sales`)    |
