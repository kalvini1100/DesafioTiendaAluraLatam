
# Challenge 2: Alura Store Latam

## 📓 Introduccion

Este es un proyecto o desafio (Chellenge), basado en la analisis de 4 tiendas con archivo CSV que proporciono Alura Latam, hace parte del primer desafio de Data Science de Alura Latam y simula la creacion de 4 tiendas con un dueño solicitando informacion exacta dentro de su analisis.

## 🎯 Objetivo del desafio

Se debe de analizar las 4 tiendas existentes en cuanto a ventas, clasificacion, productos, envios y calificacion de los clientes. Proporcionando luego imagenes con graficos de apoyo que desmuestren el punto relacionado y a su ves explicando lo que solicita del analisis y sus resultados. Luego de sebe de entregar un informe final qu contenga toda esta informacion lo mas clara posible y anexarle un resumen de las 4 tiendas de cual es mas practica, cual se puede vender y cuales son estables.

La idea de todo esto es demostrarle al "Sr. Juan", que tiendas puede ejercer una mayor oportunidad estrategica, ya sea que quiera vender y mantener. Pues a la hora de la verdad es la persona que tomara las decisiones adecuadas luego del informe y sus resultados.

## 💾 Datos obtenidos

Los datos fueron obtenidos mediante la plataforma de Alura Latam con su respectivo direccionamiento y estructura base inicial. Son archivos CSV de la tienda 1 a la 4 y se anexaron de la siguiente manera:

"url = "https://raw.githubusercontent.com/alura-es-cursos/challenge1-data-science-latam/refs/heads/main/base-de-datos-challenge1-latam/tienda_1%20.csv"
url2 = "https://raw.githubusercontent.com/alura-es-cursos/challenge1-data-science-latam/refs/heads/main/base-de-datos-challenge1-latam/tienda_2.csv"
url3 = "https://raw.githubusercontent.com/alura-es-cursos/challenge1-data-science-latam/refs/heads/main/base-de-datos-challenge1-latam/tienda_3.csv"
url4 = "https://raw.githubusercontent.com/alura-es-cursos/challenge1-data-science-latam/refs/heads/main/base-de-datos-challenge1-latam/tienda_4.csv"

tienda = pd.read_csv(url)
tienda2 = pd.read_csv(url2)
tienda3 = pd.read_csv(url3)
tienda4 = pd.read_csv(url4)

tienda.head()"

Los datos anteriores contienen las urls a utilizar y a su vez la estrcutura base de lectura y contienen la informacion base de todo archivo que son transacciones, detalles del producto, precios, costos de envio, calificaciones de los cliente y ubicaciones geograficas.

## 🛠️ Herramientas utilizadas

Las herramientas utilizadas para desarrollar el desafio, fueron las siguientes:

* **Colab:** Como entorno online para el desarrollo e implementacion del codigo .ipynb
* **Librerias:** Se utilizo pandas para la manipulacion y agregacion de datos, Matplplib y Seaborn para la creacion y visualizacion de graficos estaticos, y Folium para generar un mapa interactivo como apoyo.
* **Codigo:** Python como el lenguaje base del proyecto y apoyo de la estructura de html y estilo con css para unos diseños minimos.

## 🚀 Ejecucion del desafio o proyecto

1. Ingreso a a Google colab: https://colab.research.google.com/
2. Iniciar sesion para el guardado adecuado del archivo y su ejecucion (cuenta gmail). 
3. Dirigirse a la barra de tareas y dar click en la opcion de "Archivo" y luego a "Subir cuaderno".
4. Cargar el archivo correspondiente con terminacion .ipynb
5. Por ultimo ejecutar las lineas de codigo que se requieran visualizar.

**❌ Errores comunes:** 
* Cuando se ejecuta en VSC, puede arrojar algunas alarmas de acuerdo a la version o ejecucion por lo que si se sabe corregir no habra inconveniente, por lo que se recomienda colab pues fue desarrollado en ese entorno.

* Las librerias se ejecutan a raiz del orden ejercido, por lo que algunas lineas pueden fallar si no se ejecutan las principales con la palabra "import", que son las librearias necesarias para la ejecucion de los datos o graficar.

* Se recomienda descargar los archivos y no borrar el zip o clonar los archivos de ser necesario, adicional una vez cargado en google colab lo guardara automaticamente pero siempre es bueno tener la base.

* En caso de tener inconvenientes con los direccionamientos de los archivos CSV de las tiendas, se anexa una carpeta extra denominada como "CSV Base", contiene los 4 archivos CSV que se utilizaron para el desafio, esto con el fin de mitigar el error de problemas online o que se requiera utilizar en otro editor de codigo como el Visual Studio Code.

## 📈 Resumen del Análisis Realizado

Se llevaron a cabo los siguientes análisis comparativos entre las cuatro tiendas:

1.  **💰 Ingresos totales:** Comparación de la facturación total generada por cada tienda.
2.  **🏷️ Ventas por categoría:** Análisis de la cantidad de productos vendidos por categoría, identificando las más y menos populares en cada tienda.
3.  **⭐ Calificación promedio:** Calculo y comparación de la satisfacción promedio de los clientes basada en sus calificaciones.
4.  **📦 Productos Más/Menos vendidos:** Identificación de los productos específicos con mayor y menor volumen de ventas (unidades) en cada tienda.
5.  **🚚 Costo de envío promedio:** Comparación del gasto promedio en envíos por transacción para cada tienda.
6.  **👁️ Visualizacion grafica:** Presentacion de graficos para apoyar el resultados de los analisis ralizados de las tiendas.
7.  **📝 Informe final:** Entrega de un informe final con toda la informacion recolectada del analisis, resultados, conclusion y recomendacion.
8.  **🌍 Análisis geográfico (Extra):** Exploración de la distribución geográfica de las ventas utilizando coordenadas de latitud y longitud para identificar posibles patrones espaciales.

Se generaron diversos gráficos (barras, dispersión, pastel) para visualizar estas comparaciones, incluyendo:

*   Ventas totales por tienda.
*   Calificación promedio por tienda.
*   Distribución de categorías.
*   Relación Precio vs. Costo de Envío.
*   Distribución geográfica de las ventas.

---
*Desarrollado para el Challenge ONE - Data Science | Alura Latam + Oracle, por lo que toda la informacion fue suministrada por la institucion educativa como practica del desafio y tiene fines educativos.*