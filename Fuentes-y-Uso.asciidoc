![](https://raw.githubusercontent.com/hceballos/Contador-Auditor/master/Comparación_de_cuentas_contables/caratula.png)

¡Hola! Soy Héctor.

Soy Contador Auditor, y me encanta la música, el ajedrez, y más recientemente tengo una obsesión con el lenguaje de programación Python. Tanto es así que decidí iniciar un blog divertido para documentar mis aventuras explorando su utilidad en el mundo de la contabilidad.

Si eres un contador que nunca ha oído hablar de Python o si has oído hablar de él pero no lo has usado, este es el blog para ti. Te aliento a dejar comentarios y sugerencias sobre temas futuros para que podamos explorar Python juntos.

Envíame cualquier idea que tengas a ceballosaviles@gmail.com.

Las publicaciones estarán en mi [GitHub](https://github.com/hceballos), en una de las siguientes categorías:

• Contador Auditor.<br>
• Control de Gestión.<br>
• Análisis de Datos.<br>
<br>
Siéntete libre de descargar y utilizar mi contenido.

Saludos, 

<h4>Héctor Ceballos Avilés</h4>

-----------
<br>
Sin vueltas, vamos al grano.

<h3>¿QUÉ se quiere hacer?</h3>
Comparar los saldos de todas las cuentas contables de la misma entidad en otras fechas, respecto de su saldo actual, 1 semana, 1 mes y 1 año atrás.


<h3>¿POR QUÉ se quiere hacer?</h3>
Si la información financiera de una empresa no es comparable, no es útil.<br>
La comparabilidad permite contrastar la información contable y ayuda a tomar mejores decisiones.

<h3>¿PARA QUÉ se quiere hacer?</h3>
Para permitir a los usuarios identificar y analizar las diferencias y similitudes con la información de la misma entidad a lo largo del tiempo.

<h3>¿CUÁNTO se quiere hacer?</h3>
METAS<br>
1) Reemplazar los procesos manuales que muchas personas usan para manipular datos en Excel y/o Access.<br>
2) Potenciar el rendimiento en el análisis de información.

<h3>¿CÓMO se va hacer?</h3>
1) Importación de librerías.<br>
2) Conexión con base de datos<br>
3) Construir consulta según saldos de la semana actual.<br>
4) Construir consulta según saldos de la semana anterior.<br>
5) Construir consulta según saldos del mes anterior.<br>
6) Construir consulta según saldos del año anterior.<br>
7) Exportar información a formato Excel.<br>
8) Exportar información a formato HTML.<br>

<h3>¿A QUIÉNES va dirigido?</h3>
Esta guía está dirigida a todos aquellos contadores y profesionales en general que buscan ampliar sus conocimientos sobre el manejo de grandes volúmenes de información, generar información util y aumentar el rendimiento del trabajo diario.


<h3>1) Importación de librerías.</h3>

```python
import sqlite3
import numpy as np
import pandas as pd
```
<h3>2) Conexión con base de datos.</h3>

```python
cnx = sqlite3.connect('data.db')
```
<h3>3) Construir consulta según saldos de la semana actual.</h3>

```python
SELECT 
    *
FROM
    (SELECT 
        cuenta, 
        Sum(debe-haber) AS current_week 
    FROM 
        MovimientosTabla 
    WHERE 
        fecha between date('NOW', '-5 YEARS', 'START OF YEAR') and date('NOW') 
    GROUP BY 
        cuenta 
    HAVING 
        cuenta LIKE '%' 
        AND [current_week]<>0 
    ORDER BY 
        cuenta asc 
    )
```

<h3>4) Construir consulta según saldos de la semana anterior.</h3>

```python
SELECT 
    *
FROM
    (SELECT 
        cuenta, 
        Sum(debe-haber) AS last_week 
    FROM 
        MovimientosTabla 
    WHERE 
        fecha between date('NOW', '-5 YEARS', 'START OF YEAR') and date('NOW', '-7 DAYS') 
    GROUP BY 
        cuenta 
    HAVING 
        cuenta LIKE '%' 
        AND [last_week]<>0 
    ORDER BY 
        cuenta asc 
    )
```
<h3>5) Construir consulta según saldos del mes anterior.</h3>

```python
SELECT 
    *
FROM
    (SELECT 
        cuenta, 
        Sum(debe-haber) AS last_month 
    FROM 
        MovimientosTabla 
    WHERE 
        fecha between date('NOW', '-5 YEARS', 'START OF YEAR') and date('NOW', '-1 MONTHS') 
    GROUP BY 
        cuenta 
    HAVING 
        cuenta LIKE '%' 
        AND 
        [last_month]<>0 
    ORDER BY 
        cuenta asc 
    )
```
<h3>6) Construir consulta según saldos del año anterior.</h3>

```python
SELECT 
    *
FROM
    (SELECT 
        cuenta, 
        Sum(debe-haber) AS last_year 
    FROM 
        MovimientosTabla 
    WHERE 
        fecha between date('NOW', '-5 YEARS', 'START OF YEAR') and date('NOW', '-1 YEAR') 
    GROUP BY 
        cuenta 
    HAVING 
        cuenta LIKE '%' 
        AND 
        [last_year]<>0 
    ORDER BY 
        cuenta asc 
    )
```
<h3>7) Exportar información a formato Excel.</h3>

```python
writer = pd.ExcelWriter('Comparabilidad_de_estados_financieros.xlsx', engine='xlsxwriter')
datos.to_excel(writer, sheet_name='Todas las cuentas')
writer.save()
```

<h3>8) Exportar información a formato HTML.</h3>

```python
datos.to_html('Comparabilidad_de_estados_financieros.html')
```

<h3>Código Completo:</h3>

El código también está disponible [Aquí](https://bit.ly/2qjDtSq) . <br>
Siéntete libre de descargar y utilizar mi contenido.<br>

<h3>Resultado en Excel:</h3>

![](https://raw.githubusercontent.com/hceballos/Contador-Auditor/master/Comparaci%C3%B3n_de_cuentas_contables/shotExcel.png)

<h3>Resultado en Html:</h3>

![](https://raw.githubusercontent.com/hceballos/Contador-Auditor/master/Comparaci%C3%B3n_de_cuentas_contables/shotHtml.png)