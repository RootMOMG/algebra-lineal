# algebra-lineal

Material de estudio de **álgebra lineal** con Python y Jupyter, por Omar M.

## Contenido

Los notebooks en `notebooks/` siguen un orden temático: desde escalares, vectores y matrices hasta normas, ortogonalidad, matrices especiales y traza/determinante. Incluyen visualización de vectores y ejercicios de repaso.

| Notebook | Tema |
| --- | --- |
| `00 uso de jupyter.ipynb` | Uso básico de Jupyter |
| `01 escalares vectores matrices tensores.ipynb` | Escalares, vectores, matrices y tensores |
| `01 Dimensión de escalar vector matriz o tensor.ipynb` | Dimensiones |
| `02 transposicion y suma - matrices escalares.ipynb` | Transposición y suma |
| `03 suma de matrices y vectores (broadcasting).ipynb` | Suma y *broadcasting* |
| `04 Producto entre una matriz y un vector.ipynb` | Matriz por vector |
| `05 producto interno entre 2 matrices.ipynb` | Producto interno entre matrices |
| `06 propiedades del producto interno - asociative.ipynb` | Propiedades del producto interno |
| `07 transposicion de un producto de matrices.ipynb` | Transposición de productos |
| `08 Comprobando la solucion de un sistema de ecuaciones lineales.ipynb` | Comprobar soluciones de sistemas |
| `09 Matrices identidad inversa singular.ipynb` | Identidad, inversa y singularidad |
| `10 Aplicación de la inversa de una matriz para resolver un sistema de ecuaciones.ipynb` | Inversa para resolver sistemas |
| `11 Ejemplos de sistemas de ecuaciones lineales sin solucion.ipynb` | Sistemas sin solución |
| `12 Visualizar vectores.ipynb` | Visualización de vectores |
| `13 Combinaciones lineales.ipynb` | Combinaciones lineales |
| `14 Espacios y subespacios.ipynb` | Espacios y subespacios |
| `15 Vectores li y Id.ipynb` | Independencia lineal |
| `16 Matriz cuadrada.ipynb` | Matrices cuadradas |
| `17 Que es una norma y su uso.ipynb` | Normas: introducción |
| `18 Tipos de normas.ipynb` | Tipos de normas |
| `19 Producto interno expresado con normas.ipynb` | Producto interno y normas |
| `20 Matriz diagonal - Simetrica y propiedades.ipynb` | Diagonal y simétricas |
| `21 Vectores ortogonales - matrices ortogonales y propiedades.ipynb` | Ortogonalidad |
| `22 Matrices ortogonales y sus propiedades.ipynb` | Matrices ortogonales |
| `23 La traza y el determinante.ipynb` | Traza y determinante |
| `Repaso cuestionario - respuestas y explicaciones.ipynb` | Repaso tipo cuestionario |

En `notebooks/funciones_auxiliares/` hay utilidades de apoyo (por ejemplo `graficarVectores.ipynb`).

## Requisitos

- Python 3.8 (recomendado con Conda)
- Dependencias: ver `environments.yml`

## Entorno Conda

```bash
conda env create -f environments.yml
conda activate algebra-lineal
```

Luego abre Jupyter desde la raíz del proyecto o desde `notebooks/` según prefieras.
