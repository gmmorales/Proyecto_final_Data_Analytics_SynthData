# Proyecto final: Data Analytics — SynthData

Proyecto final del curso de Data Analytics con Python de Talento Tech. El repositorio contiene un notebook que recorre un flujo de análisis de ventas y marketing: desde la carga y preparación de los datos hasta el análisis y la presentación de resultados mediante gráficos.

## Objetivo

Analizar las ventas de 2024 junto con las campañas de marketing y los datos de clientes para:

- Revisar la calidad de los datos y preparar los conjuntos para el análisis.
- Explorar ventas, productos, categorías y comportamiento temporal.
- Calcular estadísticas descriptivas y relaciones entre variables.
- Consolidar métricas comerciales y de marketing por producto.
- Comunicar hallazgos mediante visualizaciones estáticas e interactivas.

## Contenido del repositorio

```text
.
├── datasets/
│   ├── clientes.csv
│   ├── marketing.csv
│   └── ventas.csv
├── docs/
│   ├── presentacion.pptx
│   └── Sets de datos.pdf
├── synthdata.ipynb
└── README.md
```

- [`synthdata.ipynb`](./synthdata.ipynb): notebook principal con las etapas del análisis.
- [`datasets/`](./datasets/): archivos CSV de ventas, marketing y clientes.
- [`docs/`](./docs/): presentación y documento de referencia sobre los conjuntos de datos.

## El notebook

[`synthdata.ipynb`](./synthdata.ipynb) es un **Jupyter Notebook**: combina celdas de texto con celdas de código Python. Debe ejecutarse en orden, de arriba hacia abajo, porque las etapas posteriores utilizan los datos y variables creados en las anteriores.

El notebook está organizado en cuatro etapas:

1. **Recopilación y preparación:** carga de datos, exploración inicial y revisión de calidad.
2. **Preprocesamiento y limpieza:** tratamiento de valores faltantes y duplicados, transformación de datos e integración de ventas con marketing.
3. **Análisis:** estadísticas descriptivas, evolución temporal, correlaciones y consolidación de métricas por producto.
4. **Visualización:** gráficos con Matplotlib y Seaborn, y un dashboard interactivo con Plotly.

## Requisitos

- Python 3.11 o superior.
- Jupyter Notebook/JupyterLab, o Visual Studio Code con las extensiones **Python** y **Jupyter**.
- Las bibliotecas de Python:
  - `pandas`
  - `numpy`
  - `matplotlib`
  - `seaborn`
  - `plotly`

## Preparar el entorno

Desde una terminal, clona el repositorio y entra en su carpeta:

```bash
git clone https://github.com/gmmorales/Proyecto_final_Data_Analytics_SynthData.git
cd Proyecto_final_Data_Analytics_SynthData
```

Crea y activa un entorno virtual. En Linux o macOS:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

En Windows (PowerShell):

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Instala Jupyter y las bibliotecas utilizadas:

```bash
python -m pip install --upgrade pip
python -m pip install jupyter ipykernel pandas numpy matplotlib seaborn plotly
```

## Abrir y ejecutar

### Desde Visual Studio Code

1. Abre la carpeta del repositorio en VS Code.
2. Abre `synthdata.ipynb`.
3. En el selector de kernel, elige el intérprete de Python del entorno `.venv`.
4. Ejecuta las celdas en orden.

Si el entorno virtual no aparece como kernel, registra su intérprete con:

```bash
python -m ipykernel install --user --name synthdata --display-name "Python (SynthData)"
```

Luego selecciónalo desde el selector de kernel del notebook.

### Desde la terminal

Con el entorno virtual activado, ejecuta:

```bash
jupyter notebook synthdata.ipynb
```

También puedes iniciar JupyterLab con `jupyter lab` y abrir el notebook desde el navegador.

## Datos de entrada

El notebook trabaja con los siguientes archivos:

- `ventas.csv`: transacciones de venta, con producto, precio, cantidad, fecha y categoría.
- `marketing.csv`: campañas por producto y canal, con costos y fechas.
- `clientes.csv`: datos demográficos y de ingresos de clientes.

**Carga de datos:** actualmente, la celda de carga del notebook lee los tres CSV desde GitHub, desde la rama `develop`. Por lo tanto, esa ejecución necesita conexión a internet. Los archivos también están incluidos en `datasets/`.

Si prefieres utilizar los CSV locales (por ejemplo, si no tienes conexión), en la celda de carga de `synthdata.ipynb` reemplaza la ruta remota por:

```python
path = "datasets/"
```

La celda debe usar esa ruta al llamar a `pd.read_csv`, por ejemplo `pd.read_csv(path + "ventas.csv")`.

## Instalación de Plotly

Plotly es necesario para ejecutar la celda del dashboard interactivo. Si aparece `ModuleNotFoundError: No module named 'plotly'`, instala la biblioteca **en el mismo entorno/kernel seleccionado para el notebook**:

```python
%pip install plotly
```

Reinicia el kernel después de instalarla y vuelve a ejecutar las celdas necesarias. La instrucción también está anotada junto a los imports de Plotly en el notebook.

## Resultados

Los análisis, tablas y gráficos se generan al ejecutar las celdas del notebook. El dataset consolidado final se conserva en memoria como `df_consolidado_final`; la exportación a CSV aparece comentada en el notebook y no se genera automáticamente.

## Solución de problemas

- **No se encuentra una biblioteca:** confirma que instalaste las dependencias en el intérprete seleccionado por el kernel, no en otro Python del sistema.
- **No se pueden cargar los CSV:** comprueba la conexión a internet o configura la ruta local `datasets/` como se indica arriba.
- **El notebook muestra variables no definidas:** ejecuta las celdas anteriores en orden o reinicia el kernel y selecciona **Run All**.
