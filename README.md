<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/cabecera-oscura.svg">
  <img src="assets/cabecera-clara.svg" width="100%" alt="Vigilar, detectar, responder. Un campo de marcas en calma: una se sale de lo normal y las demás giran hacia ella.">
</picture>
</p>

Soy jefe de Operaciones de Ciberseguridad en **Cut Security by Grupotech**, en Chile. Trabajo en detección, monitoreo con Wazuh, pruebas de penetración e ISO&nbsp;27001.

*I lead cybersecurity operations at Cut Security in Chile: detection, SIEM, penetration testing and ISO&nbsp;27001.*

### Aportes aceptados

Soy autor de estos cambios, ya integrados en cada proyecto.

- **[OWASP Web Security Testing Guide](https://github.com/OWASP/wstg)**: corregí y amplié la prueba de un límite de solicitudes que se evade con variantes de la ruta. [#1912](https://github.com/OWASP/wstg/pull/1912) · [#1917](https://github.com/OWASP/wstg/pull/1917)
- **[pefile](https://github.com/erocarrera/pefile)**, que analiza programas de Windows: `dump_dict()` ahora incluye las bibliotecas reenviadas de las importaciones enlazadas. [#757](https://github.com/erocarrera/pefile/pull/757)
- **[Alderson](https://github.com/divergentlabsxyz/alderson)**, un servicio de seguridad: no arrancaba con la versión fijada de ONNX Runtime y la actualicé. [#2](https://github.com/divergentlabsxyz/alderson/pull/2)

<details>
<summary><b>Ver la prueba del límite en una imagen</b></summary>
<p></p>
<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/prueba-oscura.svg">
  <img src="assets/prueba-clara.svg" width="480" alt="Dos filas de 30 solicitudes. Con la misma ruta pasan 5. Con 30 formas distintas de esa ruta pasan las 30.">
</picture>
</p>

Cada barra es una solicitud: llena si pasó, vacía si el límite la bloqueó. La prueba se hizo en un nginx local y está en el [aporte #1917](https://github.com/OWASP/wstg/pull/1917). Al normalizar la ruta antes de contar, las 30 quedaron bloqueadas, porque el límite ya estaba agotado.
</details>

### Kits de respuesta rápida

**[cutsecurity-respuesta-rapida](https://github.com/SICG1/cutsecurity-respuesta-rapida)** ayuda a revisar los equipos cuando una vulnerabilidad empieza a explotarse. Cada kit trae un verificador que solo lee, reglas de detección y una guía en español.

### Contacto

Escríbame por [LinkedIn](https://www.linkedin.com/in/sebastiansicg/). Para servicios de la empresa, visite [cutsecurity.cl](https://cutsecurity.cl).
