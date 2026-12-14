contenido = """# SaludDigital_2026

## 1. Descripción del proyecto

SaludDigital_2026 es un proyecto de procesamiento y análisis de datos
relacionados con la atención de pacientes.

El proyecto contempla la generación de datos, limpieza mediante un
proceso ETL, almacenamiento en MongoDB y elaboración de reportes
estadísticos y gráficos.

## 2. Objetivos

- Generar una base de datos de pacientes.
- Realizar la limpieza y transformación de los datos.
- Almacenar los registros procesados en MongoDB.
- Elaborar reportes y visualizaciones.
- Organizar el proyecto para facilitar su mantenimiento.

## 3. Estructura del proyecto

```text
│
├── data/
│   └── pacientes.csv
│   └── base.csv
│
├── database/
│   └── pacientes_clean.csv
│
├── reports/
│   └── pacientes_atendidos_por_servicio.png
│   └── distribución_por_sexo.png
│   └── distribución_de_edades.png
│   └── promedio_de_montos_por_distrito.png
│
├── ci/
│   └── job_jenkins1.png
│   └── job_jenkins2.png
│   └── job_jenkins3.png
│   └── job_jenkins4.png
│   └── job_jenkins5.png
│
├── git/
│   └── 1er_commit.png
│   └── 2do_commit.png
│   └── 3er_commit.png
│   └── 4to_commit.png
│   └── 5to_commit.png
│   └── 6to_commit.png
│
├── scripts/
│   └── 1_Crear_Carpetas.ipynb
│   └── 2_Crear_Estructura.ipynb
│   └── 3_Generar_Data_Turismo.ipynb
│   └── 4_Proceso_ETL.ipynb
│   └── 5_Loading_MongoDB.ipynb
│   └── 6_Reportes.ipynb
│
├── README.md
```

## 4. Tecnologías utilizadas

- Python
- Jupyter Notebook
- Pandas
- Matplotlib
- MongoDB
- Git y GitHub

## 5. Proceso de ejecución

1. Crear la estructura de carpetas del proyecto.
2. Generar los datos de pacientes.
3. Ejecutar el proceso ETL para limpiar y transformar los datos.
4. Guardar los datos procesados en MongoDB.
5. Generar reportes estadísticos y gráficos.

## 6. Archivos de resultados

Los resultados del proyecto se almacenan en la carpeta `reports/`:

- Gráfico de pacientes por servicio.
- Gráfico de distribución por sexo.
- Histograma de distribución de edades.
- Reporte de pacientes por distrito.
- Resumen general de los datos.

## 7. Instalación de dependencias

Instalar las bibliotecas necesarias con:

```bash
pip install pandas matplotlib pymongo dnspython
```

## 8. Autor

```bash
Proyecto desarrollado aplicando conceptos de Big Data, Vs Code, Python, MongoDB y Jenkins.
Chugden Delgado Diego Cesar
Fecha: 14.12.2026

