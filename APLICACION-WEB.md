## TECNOLOGIAS UTILIZADAS

#### 1.1 ANDROID

<div class="text-justify"><p>Debido a que este apartado ya está presente en el proyecto predecesor, se remite al lector la siguiente referencia8, en la que se abordará una detallada explicación de Android.

Por tanto, en el presente documento solo rescataremos aquellas conclusiones que nos sirvan de utilidad, en cuanto a la relación que presenten con el resto de tecnologías aquí expuestas. </p></div>

A continuación, pasaremos a enumerarlas:

*  Android es de uso libre y todas las herramientas y el entorno de trabajo que se ha usado para desarrollar la aplicación de este proyecto son gratuitos (Eclipse, Java, XAMPP, Advanced REST Client, Wireshark, Apache…).

*  Impacto elevado de Android en el mercado actual.


También hemos usado otro proyecto en el cuál se hace un estudio comparativo entre la eficiencia de intercambiar datos JSON o XML desde un dispositivo Android.

Por un lado, rescatando las conclusiones del autor expuestas en la correspondiente subsección9, queda justificada la elección de JSON en nuestro proyecto para comunicar la aplicación Android y el servicio web REST. Y por otro, haciendo referencia al correspondiente anexo10 sobre el estudio de la cuota de mercado actual en España queda justificado el uso de Android.

#### 1.2 JSON

<div class="text-justify"><p>Debido a que este apartado ya está presente en el proyecto predecesor, se remite al lector a los antecedentes, en la que se abordará una detallada explicación de JSON.</p></div>

#### 1.3 XAMPP

<div class="text-justify"><p>XAMPP es un paquete de instalación independiente de plataforma, software libre, que consiste principalmente en el sistema de gestión de bases de datos MySQL, el servidor web Apache y los intérpretes para lenguajes de script: PHP y Perl. El nombre proviene del acrónimo de X (para cualquiera de los diferentes sistemas operativos), Apache, MariaDB, PHP, Perl. El programa se distribuye bajo la licencia GNU y actúa como un servidor web libre, fácil de usar y capaz de interpretar páginas dinámicas.</p></div>

####  1.4 POSTMAN REST CLIENT

<div class="text-justify"><p>Advanced Rest Client es una extensión de Chrome que nos permite lanzar peticiones a servicios o APIs RestFul. Puedes hacer cualquier tipo de petición además de las habituales GET, POST, PUT y DELETE. Permite pasar parámetros a las peticiones y muestra el resultado devuelto por el servicio que queremos probar.

En este proyecto, esta extensión se ha utilizado para comprobar datos de la Base de datosr<p></p></div>

####  1.5 R STUDIO

<div class="text-justify"><p>RStudio es un entorno de desarrollo integrado (IDE) para el lenguaje de programación R, dedicado a la computación estadística y gráficos. Incluye una consola, editor de sintaxis que apoya la ejecución de código, así como herramientas para el trazado, la depuración y la gestión del espacio de trabajo.

RStudio está disponible para Windows, Mac y Linux o para navegadores conectados a RStudio Server o RStudio Server Pro (Debian / Ubuntu, RedHat / CentOS, y SUSE Linux). RStudio tiene la misión de proporcionar el entorno informático estadístico R. Permite un análisis y desarrollo para que cualquiera pueda analizar los datos con R.</p></div>

####  2 DIAGRAMA DE LA BASE DE DATOS

<div class="text-justify"><p>Para tener un diseño conceptual de la base de datos a implementar, es necesario realizar un diagrama de entidad relación, en el cual se representa la composición de las entidades y sus relaciones. 

Cada entidad simboliza un objeto o concepto que se describe en la base de datos de la aplicación. En otras palabras, son elementos que intervienen directamente en el sistema de datos que se quiere crear y están compuestos de atributos que describen las características de dicho objeto</p></div>

<p align="center"><a href="https://imgur.com/afUcx6G"><img src="https://i.imgur.com/afUcx6G.jpg" title="source: imgur.com" /></a></p>


####  3  DESARROLLO DE LA APLICACIÓN WEB 


####  3.1  CONEXIÓN CON LA BBDD

<div class="text-justify"><p>Hemos utilizado varios lenguajes para la creación de la web, en concreto, la conexión con la base de datos y las peticiones a esta se han realizado en PHP. A continuación, se muestran dichas partes del código. </p></div>

 - Conexion base de datos

```android
$enlace = mysql_connect('127.0.0.1:3306',  'id7385267_yerko', '123prueba'); 
if  (!$enlace) {     die('No pudo conectarse: ' . mysql_error()); } 
```

 - Peticiones

```android
$sql = "select * from fiware.datos 
where idCliente like ‘MiBand%'";  $hay_cliente=mysql_query($sql); 
```

####  3.2  IMPORTACION DE DATOS A R STUDIO

<div class="text-justify"><p>En este reporte se detallara los recursos empleados desde el lenguaje de programacion R para la importacion de datos en formato JSON a partir de esta URL.


Primero, se necesitan cargar tres librerias o paquetes que nos permitiran el manejo de los datos.</p></div>

1. RCurl
2. tidyverse
3. tidyjson
4. magrittr
5. lubridate
6. ggfortify
7. factoextra
8. ROCR
9. caret
10. e1071


La primera libreria nos servira para poder acceder al contenido en linea. La segunda segunda libreria, por el contrario, nos permitira emplear pipes o tuberias con sintaxis (%>%). Por ultimo, tidyjson permite manejar los datos en formato JSON. Adicionalmente, solo para mejorar la sintaxis, se emplea la libreria magrittr para el uso de mas tuberias.

Es por eso, que nuestro script empieza con la importación de estas librerias.

```R
library(tidyjson)
library(tidyverse)
library(RCurl)
library(lubridate)
library(ggfortify)
library(factoextra)
library(magrittr)
library(ROCR)
library(caret)
library(e1071)
```

Despues de haber cardago dichas librerias. Procedemos a importar los datos el link provisto.

```R
DB_link <- "https://yerkoveralezama.000webhostapp.com/miBandServicio/obtener_datos.php?fbclid=IwAR0DwjGgkRCZFN0roZ_pmjgdgHHNWNGd6ooJ67nPRJYHNThLfgNDctXjLDg"
raw_data <- getURL(DB_link)
```

Ahora que tenemos los datos cargados en momoria local. Procedemos a manipularlos y colocarlos en el formato deseado. Nos damos cuenta que dichos datos estan ordenados en formato de arrays anidados. Por lo que, el primer nivel corresponde al atributo estado, seguido del segundo nivel datos, donde se almacenan los datos deseados.

Por esto, el primer nivel en desglosar es estado.

```R
all_data <- raw_data %>% spread_values(ESTADO = jnumber("estado")) %>% 
```

Ahora, podemos escalar al segundo nivel donde se encuentran alojados los datos. Para esto, primero insertaremos el nombre del segundo nivel (datos) y juntaremos los datos en el segundo nivel del array.

```R
all_data <- raw_data %>% spread_values(ESTADO = jnumber("estado")) %>% 
  enter_object("datos") %>% 
  gather_array("array.index2") %>% 
```

Despues de esto, para extraer cada atributo de los datos, emplearemos la siguiente estructura spread_values(ID= jnumber(“id”)). En donde ID es el nombre de la columna de datos que se crearan, mientras id es el nombre del atributo en formato JSON. De esta menera, tenemos la siguiente sintaxix.

```R
all_data <- raw_data %>% spread_values(ESTADO = jnumber("estado")) %>% 
  enter_object("datos") %>% 
  gather_array("array.index2") %>% 
  spread_values(IDBAND = jnumber('idband')) %>% 
  spread_values(IDPERSONAL = jnumber("idPersonal")) %>% 
  spread_values(NOMBRE = jstring("nombre")) %>% 
  spread_values(PASOS = jnumber("pasos")) %>% 
  spread_values(PRE_CARD = jnumber("pre_card")) %>% 
  spread_values(FECHA = jstring("fecha")) %>%
  select(-document.id, -ESTADO, -array.index2) %>%  as.data.frame %>% 
  separate(FECHA, c("date", "hour", "trash1", "trahs2"), sep = ' ') %>% 
  select(-starts_with("tra")) %>% unite("FECHA", date, hour, sep = " ") %>% 
  mutate(FECHA = as.POSIXct(FECHA, format = "%d-%m-%Y %H:%M") ) %>% 
  mutate(RUTINA = as.numeric(format(FECHA, format = "%d")),
         MINUTE = as.numeric(format(FECHA, format = "%M")) ) %>% 
  mutate(EJERCICIO = discretize(MINUTE)) %>% 
  group_by(NOMBRE) %>% 
  mutate(RUTINA = paste("RepeticiÃ³n:",as.numeric(as.factor(RUTINA))) )
```

## Metadata

```R
metadata_link <- "https://yerkoveralezama.000webhostapp.com/miBandServicio/obtener_datos_personales.php?fbclid=IwAR1Gj5Hp6Y3YBx6HcMP-P0yBmcoP8zFQIe4dnfdQ8rQkx2h3QT2PKMdr8_4"
raw_metadata <- getURL(metadata_link)
```

## Preparando Metadata

```R
metadata <- raw_metadata %>% spread_values(ESTADO = jnumber("estado")) %>% 
  enter_object("datos") %>% gather_array("array.index2") %>% 
  spread_values(IDPERSONAL = jnumber("idPersonal")) %>% 
  spread_values(NOMBRE = jstring("nombre")) %>% 
  spread_values(TALLA = jnumber("talla")) %>% 
  spread_values(PESO = jnumber("peso")) %>% 
  select(-document.id, -ESTADO, -array.index2) %>% 
  mutate(CONDICION = ifelse(IDPERSONAL <= 19, "Control", "PCV")) %>% 
  as.data.frame()

allDB <- merge(all_data, metadata)  

PCA_data <- allDB %>% 
  select(NOMBRE, MINUTE, RUTINA, PRE_CARD) %>% 
  distinct(NOMBRE, MINUTE, RUTINA, .keep_all = T) %>% 
  spread( key = MINUTE, value = PRE_CARD) %>%
  left_join({metadata %>% select(NOMBRE, CONDICION)}, by = "NOMBRE")

PCA <- as.matrix(PCA_data[-c(1:2, 39)])
PCA[is.na(PCA)] <- 0
rownames(PCA) <- make.names(PCA_data$NOMBRE, unique = T)

PCA_analisis <- prcomp(PCA)

server <- function(input, output) {
```

## Cosas para la pestaña de datos
## Salida de tabla de datos

```R
output$da.tab <- DT::renderDataTable(datatable({all_data %>% select(-PASOS, -MINUTE, -IDBAND)}, extensions = 'Buttons',
                                                 style = "bootstrap",
                                                 filter = list(position = 'top', clear = T, plain = F),
                                                 options = list(pageLength = 10, dom = 'Bfrtip', 
                                                                buttons = 
                                                                  list('copy', 'print', list(
                                                                    extend = 'collection',
                                                                    buttons = c('csv', 'excel', 'pdf'), 
                                                                    text = 'Download')
                                                                  )
                                                 )
  )
  )
```

## Cosas para el explorador de datos
For tab: Killed

```R
output$RutinaControl <- renderPlot({
   PLT <- plot_rutine(input$controlPatient)
   
   PLT
 })
  
 output$RutinaPCV <- renderPlot({
   PLT <- plot_rutine(input$PCV)
   
   PLT
 })
 
 output$PCA <- renderPlot({
   autoplot(PCA_analisis, data = PCA_data) + 
     geom_point(aes(colour = CONDICION, size = 3)) +   theme_bw() +
     guides(size = F) + theme(legend.position="bottom")
 })
  
 output$variable <- renderPlot({
   plt <- fviz_pca_contrib(PCA_analisis, choice = "var", axes = 1) 
   plt <- plt + coord_flip() + xlab("Minuto") +
     ylab("ContribuciÃ³n (%)") + title("ContribuciÃ³n de varibles a la PC 1")
   plt
 })
 
 output$confusion <- DT::renderDataTable(datatable({
   switch (input$TypeModel,
           "logit" = {
             allDB %<>% mutate(CONDICION = factor(CONDICION))
             train <- allDB %>% filter(RUTINA %in% "RepeticiÃ³n: 1")
             test <- allDB %>% filter(RUTINA %in% "RepeticiÃ³n: 2")
             
             model <- glm(CONDICION ~ PRE_CARD, family = binomial(link='logit'),
                          data = train)
             fitted <- predict(model, test, type = "response")
             fitted <- ifelse(fitted > 0.5, "PCV", "Control")
           },
           "logit-PCA" = {
             PCs_raw <- as.data.frame(PCA_analisis$x)[1:2]
             PCs_raw <- cbind(PCs_raw, CONDICION = as.factor(PCA_data$CONDICION),
                              RUTINA = PCA_data$RUTINA)
             
             train <- PCs_raw %>% filter(RUTINA %in% "RepeticiÃ³n: 1")
             test <- PCs_raw %>% filter(RUTINA %in% "RepeticiÃ³n: 2")
             model <- glm(CONDICION ~ PC1 + PC2, family = binomial(link='logit'),
                          data = train)
             
             fitted <- predict(model, test, type = "response")
             fitted <- ifelse(fitted > 0.5, "PCV", "Control")
           }
   )
   confusion <- confusionMatrix(factor(fitted), test$CONDICION)$table
   confusion <- matrix(confusion, nrow = 2, byrow = T)
   colnames(confusion) <- c("Control", "PCV")
   rownames(confusion) <- c("Control", "PCV")
   return(confusion)
 }))
 
 
 output$merito <- DT::renderDataTable(datatable({
   switch (input$TypeModel,
           "logit" = {
             allDB %<>% mutate(CONDICION = factor(CONDICION))
             train <- allDB %>% filter(RUTINA %in% "RepeticiÃ³n: 1")
             test <- allDB %>% filter(RUTINA %in% "RepeticiÃ³n: 2")
             
             model <- glm(CONDICION ~ PRE_CARD, family = binomial(link='logit'),
                          data = train)
             fitted <- predict(model, test, type = "response")
             fitted <- ifelse(fitted > 0.5, "PCV", "Control")
           },
           "logit-PCA" = {
             PCs_raw <- as.data.frame(PCA_analisis$x)[1:2]
             PCs_raw <- cbind(PCs_raw, CONDICION = factor(PCA_data$CONDICION),
                              RUTINA = PCA_data$RUTINA) 
             
             train <- PCs_raw %>% filter(RUTINA %in% "RepeticiÃ³n: 1")
             test <- PCs_raw %>% filter(RUTINA %in% "RepeticiÃ³n: 2")
             model <- glm(CONDICION ~ PC1 + PC2, family = binomial(link='logit'),
                          data = train)
             
             fitted <- predict(model, test, type = "response")
             fitted <- ifelse(fitted > 0.5, "PCV", "Control")
           }
   )
   merito <- confusionMatrix(factor(fitted), test$CONDICION)$byClass[c(1, 2, 11)]
   merito <- data.frame(merito)
   colnames(merito) <- "Valor"
   return(merito)
 }))
 
 
 
}

```

####  3.3  PREPARANDO EL DASHBOARD

<div class="text-justify"><p>En este reporte se detallara los recursos empleados desde el lenguaje de programacion R para la visualización de los datos .


Primero, se necesitan cargar las librerias o paquetes que nos permitirán exploración de los datos.</p></div>

1. shiny
2. shinydashboard
3. ggplot2
4. plyr
5. plotly
6. DT
7. ggthemes

La primera libreria nos servira crear fácilmente aplicaciones web interactivas (apps) que permiten a los usuarios facilita el uso de Shiny para crear paneles de control . La tercera libreria, toma como referencia una metodología de visualización de datos llamada The Grammar of Graphics, la idea es describir los mapeos visuales para poder armar visualizaciones complejas sin preocuparnos por la parte dificil. La cuarta libreria, es un conjunto de herramientas para un conjunto común de problemas: necesita dividir una estructura de datos grande en partes homogéneas, aplicar una función a cada pieza y luego combinar todos los resultados de nuevo. la quinta libreria ploty, crea gráficos interactivos con calidad de publicación en línea. la sexta libreria DT, este paquete proporciona una función datatable()para mostrar datos R a través de la biblioteca DataTables. Por ultimo la libreria ggthemes, permite Algunos temas adicionales, geoms y escalas para 'ggplot2'. Proporciona temas y escalas 'ggplot2'.

Es por eso, que nuestro script empieza con la importacion de estas librerias.

```R
library(shiny)
library(shinydashboard)
library(ggplot2)
library(plyr)
library(plotly)
library(DT)
library(ggthemes)
```

## Preparando articulos de la barra lateral

```R
sidebar <- dashboardSidebar(
  width = 250,
  sidebarMenu(
    menuItem("Dashboard", tabName = "dashbd", icon = icon("dashboard")),
    menuItem("Base de Datos", tabName = "datafile", icon = icon("th")),
    menuItem("AnÃ¡lisis Personalizado", icon = icon("navicon"), tabName = "graphs", 
             menuSubItem("Pacientes Control", tabName = "p1", icon = icon("user")), 
             menuSubItem("PCV", tabName = "p2", icon = icon("male")), startExpanded = T),
    menuItem("Data Analysis", tabName = "model", icon = icon("line-chart"),
             menuSubItem("AnÃ¡lisis Exploratorios", tabName = "explore"),
             menuSubItem("Modelos de ClasificaciÃ³n", tabName = "ModelosCla"),
             menuSubItem("Bechmarking", tabName = "benchmark")),
    br(),
    br(),
    br(),
    br(),
    br(),
    br(),
    br(),
    br(),
    br(),
    br(),
    br(),
    hr(),
    # email sharing link
    menuItem("Feedback & suggestion", icon = icon("envelope-o"),
             href = "mailto:?ow.raza@hotmail.com?subject=Feedback on VAS app"),
    # source code link
    menuItem("Source code", icon = icon("file-code-o"), 
             href = "https://github.com/oraza/sectarianviolencePK"),
    # github fork link
    menuItem("Fork me @ github", icon = icon("code-fork"), 
             href = "https://github.com/oraza/sectarianviolencePK") 
  )
)
```


## Preparando articulos del cuerpo
##HOME##
```R
body <- dashboardBody(
  tabItems(
    tabItem(tabName = "dashbd",
            fluidRow(
              valueBoxOutput("vbox1", width = 6),
              valueBoxOutput("vbox2", width = 6)),
            h2("Monitoreo de pacientes con problemas cardiovasculares en la realizaciÃ³n de rutinas
                de ejercicios mediante algoritmos de clasificaciÃ³n discreta",  align = "center", style = "font-family: 'times'; color:red"),
            br(),
            br(),
            p("Esta plataforma web es desarrollada como parte del programa de data science.
              Tiene la finalidad de presentar de forma resumida y eficÃ¡z tanto el anÃ¡lisis
              de datos, como la visualizaciÃ³n de los mismos.", style = "font-family: 'times'"),
           
            fluidPage(
              fluidRow(
                br(),
                br(),
                br(),
                column(
                  h3("Acerca del Proyecto", align = "center", style = "font-family: 'times'; color:red"),
                  p("Una breve descripciÃ³n del diseÃ±o experimental",
                    style = "font-family: 'times'"),
                  width = 4,
                  align = "left"
                  
                ),
                column(
                  h3("CÃ³mo usarla", style = "font-family: 'times'; color:red"),
                  p("Esta plataforma tiene tres secciÃ³n principales; base de datos,
                    modelo discreto y anÃ¡lisis personalizado. En la secciÃ³n de base de datos
                    se presentan las muestras representativas del total de la base de datos
                    para brindar al usuario una breve comprensiÃ³n de la misma. En la secciÃ³n
                    de modelo discreto se encuentra los resultados de la creaciÃ³n y evaluaciÃ³n
                    delo modelo realizado. Por Ãºltimo, en la secciÃ³n de anÃ¡lisis personalizado
                    se encuentran las estadÃ­sticas por paciente", 
                    style = "font-family: 'times'"), 
                  width = 8,
                  align = "left"
                ),
                br(),
                br()
                  )
                ),
            br()
    ),  
    tabItem(tabName = "datafile",
            box(title = "Datos recuperados con dispositivos tipo wereable (Xiaomi Miband 2)",
                HTML('Los datos son recuperados de la base de datos disponible en el siguiente
                     <a href = "https://yerkoveralezama.000webhostapp.com/miBandServicio/obtener_datos.php?fbclid=IwAR0DwjGgkRCZFN0roZ_pmjgdgHHNWNGd6ooJ67nPRJYHNThLfgNDctXjLDg"> link</a>'),
                br(),
                width = 12, 
                DT::dataTableOutput('da.tab'))  
    ),
    tabItem(tabName = 'ModelosCla',
            
            fluidRow(
              column(width = 12,
                     box(width = 12, title = "Elejir un Modelo", solidHeader = T,
                         status = "info",
                         p("AquÃ­ Puedes elejir entre cinco modelos de clasificaciÃ³n distintos.
                           Todos fueron realizados con una particiÃ³n de los datos del 50% para
                           entrenamiento y el 50% para una validaciÃ³n cruzada. La tabla de confusiÃ³n
                           y parÃ¡metros de eficiencia son presentados."),
                         selectInput("TypeModel", "Modelos",
                                     c("RegresiÃ³n LogÃ­stica" = "logit",
                                       "RegresiÃ³n LogÃ­stica-PCA" = "logit-PCA",
                                       "LDA" = "LDA",
                                       "PLS-DA" = "PLS-DA",
                                       "SVM" = "SVM") )) )
            ),
            fluidRow(
              box(width = 7, title = "Tabla de ConfusiÃ³n", solidHeader = T,
                  status = "danger",  DT::dataTableOutput("confusion")  ),
              box(width = 5, title = "Figuras de mÃ©rito de los modelos", solidHeader = T,
                  status = "danger",  DT::dataTableOutput("merito")  )
            )
            
    ),
    
    tabItem(tabName = "explore",
            fluidRow(
              p("En este pestaÃ±a se puede visualizar un anÃ¡lisis exploratorio de los datos obtenidos.
                 El mismo cuenta con un AnÃ¡lisis de Componentes Principales, y la importacia de varibles.
                 Se ha realizado estos anÃ¡lisis en bÃºsqueda de patrones entre los datos, para obtenr un
                 merjor entenedimiento de los mismos"),
              column(width = 5,
                     box(width = 12, title = "PCA", solidHeader = T,
                         status = "danger",
                         plotOutput("PCA")) ),
              column(width = 7,
                     box(width = 12, title = "PCA", solidHeader = T,
                         status = "danger",
                         plotOutput("variable")) )
            ) ),
    
    tabItem(tabName = "p1",
             fluidRow( 
                column(width = 4,
                       box(width = 12, title = "Paciente", solidHeader = T,
                           status = "info",
                           selectInput("controlPatient", "Elejir un Paciente",
                                       c("Juan Perez" =  "Juan Perez",
                                         "Victor Chacon" = "Victor Chacon")) )
                ),
                column(width = 8, 
                       box(width = 12, title = "Rutina", solidHeader = T,
                           status = "danger",
                           plotOutput("RutinaControl")  ) )
              )  
    ),
    tabItem(tabName = "p2",
              fluidRow( 
                column(width = 4,
                       box(width = 12, title = "Paciente", solidHeader = T,
                           status = "info",
                           selectInput("PCV", "Elejir un Paciente",
                                       c("Carlos Vigo" =  "Carlos Vigo",
                                         "Diego Castro" = "Diego Castro",
                                         "Eduardo Diaz" = "Eduardo Diaz")) )
                ),
                column(width = 8, 
                       box(width = 12, title = "Rutina", solidHeader = T,
                           status = "danger",
                           plotOutput("RutinaPCV")))
              ) 
    )
  )
)
## Putting them together into a dashboardPage

ui <- dashboardPage( 
  skin="yellow",
  # add this -> navbarMenu()
  dashboardHeader(
    title="Data Science",
    titleWidth = 250,
    #Facebook Sharing
    tags$li(class = "dropdown",
            tags$a(href = "http://www.facebook.com/sharer.php?u=https://ow-raza.shinyapps.io/sectarianviolencePK/", 
                   target = "_blank", 
                   tags$img(height = "20px", 
                            src = "fb2.png")
            )
    ),
    # Linkedin link
    tags$li(class = "dropdown",
            tags$a(href = "http://www.linkedin.com/shareArticle?mini=true&url=https://ow-raza.shinyapps.io/sectarianviolencePK/", 
                   target = "_blank", 
                   tags$img(height = "20px", 
                            src = "linkedin.png")
            )
    ),
    # Twitter link
    tags$li(class = "dropdown",
            tags$a(href = "http://twitter.com/share?url=https://ow-raza.shinyapps.io/sectarianviolencePK/  &text= my first shiny app @reye27",
                   target = "_blank",
                   tags$img(height = "20px", 
                            src = "twitter.png")
            )
    ),
    # Github link
    tags$li(class = "dropdown",
            tags$a(href = "https://github.com/oraza",
                   target = "_blank",
                   tags$img(height = "20px", 
                            src = "github.png")
            )
    )
  ),
  sidebar,
  body
)
```
