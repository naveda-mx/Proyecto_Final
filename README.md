# Ahorro formal en México | ENIF 2024

El cuaderno reproduce en Python la selección de variables realizada en la hoja **Datos** del libro de trabajo del equipo. Se usa el ZIP de la ENIF con su estructura original. No hace falta descargar archivos, abrir Excel ni extraer el ZIP de los microdatos.

## Ejecución en una máquina limpia

Se validó el cuaderno con Python 3.14.2. Abre una terminal en la carpeta que contiene este README y crea un entorno virtual.

```bash
python -m venv .venv
```

Activa el entorno con `.\.venv\Scripts\Activate.ps1` en PowerShell o con `source .venv/bin/activate` en macOS y Linux. Después ejecuta

```bash
python -m pip install -r requirements.txt
python -m jupyterlab
```

1. Abre **01_preparacion_datos.ipynb**, el único cuaderno de esta etapa, en la raíz del repositorio.
2. Selecciona el kernel Python 3 del entorno y ejecuta *Restart Kernel and Run All Cells*.
3. Comprueba que las verificaciones pasen y que la última celda indique los cinco archivos regenerados.

También se puede ejecutar el cuaderno completo desde la raíz en el entorno activado con

```bash
jupyter nbconvert --to notebook --execute --inplace 01_preparacion_datos.ipynb
```

No hay procedimientos aleatorios en este cuaderno. Los recuentos son muestrales y no ponderados. Esta etapa no produce gráficos ni aplica filtros laborales.

## Archivos

| Ruta | Contenido |
|---|---|
| `datos/originales/conjunto_de_datos_enif_2024_csv.zip` | Paquete de INEGI. Sólo se leen TMODULO, su diccionario y sus catálogos. |
| `datos/procesados/enif_seleccion.csv` | Selección inicial de 39 campos. |
| `datos/procesados/enif_ampliada.csv` | Misma selección con p12_1 y p12_2, mencionadas en el diccionario del equipo. |
| `resultados/tablas/variables_elegidas.csv` | Descripciones oficiales, rango, cobertura y procedencia de las variables. |
| `resultados/tablas/catalogos.csv` | Claves y descripciones de cada catálogo. Leer como texto para preservar los ceros iniciales. |
| `resultados/tablas/control_ahorro.csv` | Verificación de los saltos de la pregunta 5.6 por producto. |

Los cinco CSV son salidas reemplazables. El ZIP en `datos/originales/` es el único insumo. Para mantener los ceros iniciales de la llave al volver a leer las bases, usa `pd.read_csv(ruta, dtype={"llavemod": "string"})`.

## Procedencia y verificación

Fuente: INEGI y CNBV, [Encuesta Nacional de Inclusión Financiera 2024](https://www.inegi.org.mx/programas/enif/2024/#datos_abiertos). La selección de campos, los bloques y los cuadros son elaboración propia. Los códigos y enunciados provienen del diccionario y los catálogos incluidos en el paquete de datos abiertos.

La referencia de comparación es la hoja Datos de Datos_ENIF_2024(2).xlsx. Su huella se calculó de forma independiente a partir de las celdas del libro y se incorporó al cuaderno. Se compara el encabezado y cada fila en orden, usando enteros en base diez sin ceros a la izquierda, blancos vacíos, tabulación entre campos, LF al final de cada fila y codificación UTF-8 sin BOM. La verificación se hace antes de restaurar la longitud de la llave en los CSV. Si cambia la selección en el futuro, conserva esta verificación de la réplica inicial y trabaja sobre una copia.

La asistencia de IA en programación, documentación y comprobación de la selección se detalla al final del cuaderno. Las cifras se obtienen ejecutando Python sobre la ENIF.
