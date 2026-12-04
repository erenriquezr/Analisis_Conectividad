# Analisis_Conectividad
Análisis cuantitativo estadístico de conectividad en municipios productores de café en Nariño

## Descripción del Análisis
El análisis cuantitativo desarrollado en el notebook emplea medidas de tendencia en estadística, así como la aplicación de 3 métodos estadísticos como: comparación de grupos, Regresión lineal múltiple robusta y Regresión logística binaria para analizar el estado actual de la conectividad en municpio productores de café como Buesaco, Chachagüí y La Unión en el departamento de Nariño. 

## Datasets Utilizados
Nombre: conectividad.xlsx y Proveedores_Internet.xlsx

Muestra: 2264 registros distribuidos en 3 municipios productores de café del departamento de Nariño

Referencia: Datos de conectividad y caracterización de proveedores, tecnologías, velocidad y uso de Internet en los 3 municipios seleccionados, provenientes del portal de datos abiertos en Colombia: www.datos.gov.co

## Instrucciones de Ejecución
## Desde Google Colab:
* Descargar el repositorio.
* Subir al drive de google el datasets conectividad.xlsx y Proveedores_Internet.xlsx
* subir en colab el notebook mediante: Archivo --> Subir cuaderno y escoger el archivo Fase2_MetodosCuantitativos.ipynb o Fase2Parte2.ipynb
* Ejecutar el notebook completo
## Desde entorno local (Linux):
* Instalar Python y Jupyter Notebook.
* Instalar dependencias mediante la instrucción pip install -r requirements.txt
* Clonar el repositorio.
* Instalar las dependencias exactas: pip install -r requirements.txt
* Abrir el entorno Jupyter e iniciar el notebook ubicado en /notebooks/Fase2Parte2.ipynb.
* Reiniciar el kernel y ejecutar todas las celdas secuencialmente.
## Estructura del repositorio
/
├── README.md
├── requirements.txt
├── LICENCE.md
├── data/
│   └── Conectividad.xlsx
│   └── Proveedores_Internet.xlsx
└── notebooks/
    ├── Fase_Final_MetodosCuantitativos.ipynb
 
## Licencia y autoría
Código distribuido bajo licencia MIT

Autor: Edgar Rodrigo Enríquez Rosero

Proyecto: Métodos cuantitativos – Parte 2

Entorno: Google Colab/Python – Jupyter Notebook

Doctorado en T.I - UNAD 2026

## Metodología de análisis
El notebook denominado Fase_Final_MetodosCuantitativos.ipynb, ejecuta estadísticas como medidas de tendencia central: Media, Mediana y Moda Medidas de dispersión: Desviación estándar, Rango intercuartílico — IQR, MAD y en la sección posterior se realiza un análisis de visualización científica con modelos y métodos avanzados para el análisis de datos.
Asimismo se incluye un análisis de 3 métodos: Comparación no paramétrica entre grupos Kruskal-Wallis y Mann-Whitney U para contrastar velocidades entre macro-categorías tecnológicas ante distribuciones fuertemente asimétricas, la Regresión lineal múltiple con errores estándar robustos, aislando el efecto del tipo de tecnología frente a municipio, segmento, trimestre y volumen de accesos y por útlimo un análisis de Regresión logística binaria para estimar la probabilidad de alcanzar banda ancha de alta velocidad según la tecnología de acceso.


Regresión logística. Random Forest. Gradient Boosting. La evaluación contempla métricas de clasificación, validación cruzada y procedimientos estadísticos para comparar el desempeño de los modelos.
