# Sistema de Gestión de Cambios de Turno

Aplicación web para diligenciar y gestionar solicitudes de cambio de turno, con
buscador de personal, formulario con validación y campos dinámicos, vista previa y
generación del PDF con espacios de firma y estado de aprobación (aprobado / rechazado).

**El problema real:** el formato de cambio de turno se diligenciaba a mano, turno por turno,
con errores de transcripción y pérdida de solicitudes. Esta herramienta lo deja en segundos
y con el documento listo para archivar en digital.

![Vista de la aplicación](docs/captura.png)

## Qué hace

- **Buscador de personal**: busca por nombre, ID, cargo o área, y muestra los datos del
  empleado seleccionado.
- **Formulario con validación**: valida que los campos obligatorios estén completos,
  muestra campos dinámicos según el tipo de cambio y pone las fechas por defecto.
- **Vista previa**: revisa el formato antes de exportar.
- **PDF con firma**: documento estructurado con datos del empleado, del cambio, del motivo,
  del supervisor autorizante, estado de aprobación y espacios de firma.
- **Guardado de solicitudes**: se almacenan en memoria durante la sesión.

## Cómo se usa

1. Abre `index.html` en un navegador moderno (no requiere servidor ni instalación).
2. Busca y selecciona al empleado.
3. Completa el formulario: turno actual, turno solicitado, tipo de cambio y motivo.
4. Ingresa al supervisor, marca si se aprueba y añade comentarios.
5. Usa **Vista previa** para revisar y **Exportar a PDF** para descargar el documento.

## Estructura del formato generado

- **Empleado**: ID, nombre completo, cargo, área y turno actual.
- **Cambio**: fecha de solicitud, fecha del cambio, turno actual vs. solicitado, tipo
  (permanente o temporal) y duración.
- **Justificación**: motivo detallado y comentarios adicionales.
- **Autorización**: supervisor, estado (aprobado / rechazado), fecha y comentarios.

## Stack

- **HTML5**: estructura del formulario y la interfaz.
- **CSS3**: estilos responsive.
- **JavaScript**: lógica de negocio y manipulación del DOM.
- **jsPDF** (CDN): generación del PDF en el navegador.

## Estructura del proyecto

```
index.html   # interfaz y formulario
styles.css   # estilos
script.js    # lógica de negocio, validaciones y generación del PDF
```

## Base de datos de personal

La app trae una base de datos **de ejemplo** con 8 personas ficticias (nombre, ID, cargo,
área y turno), definida en el arreglo `EMPLOYEES_DATABASE` de `script.js`. No contiene
datos de personas reales. Para usarla con datos reales, reemplaza ese arreglo por tu fuente
de datos (o por una llamada a una API).

## Funcionalidades futuras

- [ ] Conexión real a base de datos
- [ ] Autenticación de usuarios
- [ ] Historial de solicitudes
- [ ] Notificaciones por email
- [ ] Integración con sistemas de RRHH
- [ ] Reportes y estadísticas

## Requisitos

- Navegador web moderno con JavaScript habilitado.
- Conexión a internet (jsPDF se carga desde CDN).

## Autor

**Jorge Eliecer Laguna Arenas** — Enfermero profesional con formación en Análisis y
Desarrollo de Software (SENA). Más de 20 años de experiencia clínica.

- GitHub: https://github.com/saintJordy
- Correo: jorgeuke@gmail.com
- LinkedIn: https://www.linkedin.com/in/jorge-eliecer-laguna-arenas-86876359

Este proyecto nació de una necesidad real del servicio de enfermería: digitalizar un
formulario que se diligenciaba a mano todos los días.

## Licencia

MIT — ver [LICENSE](LICENSE).
