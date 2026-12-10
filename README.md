# Bogotwin en tu mesa: modelos

Maquetas 3D (GLB y USDZ) de «Bogotwin en tu mesa», la parte de realidad aumentada de [Bogotwin](https://caamanoluismiguel.github.io/gemelo-bogota/), un gemelo digital abierto e independiente de Bogotá.

Este repositorio solo aloja en GitHub Pages los modelos de las localidades. La página que los muestra es [gemelo-bogota/ar/](https://caamanoluismiguel.github.io/gemelo-bogota/ar/) y los pide a `https://caamanoluismiguel.github.io/bogotwin-mesa/modelos/`. El código que los genera vive en [caamanoluismiguel/gemelo-bogota](https://github.com/caamanoluismiguel/gemelo-bogota) (`pipelines/ar-mesa/`).

## Qué hay

- `modelos/`: 20 maquetas de 18 localidades: Usaquén norte, Usaquén sur, Chapinero, Santa Fe, San Cristóbal, Usme, Tunjuelito, Bosa, Kennedy, Fontibón, Engativá, Suba norte, Suba sur, Barrios Unidos, Teusaquillo, Los Mártires, Antonio Nariño, Puente Aranda, La Candelaria y Rafael Uribe Uribe. Usaquén y Suba van en dos mitades. Cada maqueta trae un GLB (Android y navegador) y cuatro USDZ (iPhone, uno por fecha y hora del sol).
- `publicadas.json`: bytes y huella sha256 de cada archivo, para comprobar que lo servido es lo generado.

Ciudad Bolívar todavía no tiene maqueta, y Sumapaz (páramo) no entra. El Centro, la Calle 72 y Bogotá entera se sirven desde el sitio de gemelo-bogota.

## Créditos y licencias

- Construcciones: Catastro Bogotá (UAECD), corte CONST.gpkg 10.26.
- Foto, terreno y límites: IDECA, SDP y UAECD.
- Datos y modelos bajo CC BY 4.0, salvo lo que sale de Copernicus (abajo). Detalle en [LICENSE](LICENSE).
- Sombra de los cerros: MDT 2025 (CC BY 4.0) y, fuera del Distrito, Copernicus DEM GLO-30, con su propia licencia, que no es CC BY. En Bogotá entera (servida desde gemelo-bogota), el relieve fuera del Distrito también sale de Copernicus. Cada modelo lleva dentro el aviso y la exención de responsabilidad.

Cada modelo lleva sus créditos completos dentro.

Proyecto independiente: no es de la Alcaldía de Bogotá ni de sus entidades.
