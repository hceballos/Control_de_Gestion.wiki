![](https://raw.githubusercontent.com/hceballos/Contador-Auditor/master/Fuentes_y_uso/Fuentes_y_uso.png)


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
Teniendo como input la estructura del libro mayor con los registros contables de los últimos 5 años (219.600 registros), se busca responder las siguientes preguntas:<br>

¿Qué tipo de gastos está financiando el banco?<br>
¿Qué tipo de ingresos tiene ese banco?<br>
¿Cómo se han distribuido gastos e ingresos mes a mes durante este año?<br>
¿Cuál es el saldo mensual?<br>
¿Cuál es la sumatoria por cada ítem?

Tiempo de ejecución: 1,5 segundos

<h3>¿POR QUÉ se quiere hacer?</h3>
Permite ver el empleo de fondos que ha hecho la empresa (en este caso 1 banco) y la forma en que esas utilizaciones fueron financiadas.

<h3>¿CUÁNTO se quiere hacer?</h3>
METAS<br>
1) Reemplazar los procesos manuales que muchas personas usan para manipular datos en Excel y/o Access.<br>
2) Potenciar el rendimiento en el análisis de información.

<h3>¿CÓMO se va hacer?</h3>
En esta ocasión utilizaremos la biblioteca pandas, ya que proporciona su función “pivot_table”, similar a tablas dinámicas de Excel.<br>
Este artículo se centrará en explicar la función de panda pivot_table y cómo usarla para el análisis de datos.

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
<h3>3) Construir consulta por según saldos de la semana actual.</h3>

```python
consulta  = "\
SELECT \
    cuenta, \
    fecha, \
    tipo, \
    nombreccosto, \
    debe, \
    haber \
FROM \
    MovimientosTabla LEFT JOIN Ccostos \
    ON MovimientosTabla.CENTRO_DE_COSTO = Ccostos.CCOSTO \
WHERE \
    cuenta like '1-01-02-002%'  \
    and fecha between date('NOW', 'START OF YEAR') and date('NOW') \
ORDER BY \
    TIPO DESC "
```

<h3>4) Lectura de consulta SQL en DataFrame.</h3>

```python
datos = pd.read_sql_query(consulta, cnx)
```
<h3>5) Creamos columnas:</h3>
1) 'SALDO' : toma la diferencia entre los movimientos de cargos y abonos.<br>
2) Editamos columna 'NOMBRECCOSTO' : si en la columna 'NOMBRECCOSTO' no se encuentra datos, asignamos 'N/A' por defecto.

```python
datos['SALDO'] = datos['DEBE'] - datos['HABER']
datos['NOMBRECCOSTO'] = ['N/A' if x is None else x for x in datos['NOMBRECCOSTO']]
```
<h3>6) Construir consulta cálculo años anteriores como saldo inicial del año actual.</h3>

```python
consulta2 = " \
SELECT \
    CUENTA, \
    FECHA, \
    TIPO, \
    CENTRO_DE_COSTO as NOMBRECCOSTO, \
    sum (debe-haber) as SALDO \
FROM \
    MovimientosTabla \
WHERE \
    fecha between '2014-01-01' and '2017-12-31' \
    and cuenta like '1-01-02-002%' \
ORDER BY \
    TIPO DESC"
```
<h3>7) Lectura de consulta saldo inicial.</h3>

```python
datos2 = pd.read_sql_query(consulta2, cnx)
```

<h3>8) Asignación de valores a las siguientes columnas:</h3>

```python
datos2['FECHA'] = "2018-01-01"
datos2['TIPO'] = "Inicial"
datos2['NOMBRECCOSTO'] = "SALDO INICIAL"
datos2['DEBE'] = 0
datos2['HABER'] = 0
```
<h3>9) Anexo los datos del año actual con los datos de los años anteriores</h3>

```python
frames = datos2.append(datos)
df = pd.DataFrame(frames)
```
<h3>10) De la columna Fecha extraemos el mes</h3>

```python
df['FECHA'] = pd.DatetimeIndex(df['FECHA']).month
```



<h3>11) Clasificamos, agrupamos y sumamos con la función 'pivot_table'</h3>

```python
df = pd.pivot_table(df,
                    index = ["CUENTA", "TIPO", "NOMBRECCOSTO"],
                    values = ["SALDO"],
                    columns = ["FECHA"],
                    aggfunc = [np.sum],
                    fill_value = 0,
                    margins = True
                    )

columns = {'sum': 'Costos / Ingresos Relacionados al Banco', 'SALDO': 'Saldo Mensual', 1: 'Ene', 2: 'Feb', 3: 'Mar',4: 'Abr', 5: 'May', 6: 'Jun',7: 'Jul', 8: 'Ago', 9: 'Sep', 10: 'Oct', 11: 'Nov',12: 'Dic', 'All': 'Acumulado'}
index = {'All': ' Total'}

x = df.rename(columns=columns, index=index)
x.style.format("{:,.0f}")
```
<h3>12) Exportar información a formato Excel.</h3>

```python
writer = pd.ExcelWriter('Fuentes y uso de fondos.xlsx', engine='xlsxwriter')
x.to_excel(writer, sheet_name='Pandas')
writer.save()
```


<h3>Código Completo:</h3>

El código también está disponible [Aquí](https://bit.ly/2qjDtSq) . <br>
Siéntete libre de descargar y utilizar mi contenido.<br>

<h3>Resultado en Excel:</h3>

![](https://raw.githubusercontent.com/hceballos/Contador-Auditor/master/Comparaci%C3%B3n_de_cuentas_contables/shotExcel.png)

<h3>Resultado en Html:</h3>

![](https://raw.githubusercontent.com/hceballos/Contador-Auditor/master/Comparaci%C3%B3n_de_cuentas_contables/shotHtml.png)