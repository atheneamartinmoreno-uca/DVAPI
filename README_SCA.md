# Práctica 2 – Parte 2: Análisis de composición del software (SCA) con Snyk Open Source

**Integrantes:** Rodrigo Díaz Guerra Fermín,Victor Anizar Morales y Athenea Martín Moreno
**Proyecto analizado:** DVAPI (Damn Vulnerable API), el mismo de la parte 1
**Informe:** capítulo 3 del informe conjunto (SAST con SonarQube y SCA con Snyk)

> Este documento es adicional: el `README.md` original de DVAPI no se ha modificado.

---

## 1. Dónde está cada versión

| Qué | Dónde |
|---|---|
| **Código analizado por Snyk** (copia exacta) | Commit [`bde30d2`](https://github.com/atheneamartinmoreno-uca/DVAPI/commit/bde30d295aa8bc7f5516396fbae19d9630c11600), historial de `main`, sin modificar. Descarga directa: [ZIP del commit](https://github.com/atheneamartinmoreno-uca/DVAPI/archive/bde30d295aa8bc7f5516396fbae19d9630c11600.zip) |
| **Código con la mitigación aplicada** | Estado actual de la rama `main` (la corrección está en los commits hasta [`a48731d`](https://github.com/atheneamartinmoreno-uca/DVAPI/commit/a48731d633f13f6672b9417bbefc5491bf924e65); después solo se añade esta documentación) |
| **Cambios de la mitigación** (diferencias) | [`bde30d2...a48731d`](https://github.com/atheneamartinmoreno-uca/DVAPI/compare/bde30d295aa8bc7f5516396fbae19d9630c11600...a48731d633f13f6672b9417bbefc5491bf924e65) |

La rama `main` es la que **ya contiene la corrección**. El código sin corregir, tal como lo analizó Snyk, se obtiene del commit `bde30d2` (véase la sección 5).

## 2. Origen del código

| Dato | Valor |
|---|---|
| Repositorio analizado (fork) | https://github.com/atheneamartinmoreno-uca/DVAPI |
| Repositorio original | https://github.com/payatu/DVAPI |
| **Commit analizado** | `bde30d295aa8bc7f5516396fbae19d9630c11600` (22/09/2025, «Update controllers.js»), sin modificaciones respecto al original; equivale a la versión A0 de la parte 1 |
| Fecha del análisis de referencia | 7 de diciembre de 2026 |
| Commits de mitigación en `main` | `91cf83848ec2824bfeb79abe65e181510afcae2d` (retira `request` de `package.json`), `aa255610fe0f7884d45092dd12224f893a65ec55` (comenta la ruta) y `a48731d633f13f6672b9417bbefc5491bf924e65` (comenta el controlador y la importación) |

![Repositorio analizado](evidencias_sca/01_repositorio_fork.png)

## 3. Configuración utilizada en Snyk

- Producto: **Snyk Open Source** (panel web), con la integración con GitHub.
- Método: importación del repositorio `atheneamartinmoreno-uca/DVAPI` (rama `main`) desde *Projects → Add projects → GitHub*.
- Ficheros que Snyk detectó e importó:
  - `src/package.json`, interpretado como proyecto **npm**: 177 dependencias, de las que 10 son directas (`cookie-parser`, `cors`, `ejs`, `express`, `express-fileupload`, `jsonwebtoken`, `mongoose`, `request`, `swagger-ui-express` y `yamljs`).
  - `Dockerfile` (imagen base `node:latest`).
- Configuración **por defecto**: sin archivo `.snyk`, sin alertas ignoradas, sin *pull requests* automáticos de corrección, con re-análisis periódicos automáticos.
- El repositorio **no incluye fichero de bloqueo** (`package-lock.json`), por lo que Snyk resuelve las versiones a partir de los rangos de `package.json`.

![Proyectos importados en Snyk](evidencias_sca/02_resumen_proyectos.png)

## 4. Resultado del análisis

| Proyecto en Snyk | Crítica | Alta | Media | Baja | Total |
|---|---:|---:|---:|---:|---:|
| `src/package.json`, análisis de referencia (A0) | 1 | 3 | 14 | 0 | 18 |
| `Dockerfile` (imagen base) | 0 | 15 | 55 | 423 | 493 |
| **Total del repositorio** | **1** | **18** | **69** | **423** | **511** |
| `src/package.json` tras retirar `request` | 0 | 0 | 7 | 0 | 7 |

![Historial de análisis de src/package.json](evidencias_sca/03_historial_package_json.png)

Alertas analizadas en el informe (todas transitivas a través de `request@2.88.2`):

| N.º | Gravedad | Aviso | Paquete afectado | Identificador |
|---|---|---|---|---|
| 1 | Crítica | Predictable Value Range from Previous Values (CWE-343) | `form-data@2.3.3` | SNYK-JS-FORMDATA-10841150, CVE-2025-7783 |
| 2 | Alta | CRLF Injection (CWE-93) | `form-data@2.3.3` | SNYK-JS-FORMDATA-23775757 |
| 3 | Alta | Allocation of Resources Without Limits or Throttling (CWE-770) | `qs@6.5.5` | SNYK-JS-QS-14724253, CVE-2025-15284 |
| 4 | Alta | Infinite loop (CWE-835) | `uri-js@4.4.1` | SNYK-JS-URIJS-19963963 |

Los avisos de Snyk se actualizan a diario, por lo que un análisis posterior puede mostrar cifras distintas a las de esta tabla.

### Alerta 1: Predictable Value Range from Previous Values (crítica)

![Alerta 1](evidencias_sca/04_alerta1_formdata_critica.png)

### Alerta 2: CRLF Injection (alta)

![Alerta 2](evidencias_sca/05_alerta2_formdata_crlf.png)

### Alerta 3: Allocation of Resources Without Limits or Throttling (alta)

![Alerta 3](evidencias_sca/06_alerta3_qs.png)

### Alerta 4: Infinite loop (alta)

![Alerta 4](evidencias_sca/07_alerta4_urijs.png)

## 5. Cómo reproducir el análisis

### Opción A: panel web de Snyk (la utilizada)

1. Crear un fork de `payatu/DVAPI` (o usar el nuestro) y situar `main` en el commit `bde30d2` (antes de la mitigación).
2. En https://app.snyk.io: *Projects → Add projects → GitHub* y seleccionar el repositorio.
3. Abrir el proyecto `src/package.json` y ordenar las incidencias por gravedad (o agrupar por dependencia).

### Opción B: Snyk CLI

Requisitos: Node.js y npm, Git y una cuenta de Snyk.

```bash
# 1. Obtener el código exacto analizado (commit bde30d2 de main)
git clone https://github.com/atheneamartinmoreno-uca/DVAPI.git
cd DVAPI
git checkout bde30d295aa8bc7f5516396fbae19d9630c11600

# 2. Instalar la CLI y autenticarse
npm install -g snyk
snyk auth

# 3. Analizar las dependencias npm (el repositorio no tiene lockfile)
cd src
npm install --package-lock-only
snyk test --json > snyk-A0.json     # omitir --json para ver el resultado en consola
```

Las versiones resueltas se calculan en el momento de instalar, así que pueden diferir de las que Snyk resolvió el 7 de diciembre de 2026.

Análisis opcional de la imagen del `Dockerfile` (requiere Docker):

```bash
cd ..                               # raíz del repositorio
docker build -t dvapi:a0 .
snyk container test dvapi:a0 --file=Dockerfile
```

## 6. Mitigación (rama `main`)

La mitigación consiste en eliminar la dependencia `request`, que en la versión A2 de la parte 1 ya estaba sin uso. **Está aplicada en la rama `main`**, en tres commits, el último de los cuales es [`a48731d`](https://github.com/atheneamartinmoreno-uca/DVAPI/commit/a48731d633f13f6672b9417bbefc5491bf924e65):

1. `src/package.json`: se elimina la línea `"request": "^2.88.2",`.
2. `src/routes/routes.js`: se comenta la ruta `POST /api/addNoteWithLink`.
3. `src/controllers/controllers.js`: se comenta `const request = require('request');` y la función `addNoteWithLink`.

Las diferencias exactas entre el código analizado y el corregido se pueden ver [aquí](https://github.com/atheneamartinmoreno-uca/DVAPI/compare/bde30d295aa8bc7f5516396fbae19d9630c11600...a48731d633f13f6672b9417bbefc5491bf924e65).

Para comprobar el resultado:

```bash
git clone https://github.com/atheneamartinmoreno-uca/DVAPI.git
cd DVAPI
git checkout a48731d633f13f6672b9417bbefc5491bf924e65
cd src
npm install --package-lock-only
npm ls form-data uri-js qs          # form-data y uri-js ya no deben aparecer
snyk test                           # las 4 alertas analizadas deben haber desaparecido
```

En el panel de Snyk, tras el cambio, el proyecto `src/package.json` pasa de 18 a 7 incidencias, todas de gravedad media (procedentes de `mongoose`, `yamljs`, `ejs` y `express-fileupload`).

![Tras la mitigación: mongoose y yamljs](evidencias_sca/08_tras_mitigacion_mongoose_yamljs.png)

![Tras la mitigación: ejs](evidencias_sca/09_tras_mitigacion_ejs.png)

![Tras la mitigación: express-fileupload](evidencias_sca/10_tras_mitigacion_express_fileupload.png)

## 7. Notas

- No se incluyen `node_modules`; se instalan con `npm install`.
- DVAPI es una aplicación **deliberadamente vulnerable** con fines didácticos: no debe desplegarse en un entorno expuesto.
