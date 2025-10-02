# Streamlit – Impacto de la Falta de Integración (Costes, Tiempos, Experiencia)

Calculadora/simulador para comparar escenarios **Sin Integración** vs **Con Integración** y cuantificar impactos en:
- Coste logístico sobre ventas
- Tiempo medio de entrega y OTIF
- Costes por exceso de stock / roturas
- Costes por transporte correctivo
- Proxy de experiencia de cliente (penalizaciones, devoluciones)

## Ejecutar
```bash
pip install -r requirements.txt
streamlit run app.py
```
1. Comparación de KPIs con y sin Integración
La integración entre operaciones y logística se traduce en una mejora significativa de las métricas clave, especialmente en el 

Nivel de Servicio y la Eficiencia de Costes.

KPI	Sin Integración	Con Integración	Efecto de la Integración	Fuente
OTIF (On Time In Full)	2.2%	86.7%		+84.5 puntos	
Coste sobre Ventas (%)	9.2%	4.5%		-4.7 puntos (reducción del 51%)	
Ventas Reales (€)	1,338,750	1,356,600		+17,850	
Δ Ventas Reales (%)	N/A	1.3%	
El nivel de servicio superior aumenta marginalmente las ventas

Costes Totales (€)	123,385.15	61,381.58		-61,993.57	






Export to Sheets
La conclusión es clara: la falta de integración es un lastre enorme para el negocio, limitando la capacidad de servicio (OTIF) y disparando los costes relativos sobre las ventas.





2. Desglose y Análisis del Ahorro de Costes
El gráfico de desglose de costes (barras apiladas) muestra la distribución de los costes totales con y sin integración.

Costes Totales Aproximados

Sin Integración: ≈ 123,000 € (La barra es significativamente más alta).






Con Integración: ≈ 61,000 € (La barra es mucho menor).





Partidas de Coste y el Impacto de la Integración
El mayor impacto de la integración se observa en la eliminación o drástica reducción de los costes "malos" o 

correctivos.

Penalizaciones (roturas) (Rojo oscuro): Son las más afectadas. Sin integración, las roturas de stock son altas (OTIF 2.2%) , lo que dispara las penalizaciones por no servir a tiempo. Con integración, el mejor 





forecast (una mejora de 15 puntos ) reduce la variabilidad y, por tanto, las roturas y sus penalizaciones, haciendo que esta partida sea casi insignificante.





Transporte (Rosa p 
a
ˊ
 lido): Es el componente más grande de la base. La integración reduce este coste absoluto y como porcentaje del total.



Correctivo (Cian): Este coste, asociado a envíos urgentes o gestión de incidencias por falta de coordinación , desaparece por completo o se minimiza con la sincronización y mejor planificación.





Conclusión del Coste: La integración convierte los costes correctivos y penalizaciones en ahorros, al permitir que la producción y el transporte operen de forma coordinada y predictiva.


3. Análisis de las Series de Tiempo: Demanda vs. Entregado
El gráfico 

Demanda vs Entregado muestra la capacidad de respuesta del sistema ante las variaciones de la demanda diaria.





Demanda (L 
ı
ˊ
 nea gris): Muestra una curva con picos y valles, reflejando su variabilidad del 25%.


Entregado (sin integración) (L 
ı
ˊ
 nea naranja): Esta curva es consistentemente y significativamente más baja que la demanda. Esto indica que el sistema no integrado tiene una capacidad de producción (


1400 unid/día ) y/o transporte limitada o mal gestionada, generando un gran 


desfase entre lo que se pide y lo que realmente llega al cliente. Esto es la causa directa del bajo OTIF (

2.2%).






Entregado (con integración) (L 
ı
ˊ
 nea verde): Esta curva sigue de cerca a la demanda. Esto demuestra que la integración (con mejoras en 


forecast, sincronización y rutas ) permite al sistema 




adaptarse a los picos de demanda y cumplir con las entregas de manera efectiva, elevando el OTIF al 86.7%.



Debate y Conclusiones del Proyecto 3
Valor de la Integración:

El mayor valor se observa en el 

Nivel de Servicio (OTIF), que pasa de ser catastrófico (2.2%) a ser excelente (86.7%).





El impacto en 

Costes es también brutal, con una reducción del 51% en el ratio Coste/Ventas, principalmente al eliminar penalizaciones y costes correctivos.



Inversión Tecnológica Prioritaria:

La 

Mejora de Forecast (reducción de variabilidad) parece ser la de mayor retorno , ya que ataca la raíz de las 


roturas y las penalizaciones (el componente de coste más volátil). Al planificar mejor, toda la cadena se sincroniza.


La 

Sincronización Producción-Logística también es clave, ya que aumenta la capacidad efectiva y ayuda a evitar el desfase entre producción y lo que realmente se puede enviar.


Riesgos Restantes:
Incluso con integración, quedan riesgos  como:

Eventos externos no controlables (guerras, pandemias, desastres naturales).

Riesgos de proveedores críticos o problemas de calidad no simulados.

Agotamiento de la capacidad de producción o transporte si la demanda media sube por encima de los límites base simulados (capacidad de producción: 1400, capacidad de transporte: 1300).

Ya resolví la Guía de Uso del Proyecto 3 con los datos del PDF en una respuesta anterior. Como el flujo de la guía de uso implica un debate grupal al final, el siguiente paso lógico sería abordar las **preguntas de debate** y resumir el impacto clave de la integración.

## Resumen del Impacto Clave de la Integración (Proyecto 3)

[cite_start]La simulación muestra que la **integración** de las operaciones (producción, *forecast*) y la logística (transporte, *stock*) genera una mejora radical en los resultados financieros y de servicio, pasando de un entorno ineficiente a uno altamente competitivo[cite: 90].

| Métrica | Sin Integración (Escenario Base) | Con Integración (Escenario Mejorado) | Impacto |
| :--- | :--- | :--- | :--- |
| **OTIF (On Time In Full)** | [cite_start]2.2% [cite: 7] | [cite_start]86.7% [cite: 12] | [cite_start]**Aumento de 84.5 puntos porcentuales** [cite: 7, 12] |
| **Coste/Ventas** | [cite_start]9.2% [cite: 13] | [cite_start]4.5% [cite: 14] | [cite_start]**Reducción del 51%** (4.7 puntos) [cite: 13, 14] |
| **Costes Totales (€)** | [cite_start]123,385.15 [cite: 90] | [cite_start]61,381.58 [cite: 90] | [cite_start]**Ahorro de $61,993.57$** [cite: 90] |

---

## [cite_start]Preguntas de Debate del Proyecto 3 [cite: 243, 244, 245]

[cite_start]Con base en los resultados anteriores, se pueden discutir las siguientes preguntas clave[cite: 243, 244, 245]:

### [cite_start]1. ¿Dónde se nota más el valor de la integración: en costes o en nivel de servicio? [cite: 243]

El mayor valor se nota en el **Nivel de Servicio (OTIF)**, aunque el impacto en costes es impresionante.
* [cite_start]**Servicio:** El OTIF pasa del 2.2% (casi nulo y potencialmente catastrófico para la reputación) al 86.7%[cite: 7, 12]. Este salto asegura la supervivencia del negocio y fideliza al cliente.
* [cite_start]**Costes:** El gran ahorro de costes ($61,993.57$) proviene principalmente de eliminar los **costes correctivos y penalizaciones** (roturas)[cite: 232, 85]. [cite_start]El bajo OTIF *sin integración* ($2.2\%$) implica que el sistema está pagando constantemente por fallar[cite: 7].

### [cite_start]2. ¿Qué inversión tecnológica tendría mayor retorno: *forecast*, rutas u sincronización interna? [cite: 244]

[cite_start]La inversión con mayor retorno es en **Mejora de *Forecast*** (predicción de demanda)[cite: 216].
* [cite_start]**Razón:** Al mejorar el *forecast* (una de las palancas de la integración, que se simula con una $\downarrow$ de variabilidad del $\text{CV\%}$) [cite: 216][cite_start], se evita la causa principal de los fallos: la **rotura de *stock***[cite: 234]. [cite_start]Al reducir las roturas, se eliminan las costosas **penalizaciones** y los **costes correctivos** de urgencia[cite: 234]. La simulación muestra que el ahorro en estas partidas es la clave de la reducción de los costes totales.

### [cite_start]3. ¿Qué riesgos quedan incluso con integración? [cite: 245]

[cite_start]A pesar de la alta eficiencia (OTIF 86.7% y Coste/Ventas 4.5%)[cite: 12, 14], el sistema integrado aún enfrenta riesgos:
* [cite_start]**Capacidad Dura Limitada:** El sistema sigue limitado por su **capacidad de producción** ($\text{1400 unid/día}$) y **capacidad de transporte** ($\text{1300 unid/día}$)[cite: 34, 75]. Si la demanda supera estos umbrales por un tiempo prolongado, el sistema integrado también fallará, aunque de forma menos severa.
* [cite_start]**Variabilidad Remanente:** Aunque el *forecast* mejora (reduciendo la variabilidad del $25\%$ base) [cite: 27][cite_start], el $13.3\%$ de los pedidos aún no se entregan $\text{On Time In Full}$ (el $100\% - 86.7\%$)[cite: 12], lo que sugiere que hay una variabilidad o fricción inevitable.
* [cite_start]**Coste Fijo de Almacenamiento y Transporte:** Los costes de almacenamiento y transporte son estructurales y no se eliminan, aunque se gestionan mejor[cite: 232, 64, 77]. Un aumento en los costes de energía o transporte podría comprometer la rentabilidad, incluso con una integración perfecta.
