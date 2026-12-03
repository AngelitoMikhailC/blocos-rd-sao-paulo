# Diseño de investigación e identificación

## Pregunta empírica

El estudio considera dos resultados relacionados, pero distintos:

- **Participación en la programación:** si una propuesta aparece vinculada con un desfile municipal programado.
- **Delito reportado:** robos y hurtos registrados en la ventana espacial y temporal que define el cuaderno.

El primer resultado permite evaluar si el subsidio cambia la programación. El segundo se refiere a reportes policiales observados; no mide directamente todo delito ocurrido ni la asistencia al evento.

## Unidad, asignación y tratamiento

La unidad de asignación de la regresión discontinua es la **propuesta postulante**. La variable de asignación es el puntaje del edital, centrado en 82. El umbral separa propuestas a cada lado de la regla de clasificación, sujeto a verificar la regla efectiva de desempate y las decisiones posteriores de recursos y habilitación.

El tratamiento de interés es la **autorización del subsidio**. Si la autorización no coincide perfectamente con quedar a un lado del umbral, el diseño debe tratarse como difuso y reportar la primera etapa. Autorización no equivale necesariamente a desembolso.

Para el resultado de delito, el cuaderno vincula propuestas con desfiles y construye una medida local alrededor de sus ubicaciones y horarios. Esa vinculación no permite atribuir el mismo resultado a varias propuestas independientes cuando comparten lugar y fecha; esas coincidencias requieren tratamiento explícito.

## Estimando conceptual

El efecto causal buscado es el cambio local en el resultado potencial al recibir autorización para el subsidio, para postulantes cercanos al umbral. Conceptualmente, se compara el salto del resultado justo por encima del corte con el salto justo por debajo. En una regresión discontinua difusa, ese salto se interpreta relativo al cambio en la probabilidad de recibir la autorización.

La especificación computacional exacta, el ancho de banda, el polinomio y el ajuste de sesgo se deben leer y reportar desde el cuaderno ejecutado; no se sustituyen por una especificación inventada en este documento.

## Supuestos y validaciones pendientes

1. **Regla verificable:** confirmar qué puntaje oficial y qué regla de desempate determinaban las autorizaciones.
2. **Continuidad local:** en ausencia del subsidio, los resultados potenciales deben cambiar suavemente en el puntaje alrededor del umbral.
3. **No manipulación precisa:** los postulantes no deben poder ordenar exactamente su puntaje alrededor de 82. La masa de empates y el carácter discreto del puntaje hacen especialmente importante esta evaluación.
4. **Primera etapa:** demostrar que estar del lado elegible aumenta la probabilidad de recibir la autorización.
5. **Balance y soporte:** revisar covariables previas y el número de postulaciones a cada lado, para varios anchos de banda.
6. **Vinculación de identidades:** documentar coincidencias exactas, equivalencias manuales y casos no resueltos.
7. **Medición del resultado:** separar eventos programados de eventos efectivamente realizados y tratar las coordenadas aproximadas como una fuente de error.
8. **Interferencia:** considerar desplazamiento de asistentes, delitos o actividad policial entre celdas cercanas, además de eventos simultáneos.

El diseño es local a los postulantes comparables cerca del umbral. No identifica por sí solo el efecto de subsidiar a todos los blocos, a los que no postularon, ni a toda la ciudad.

## Interpretación

La estimación alrededor del puntaje no debe describirse como un efecto causal hasta que la regla de asignación, la primera etapa, la manipulación, el soporte y la medición del resultado sean defendibles. Las estimaciones exploratorias son evidencia descriptiva condicionada al diseño, no una prueba automática de causalidad.
