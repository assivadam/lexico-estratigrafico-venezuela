# Léxico Estratigráfico Interactivo de Venezuela

App Android, sin conexión, para consultar las **1.429 unidades estratigráficas** del *Léxico Estratigráfico de Venezuela* (MEM, 1997), con cada dato citado con su página del libro.

> **Estado:** en etapa final, antes de publicarse en Google Play.
> Este repositorio es una vitrina del proyecto: el código no está publicado.

<!-- CAPTURAS: Inicio · Ficha de una unidad · Paleomapa · Escala ICS -->
<p align="center">
  <img src="capturas/inicio.jpg" width="200" alt="Pantalla de inicio">
  <img src="capturas/ficha.jpg" width="200" alt="Ficha de una unidad">
  <img src="capturas/paleomapa.jpg" width="200" alt="Paleomapa">
  <img src="capturas/escala.jpg" width="200" alt="Escala geocronológica ICS">
</p>

## Qué hace

- **Ficha de cada unidad:** edad, litología, espesor, extensión, relaciones estratigráficas, fósiles e importancia económica, con la cita del Léxico (página impresa y página del PDF).
- **Búsqueda** por nombre, sinónimos, rocas o fósiles, sin importar acentos.
- **135 paleomapas** de 0 a 1.800 Ma, con la silueta de Venezuela en su posición de cada edad y las unidades presentes en ese momento.
- **Escala geocronológica ICS v2026/06** completa, en lista y en lámina, con las unidades que nombran cada intervalo.
- **Tablas de correlación** de las cuencas venezolanas, redibujadas a partir de las figuras originales.
- **Mapa de cuencas** sobre relieve real.
- Funciona **sin conexión**, con modo claro y oscuro.

## Cómo se armaron los datos

La regla del proyecto es **no inventar ni inferir**: si el Léxico no dice algo, el campo queda vacío.

- Las fichas se extrajeron del PDF del Léxico y se **auditaron contra el texto original**, con scripts en Python que comparan cada dato con la ficha de su página. Los datos sin respaldo se quitaron o se reemplazaron por el texto literal, y cada corrección queda registrada en la ficha.
- 499 unidades válidas e informales están cruzadas con *Geología de Venezuela y de sus cuencas petrolíferas* (González de Juana et al., 1980), usando el índice del propio libro.
- Las edades en Ma siguen los límites de la escala ICS v2026/06.
- La bibliografía del Léxico (pp. 1194–1250, escaneada) se leyó con OCR. Así, 3.692 citas del texto quedan enlazadas a su referencia.

## Tecnología

Flutter (Dart) · BLoC · SQLite con FTS5 · Python (PyMuPDF, OCR) para la extracción y auditoría de los datos · proyección de paleomapas a partir de modelos de placas.

## Fuentes

- *Léxico Estratigráfico de Venezuela* (1997). Ministerio de Energía y Minas, Comisión Venezolana de Estratigrafía y Terminología. Bol. Geol., Publ. Esp. 12. Versión digital: INGEOMIN (2021).
- González de Juana, C., Iturralde de Arozena, J. M. y Picard Cadillat, X. (1980). *Geología de Venezuela y de sus cuencas petrolíferas*.
- Scotese, C. R. y Wright, N. (2018). PaleoDEMs. doi:10.5281/zenodo.5460860 (CC BY 4.0). Modificado.
- Cao, X. et al. (2024). Modelo de placas, *Geoscience Frontiers* 15, 101922. doi:10.5281/zenodo.13628813 (CC BY 4.0). Modificado.
- International Commission on Stratigraphy. Tabla Cronoestratigráfica Internacional v2026/06 (CC BY 4.0).
- Osmonson et al. (2000). *Geologic Provinces of the World*, USGS. doi:10.5066/P9RMSU2R.
- Natural Earth (dominio público); relieve SRTM y GMTED2010 (USGS) y ETOPO1 (NOAA).

## Aviso

Proyecto académico, gratuito e independiente. **No es oficial** y no tiene afiliación con INGEOMIN, el Ministerio de Energía y Minas ni PDVSA. Los textos citados son de sus autores y editores.

App © 2026 Adelfo™ (Josué Assivadam Infante). Todos los derechos reservados sobre la app y su código.
