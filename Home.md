Welcome to the CHALLENGES-OF-PROGRAMATION-HOMEWORK wiki!
R_programming_challenges_only.txt
**1. Filtrar y manipular data frames**
< **# Reto:**
< **# - Filtrar todas las especies que viven en un lago.**
< **# - Ordenar los resultados por tamaño (de mayor a menor).**

# Crear el data frame
> especies <- data.frame(
     especie = c(“Ajolote”, “Rana”, “Serpiente”, “Tortuga”),
     habitat = c(“Lago”, “Río”, “Bosque”, “Lago”),
     tamano = c(30, 10, 150, 50),
     peso = c(150, 25, 1000, 500)
+ )
 
> # Filtrar las especies que viven en un lago y ordenar por tamaño de mayor a menor
 resultado <- especies[especies$habitat == “Lago”, ]
 resultado <- resultado[order(-resultado$tamano), ]

 # Mostrar el resultado
 print(resultado)
 especie habitat tamano peso
4 Tortuga    Lago     50  500
1 Ajolote    Lago     30  150

**2.** **Generación** **de** **gráficos**
< # - Crear un gráfico de dispersión entre Sepal.Length y Sepal.Width, y colorear los puntos según la especie.

# Cargar la librería ggplot2
 library(ggplot2)

 # Crear el gráfico de dispersión
 ggplot(iris, aes(x = Sepal.Length, y = Sepal.Width, color = Species)) +
     geom_point() +
    labs(
        title = “Relación entre Sepal Length y Sepal Width”,
        x = “Sepal Length”,
        y = “Sepal Width”
    ) +
    theme_minimal()
![1000004019](https://github.com/user-attachments/assets/83f24650-b036-4c2a-81db-2228a3b310fd)

**1. Agrupar datos y realizar cálculos agregados**
**< # Agrupar las calificaciones por estudiante y calcular el promedio de calificación por cada uno.**

# Crear el data frame
calificaciones <- data.frame(
+     estudiante = c(“Ana”, “Carlos”, “Lucía”, “Jorge”, “Ana”, “Carlos”, “Lucía”, “Jorge”),
+     asignatura = c(“Matemáticas”, “Matemáticas”, “Matemáticas”, “Matemáticas”, “Historia”, “Historia”, “Historia”, “Historia”),
+     calificacion = c(95, 85, 92, 88, 78, 82, 85, 90)
+ )

> # Agrupar por estudiante y calcular el promedio de calificación
 promedios <- calificaciones %>%
     group_by(estudiante) %>%
    summarise(promedio_calificacion = mean(calificacion))

 # Mostrar el resultado
print(promedios)
 #A tibble: 4 × 2
  estudiante promedio_calificacion
  <chr>                      <dbl>
1 Ana                         86.5
2 Carlos                      83.5
3 Jorge                       89  
4 Lucía                       88.5

**2. Transformación de datos y crear nuevas variables**

< **# Reto:**
< **# Crear una nueva columna con las alturas en metros y mostrar el nuevo data frame.**
# Data frame original
alturas <- data.frame(
  nombre = c("Laura", "Pedro", "Sara", "Miguel"),
  altura_cm = c(160, 175, 150, 180)
)
  nombre altura_cm altura_m
1  Laura       160     1.60
2  Pedro       175     1.75
3   Sara       150     1.50
4 Miguel       180     1.80


# Crear la nueva columna con alturas en metros
alturas$altura_m <- alturas$altura_cm / 100

# Mostrar el data frame actualizado
print(alturas)


**3. Generación de gráficos de barras**
< **# Reto:**
< **# Crear un gráfico de barras para visualizar las ventas mensuales.**

# Cargar la librería ggplot2
> library(ggplot2)

 # Crear el data frame
 ventas <- data.frame(
+     mes = c(“Enero”, “Febrero”, “Marzo”, “Abril”, “Mayo”, “Junio”),
+     ventas = c(12000, 15000, 13000, 16000, 17500, 14000)
+ )
 
 # Crear el gráfico de barras> 
ggplot(ventas, aes(x = mes, y = ventas)) +
     geom_bar(stat = “identity”, fill = “skyblue”) +
    labs(
         title = “Ventas Mensuales”,
        x = “Mes”,
         y = “Ventas ($)”
    ) +
     theme_minimal()
![1000004020](https://github.com/user-attachments/assets/06c948be-d6be-46a4-b3d9-5804d0665c80)

**4. Lectura y escritura de archivos CSV**
**# Reto:**
**# Calcular el total de ingresos por producto (precio * cantidad vendida) y agregarlo como una nueva columna.**
> # Crear el data frame
> productos <- data.frame(
+     producto = c(“A”, “B”, “C”, “D”),
+     precio = c(20, 35, 50, 10),
+     cantidad_vendida = c(100, 200, 150, 250)
+ )
> 
> # Calcular el total de ingresos y agregarlo como una nueva columna
> productos$total_ingresos <- productos$precio * productos$cantidad_vendida
> 
> # Mostrar el resultado
> print(productos)
  producto precio cantidad_vendida total_ingresos
1        A     20              100           2000
2        B     35              200           7000
3        C     50              150           7500
4        D     10              250           2500
 
 # Guardar el data frame en un archivo CSV
 write.csv(productos, “productos_con_ingresos.csv”, row.names = FALSE)

**5. Gráfico de caja (boxplot)**

< **# Reto:**
< **# Crear un gráfico de caja (boxplot) que muestre la distribución de millas por galón (mpg) en **

> install.packages(“ggplot2”)
probando la URL ‘https://cran.rstudio.com/bin/windows/contrib/4.4/ggplot2_3.5.1.zip’
Content type ‘application/zip’ length 5015279 bytes (4.8 MB)
downloaded 4.8 MB

package ‘ggplot2’ successfully unpacked and MD5 sums checked

The downloaded binary packages are in
	C:\Users\Alumno24-B\AppData\Local\Temp\Rtmpeu5t6N\downloaded_packages
 library(ggplot2)
 
 # Cargar los datos
 data(mtcars)
 
 # Crear el gráfico de caja
 ggplot(mtcars, aes(x = factor(cyl), y = mpg)) +
     geom_boxplot(fill = “lightblue”, color = “darkblue”) +
     labs(title = “Distribución de MPG según el número de cilindros”,
          x = “Número de cilindros”,
          y = “Millas por galón (MPG)”) +
     theme_minimal()

![1000004021](https://github.com/user-attachments/assets/7c6ab0a2-fff4-4ac3-8224-8fdd97e9b07b)


