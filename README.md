# Análisis de nombres registrados por año (1922-2014)

Análisis exploratorio de un dataset de datos abiertos de Argentina con los nombres registrados cada año. Uní varios archivos CSV en uno solo, limpié las inconsistencias que tenían los nombres y después agrupé y analicé los datos con Pandas. Con Matplotlib armé gráficos para ver cómo se reparten los registros por año, cuál fue el nombre más popular de cada año y cómo evolucionaron los nombres María y Juan.

## Fuente de los datos

El dataset se llama **Nombres de personas físicas** y lo publica el Registro Nacional de las Personas (RENAPER) en el portal de datos abiertos del Estado argentino, bajo licencia Creative Commons Attribution 4.0. La página de referencia es [datos.gob.ar/dataset/otros-nombres-personas-fisicas](https://datos.gob.ar/dataset/otros-nombres-personas-fisicas).

Son varios archivos CSV con tres columnas (`nombre`, `cantidad` y `anio`) que, una vez unidos, suman más de 9,7 millones de filas. Descargué los archivos desde el portal y, al momento de subir este proyecto, algunos enlaces de descarga ya no funcionaban. Por eso dejé en el repositorio una copia comprimida de los CSV (`datosgob.zip`), respetando la licencia y citando la fuente original.

## Qué hice

1. **Unión de archivos.** Recorrí la carpeta con `os.listdir` y concatené todos los CSV en un único DataFrame, guardando una copia del original.
2. **Exploración.** Revisé forma, tipos de datos, nulos, espacios en blanco, paréntesis, puntos, diferencias de mayúsculas y minúsculas, y el rango de años.
3. **Limpieza.** Eliminé nulos, saqué espacios sobrantes, pasé los nombres a formato Title, borré las aclaraciones entre paréntesis y descarté nombres vacíos, demasiado cortos o con caracteres que no son letras. También quité los que empezaban con letras repetidas, que eran probables errores de carga.
4. **Agrupación.** Sumé las cantidades de los registros con el mismo nombre y año.
5. **Columnas nuevas.** Agregué la cantidad de palabras de cada nombre y el porcentaje que representa cada nombre dentro de su año.
6. **Visualización.** Armé tres gráficos para responder las preguntas del análisis.

## Resultados principales

- El año con más personas registradas fue **1993**.
- El nombre más popular en todo el rango es **Juan Carlos**.
- El nombre más largo del dataset tiene 11 palabras.
- El dataset limpio cubre los años **1922 a 2014**.

### Gráficos

- **Porcentaje de registros por año.** Gráfico de barras que muestra cuánto aporta cada año al total.
- **Nombre más popular de cada año.** Gráfico de barras con el nombre ganador escrito sobre cada barra.
- **Evolución de María y Juan.** Gráfico de líneas con una estrella marcando el año de mayor cantidad de cada nombre.

## Dato atípico en 1936

En el gráfico de María aparece una caída muy brusca en 1936. Al revisar los datos vi que ese año solo hay 8 registros con ese nombre, mientras que en 1935 y 1937 hay más de 900. Lo más probable es que sea un error de la fuente original y no un cambio real en la población.

Pensé en eliminar esas filas, pero decidí **no tocarlas** para respetar la integridad de los datos. Prefiero señalar el problema en el análisis antes que esconder un error de calidad de la fuente.

## Decisiones de limpieza

Hice una limpieza básica y no una exhaustiva. Quedan algunos valores raros, pero no afectan los cálculos que me interesaban, ya que María y Juan están bien cargados y los máximos, porcentajes y evoluciones funcionan correctamente. Los nombres con guiones o apóstrofes los consideré inválidos para priorizar la uniformidad de nombres simples.

## Tecnologías

- Python
- Pandas
- Matplotlib
- Jupyter Notebook

## Cómo ejecutarlo

1. Cloná el repositorio.
2. Instalá las dependencias con `pip install pandas matplotlib jupyter`.
3. Descomprimí `datosgob.zip` al lado del notebook, de forma que quede una carpeta llamada `datosgob` con los CSV adentro.
4. Abrí `analisis_nombres_por_anio.ipynb` y ejecutá las celdas en orden.

## Estructura del proyecto

```
.
├── analisis_nombres_por_anio.ipynb
├── datosgob.zip
└── README.md
```
