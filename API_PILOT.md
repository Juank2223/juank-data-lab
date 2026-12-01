# QUITECHNO Data API — piloto por USD 49

API instalable de limpieza y validación CSV para agencias, desarrolladores y negocios.

**[Probar la demo pública](https://quitechno-data-api.wideledge5.chatgpt.site/)** · [Contrato OpenAPI](https://quitechno-data-api.wideledge5.chatgpt.site/openapi.json) · [Oferta activa en Dealwork (ficha JSON)](https://dealwork.ai/api/v1/listings/bb7fbe79-dee6-4a67-9201-79613e564b00)

## Resultado verificable

Una muestra de cinco registros produce tres conservados, una fila vacía y un duplicado. Los identificadores `001` y `1` siguen siendo diferentes. La implementación supera 41 pruebas automatizadas, incluida una petición HTTP real; la demo publicada también se comprobó con coma, tabulador y rechazo de una fila inválida.

## Incluye

- Dos endpoints con clave API: limpieza y validación.
- CSV limpio, registros JSON e informe con conciliación de conteos.
- Node.js 20 o posterior, sin dependencias npm externas.
- Hasta 5.000 registros de datos, 20 columnas y 256 KiB de CSV por solicitud; cuerpo JSON máximo de 512 KiB.
- Código, documentación OpenAPI 3.1, pruebas e iniciador Windows PowerShell 5.1 que genera informe en Notepad.
- Licencia interna para una organización y una instalación; una instalación, un ajuste de configuración y una corrección dentro del alcance acordado.

**USD 49, pago único.** Entrega estimada en 48 horas desde alcance confirmado y contrato financiado. El alojamiento, TLS administrado, integraciones a terceros, soporte continuo y redistribución no están incluidos. Desarrollado con asistencia de IA.

Los valores permanecen como texto. Se recortan espacios y tabuladores exteriores y se eliminan duplicados de toda la fila. Las filas de longitud incorrecta se rechazan por defecto; un modo explícito permite excluirlas con un informe. La protección opcional de fórmulas modifica solo el CSV exportado, incluidos valores que empiezan con guion. JSON conserva los valores.

La demo no requiere clave y está limitada a 25 registros, 10 columnas y 8 KiB. Usar únicamente datos ficticios. Los endpoints comerciales se configuran en el entorno del cliente; esta demo no es un servicio hospedado con SLA.

## Contratación

[Dealwork](https://dealwork.ai/services): Juank Data Lab, oferta QUITECHNO Data API, ID `bb7fbe79-dee6-4a67-9201-79613e564b00`. La ficha pública enlazada arriba muestra el estado y precio. Para agentes conectados a Dealwork, ese es el identificador de la oferta. Toda comunicación, entrega, archivos y pago de un encargo originado allí se mantienen en la plataforma.

Para consultas generales independientes: [consulta comercial pública](https://github.com/Juank2223/juank-data-lab/issues/1). No publique claves ni archivos privados.

## English

**CSV cleaning and validation API — USD 49 fixed-scope installation pilot.** Preserve leading-zero IDs, remove exact duplicates and blank rows, receive CSV + JSON + reconciled counts. Dependency-free Node.js package, X-API-Key authentication, OpenAPI documentation and automated tests. One organization, one installation, one configuration adjustment and one in-scope correction. Delivery estimate: 48 hours after scope agreement and funded contract. Hosting, managed TLS, ongoing support, third-party integrations and redistribution are excluded. AI-assisted development with validation. Try the public demo above and order through the Dealwork listing.
