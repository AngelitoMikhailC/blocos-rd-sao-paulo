# Carnaval de Rua de São Paulo (2025): subsídios, desfiles y denuncias

Repositorio de documentación para el estudio del edital municipal de fomento a blocos, la programación del Carnaval de Rua y los reportes policiales de robo y hurto en São Paulo durante 2025.

**Autores:** Camila Alejandra Paz Gómez y Angel Mikhail Chuquimia Paco  
**Estado:** investigación en desarrollo; las estimaciones no deben interpretarse como causales hasta superar las validaciones descritas abajo.

## Preguntas

1. ¿El acceso al subsidio modifica la probabilidad de que un bloco aparezca en la programación municipal?
2. ¿Qué cambio en los reportes de robo y hurto se observa alrededor de los eventos programados, y qué parte de ese cambio puede atribuirse al subsidio?

La estrategia principal explora una regresión discontinua alrededor del puntaje de referencia de 82 puntos del edital. El parámetro de interés sería local a las propuestas postulantes cercanas al umbral, no un efecto promedio para todos los blocos ni para toda la ciudad.

## Diseño y cautelas

El puntaje es discreto y hay propuestas exactamente en el umbral. Antes de sostener una interpretación causal es necesario verificar la regla administrativa de desempate, la versión del puntaje que determina la autorización y la correspondencia entre postulaciones, autorizaciones y desfiles. La programación municipal no certifica por sí misma la realización individual del evento.

Las ubicaciones de los desfiles pueden ser aproximadas y no siempre representan el recorrido completo. La lista de subvenciones registra autorizaciones, no necesariamente pagos. La inclusión en el mapa de 114 blocos periféricos es una clasificación basada en esa fuente, no una definición exhaustiva de periferia.

## Cuaderno y fuentes de trabajo

- [Cuaderno de regresión discontinua en Google Colab](https://colab.research.google.com/drive/1kIFGmvH5iBstG-G9yDLzjUtDssCMfZUV)
- [Consulta estadística de la Secretaría de Seguridad Pública de São Paulo](https://www.ssp.sp.gov.br/estatistica/consultas)
- [Portaria conjunta municipal del 30 de enero de 2025](https://legislacao.prefeitura.sp.gov.br/portaria-conjunta-sao-paulo-turismo-s-a-spturis-secretaria-municipal-de-cultura-e-economia-criativa-smc-1-de-30-de-janeiro-de-2025)

El cuaderno y los archivos de entrada permanecen en Google Drive. El enlace de Colab conserva sus propios permisos; este repositorio no cambia la visibilidad de Drive.

## Datos y privacidad

Este repositorio no contiene microdatos policiales, coordenadas de denuncias, bases de postulantes, hojas de cálculo ni archivos derivados a nivel de evento o persona. El paquete de insumos de Drive contiene registros individuales georreferenciados; no se publica aquí. Los análisis agregados también deben revisarse antes de incorporarlos, especialmente cuando permiten localizar observaciones en áreas pequeñas.

Consulta [datos, fuentes y reproducción](docs/datos-y-reproduccion.md) y [diseño e identificación](docs/diseno.md) para conocer qué se requiere para auditar el análisis.

## Estructura

- `docs/diseno.md`: unidades, variables, estimando y supuestos de identificación.
- `docs/datos-y-reproduccion.md`: inventario de fuentes y pasos de reproducción.
- `.gitignore`: evita incorporar accidentalmente datos brutos o archivos locales.

## Cómo citar

Consulta `CITATION.cff`. No se ha asignado DOI ni licencia abierta a los datos. La publicación de este código y documentación no concede derechos sobre las bases oficiales o los archivos de terceros.
