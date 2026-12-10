# Gestor Escolar

Sistema web de matrícula y expedientes digitales para instituciones educativas de Ecuador. Se adapta a cada institución: nombre, escudo, colores y código AMIE son configurables.

Primera institución: **Unidad Educativa 12 de Octubre**, parroquia Atahualpa, Pedernales, Manabí.

> Prototipo funcional. Todos los estudiantes, familias y cifras de matrícula son ficticios.

![Panel de secretaría](docs/capturas/secretaria.png)

## Qué hace

- **Familias (celular):** actualizan la ficha del estudiante (con validación de cédula), suben documentos, confirman la matrícula y piden certificados o retiros.
- **Secretaría:** bandeja de solicitudes, expediente digital por estudiante, cupos por paralelo, certificados con código verificable y exportación de la nómina en CSV.
- **Rectorado:** avance de matrícula por nivel, retiros y pases por autorizar (Reglamento a la LOEI, art. 44) y alertas de permanencia.
- **Institución:** nombre, escudo, colores y datos del colegio, sin tocar el código.

El sistema **complementa a Educar Ecuador, no lo reemplaza**. La matrícula oficial, la asistencia y las notas se siguen registrando en el portal del Ministerio.

## Cómo probarlo

Abre `index.html` en un navegador. Es un único archivo, no necesita instalación ni servidor. Los cambios se guardan en el `localStorage` del navegador, y "Reiniciar demo" vuelve a los datos de ejemplo.

Para publicarlo en GitHub Pages: ve a *Settings → Pages* y elige la rama `main`, carpeta raíz.

Vistas directas: `index.html#familia`, `#secretaria`, `#rectorado` y `#secretaria-institucion`.

## Capturas

| Familia | Rectorado |
| --- | --- |
| ![Portal de familias](docs/capturas/familia_movil.png) | ![Rectorado](docs/capturas/rectorado.png) |

## Próximos pasos

- [ ] Base de datos central y autenticación por rol
- [ ] Contrato de encargo de datos con la institución (LOPDP) antes de cargar datos reales
- [ ] Piloto con toda la institución durante la legalización de matrícula 2027–2028
- [ ] Elegir la licencia del código

## Autor

Juan Pablo Aveiga Valencia · [JuanA-dev](https://github.com/JuanA-dev)
