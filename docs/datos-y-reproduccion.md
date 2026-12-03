# Datos, fuentes y reproducción

## Fuentes documentadas

| Componente | Fuente de trabajo | Uso |
|---|---|---|
| Denuncias | Consulta estadística de la Secretaría de Seguridad Pública de São Paulo | Selección de robos y hurtos, fecha, hora y coordenadas disponibles |
| Programación | Calendario municipal y portarias del Carnaval 2025 | Fecha, horario, punto y recorrido programados |
| Puntajes y autorización | Actas, edital y listas administrativas recibidas para el proyecto | Puntaje, clasificación, recursos y autorización |
| Periferia | Mapa “Carnaval na Quebrada” de 114 puntos | Indicador de inclusión en esa lista; no es un registro exhaustivo |
| Espacio | Grilla hexagonal y límite municipal | Agregación o vinculación espacial |

La fuente de delitos es el [portal estadístico de la SSP-SP](https://www.ssp.sp.gov.br/estatistica/consultas). La programación municipal está documentada en la [portaria conjunta del 30 de enero de 2025](https://legislacao.prefeitura.sp.gov.br/portaria-conjunta-sao-paulo-turismo-s-a-spturis-secretaria-municipal-de-cultura-e-economia-criativa-smc-1-de-30-de-janeiro-de-2025). Los archivos administrativos y el mapa se conservan en la carpeta de trabajo de Google Drive.

## Archivos fuera del repositorio

Los archivos de Drive incluyen una base integrada, un ZIP de insumos y una carpeta de salidas procesadas. El ZIP contiene registros policiales individuales con coordenadas precisas. Estos archivos **no se versionan ni se publican en este repositorio**.

El enlace de Colab es [RegresionDiscontinua.ipynb](https://colab.research.google.com/drive/1kIFGmvH5iBstG-G9yDLzjUtDssCMfZUV). Para abrirlo, el lector necesita los permisos que haya definido la persona propietaria. La presencia del enlace aquí no modifica esos permisos.

## Reproducción en Colab

1. Abre el cuaderno enlazado y revisa que el nombre y la fecha de guardado correspondan a la versión que se pretende auditar.
2. Monta Google Drive desde el cuaderno.
3. Coloca los insumos requeridos en la ruta que declara el propio cuaderno. No cambies las rutas sin documentar el cambio.
4. Ejecuta las celdas en orden. No ejecutes únicamente las celdas de estimación si dependen de objetos creados antes.
5. Conserva las tablas y figuras generadas, el registro de paquetes y una copia de los insumos exactos utilizados.
6. Compara los resultados con las salidas guardadas en `procesados`; documenta cualquier diferencia.

El cuaderno contiene la implementación ejecutable. Este repositorio, en su versión actual, aporta documentación y controles para la publicación, pero no es una réplica autónoma: el código íntegro y los datos siguen bajo los permisos de Drive.

## Reglas de manejo

- No conviertas coordenadas faltantes en cero ni confundas “no identificado” con “no”.
- Conserva los datos originales sin sobrescribirlos.
- Registra versión, fecha de descarga, procedencia y huella SHA-256 de cada entrada.
- Antes de publicar una tabla o mapa, revisa si la resolución espacial permite reidentificar reportes individuales.
- Distingue autorización de pago y programación de realización.
