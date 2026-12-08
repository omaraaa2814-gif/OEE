# OEE & KOSU Tracker

Aplicación web para registrar piezas buenas por bloque horario y calcular automáticamente indicadores OEE y KOSU, con historial de turnos, gráficas y reporte PDF.

## Características

- Captura de producción por hora.
- Cálculo automático de segundos-hombre, meta, KOSU real y OEE.
- Indicadores acumulados del turno.
- Coeficiente opcional para piezas equivalentes.
- Configuración de operadores, KOSU estándar, meta OEE y descansos.
- Historial local de turnos guardados.
- Gráficas y exportación de reporte ejecutivo PDF.
- Interfaz adaptable: tarjetas de captura para iPhone y tabla completa en pantallas grandes.
- PWA básica para instalar en la pantalla de inicio y caché de la aplicación.

## Publicar en GitHub Pages

1. Crea un repositorio en GitHub, por ejemplo `oee-kosu-tracker`.
2. Sube **todos** los archivos de esta carpeta a la raíz del repositorio.
3. Abre **Settings → Pages**.
4. En **Build and deployment**, selecciona **Deploy from a branch**.
5. Selecciona la rama `main` y la carpeta `/ (root)`, y guarda.
6. Espera a que GitHub Pages publique la aplicación.

La URL tendrá este formato:

`https://TU-USUARIO.github.io/oee-kosu-tracker/`

## Abrir en iPhone

1. Abre la URL publicada con Safari.
2. Pulsa **Compartir**.
3. Selecciona **Agregar a pantalla de inicio**.

## Datos y privacidad

La configuración y el historial se guardan en `localStorage` del navegador. No existe sincronización automática entre iPhone, computadora u otros usuarios. Antes de borrar los datos del navegador, exporta y conserva los reportes que necesites.

## Dependencias

Tailwind CSS, Chart.js y jsPDF se cargan desde CDN; la primera carga y las funciones que usan esas librerías requieren conexión a internet. El caché PWA conserva los archivos principales de la aplicación, pero no garantiza el funcionamiento offline de todos los recursos externos.

## Nota sobre el indicador

El cálculo OEE implementado conserva la fórmula operativa del archivo fuente: `(piezas de cálculo × KOSU estándar / segundos-hombre) × 100`. Verifica que esta definición corresponda al estándar interno de tu planta antes de usarla como OEE oficial.
