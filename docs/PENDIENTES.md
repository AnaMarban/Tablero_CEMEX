# Limitaciones y siguientes pasos

1. **Historial completo.** La exportación de Orios solo trae la última toma de cada equipo. El tablero junta las tomas de 2021–2025 de los Excel y cada archivo nuevo que se carga, así que el historial crece con cada actualización. Orios guarda más tomas en la página de cada equipo (`EquipmentDetails.aspx`) y en sus reportes; si se consigue una exportación con todas las tomas (por ejemplo, pidiéndola al proveedor MPC), se puede cargar con el mismo botón Actualizar.
2. **Actualización automática.** Se probó un bot (extensión de navegador) que entraba a Orios, filtraba y descargaba solo. Se descartó porque el antivirus de la empresa lo bloqueaba y porque automatizar un sistema externo es un riesgo. La alternativa implementada es **Cargar desde carpeta**: el tablero lee el archivo más reciente de una carpeta sincronizada. Para que sea realmente diario, conviene que el `EquiposOrios.txt` que hoy queda en `C:\7SAP\Export` se guarde (o se copie) directamente en la carpeta de OneDrive/SharePoint **Tablero predictivo**; así cualquier computadora con esa carpeta sincronizada tiene el dato del día sin entrar a Orios.
3. **Historial compartido entre computadoras.** La página guarda el historial en el navegador de cada computadora. Para que todos vean el mismo acumulado se necesita un servidor (intranet de TI) o usar la versión Artifact.
4. **Motores** ya tiene datos (188 motores, historial desde 2022) leídos del Excel "GDL - Pruebas Motores". Para actualizarlo se carga ese mismo Excel (desde la carpeta sincronizada o arrastrándolo). Pendiente de revisar con el ingeniero: dos fechas de prueba a futuro en el Excel (p. ej. 10/05/2027) y que el libro no tiene columna de recomendaciones.
5. **Interruptores y Transformadores** ya tienen datos de sus Excel "GDL - Pruebas …". Para revisar con el ingeniero: en transformadores el tablero sigue el `Indice` (incluye pruebas eléctricas: 14 activos fuera de tolerancia), mientras que Power BI (`PBIAnual`) solo cuenta las pruebas de aceite; y el renglón de la hoja 34 del `Indice` apunta a la hoja 33.
6. **Técnicas sin datos.** Tribología, Pruebas no destructivas, Bancos de baterías y Relevadores ya tienen su cuadro en el inicio y su tablero completo, pero están vacías. Se llenan cargando su reporte de Orios. Hay que confirmar con un ejemplo real de cada una que traiga las mismas columnas que vibraciones; si no, se ajusta el lector. Si Bancos de baterías o Relevadores tienen un libro "GDL - Pruebas …" como el de interruptores, se activan con `parser:"bloques"`.
7. **Logos.** `assets/logo_cemex.png` y `assets/logos/` vienen de la planta; la versión Artifact no lleva marca porque se comparte por link. Falta el logo de **Bancos de baterías** (usa un ícono genérico): basta guardarlo como `assets/logos/bat.webp` y volver a compilar.
8. **Fotos del inicio.** Las tarjetas muestran el logo de cada técnica mientras no tengan foto. Guarda las fotos en `assets/fotos/` con el nombre de la técnica (`vib.jpg`, `tri.jpg`, `pnd.jpg`, `mot.jpg`, `int.jpg`, `tra.jpg`, `bat.jpg`, `rel.jpg`) y `envase.jpg` para el área. Ver `assets/fotos/README.md`.
9. **Liga de Envase.** El botón "Consultar área" de Envase avisa que falta su liga. Ponla en `url` dentro de `AREAS`, en `src/template.html`.
10. **Periodicidad de pruebas.** La sección **Vencimientos** y la gráfica "Vencimiento de pruebas" de cada técnica usan `PERIODOS` en `src/template.html`. Valores (dic 2026):

    | Técnica | Cada |
    |---|---|
    | Vibraciones | 180 días |
    | Tribología | 180 días |
    | Pruebas no destructivas | 365 días |
    | Motores | 365 días |
    | Interruptores | 1,095 días (3 años) |
    | Transformadores | 365 días |
    | Bancos de baterías | 1,095 días (3 años) |
    | Relevadores | 1,095 días (3 años) |

    "Por vencer" = faltan ¼ del periodo o menos (entre 7 y 30 días).
