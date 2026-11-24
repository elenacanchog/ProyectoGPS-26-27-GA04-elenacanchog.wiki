# Práctica 4 — Análisis Estático y Mejora de la Calidad del Código con SonarQube Cloud y GitHub Actions

## 1. Datos Generales y Enlaces Públicos

En esta práctica se ha integrado el análisis estático automatizado de calidad del software mediante **SonarQube Cloud** (antes SonarCloud) y **GitHub Actions** sobre el proyecto **Centinela** (sistema de gestión de inventario y solicitudes de repuestos industriales), siguiendo el flujo de trabajo y trazabilidad definidos en la asignatura.

| Concepto | Detalle |
| :--- | :--- |
| **Alumna responsable** | Elena Cancho (`elenacanchog`) |
| **Repositorio público (Fork individual)** | https://github.com/elenacanchog/ProyectoGPS-26-27-GA04-elenacanchog |
| **Proyecto público en SonarQube Cloud** | https://sonarcloud.io/project/overview?id=elenacanchog_ProyectoGPS-26-27-GA04-elenacanchog |
| **Organization Key** | `elenacanchog` |
| **Project Key** | `elenacanchog_ProyectoGPS-26-27-GA04-elenacanchog` |
| **Rama principal analizada** | `main` |
| **Componentes analizados** | Todo el código fuente en `src/` (`almacen.html`, `app.js`, `catalogo.html`, `historico.html`, `index.html`, `mis-solicitudes.html`, `solicitar.html`, `style.css`) y el flujo de CI (`.github/workflows/sonar.yml`) |

---

## 2. Configuración de la Integración Continua (GitHub Actions + SonarQube Cloud)

Para garantizar un entorno de evaluación individualizado, público y automatizado sin interferir con el repositorio principal del grupo, se realizaron los siguientes pasos de configuración:

1. **Creación del Fork público:** Se bifurcó la rama `main` actualizada del repositorio del grupo (`UniExtremadura/ProyectoGPS-26-27-GA04`) hacia la cuenta personal `elenacanchog` con visibilidad **Public**, habilitando la pestaña **Actions**.
2. **Vinculación con SonarQube Cloud (modo CI):** Se creó la organización `elenacanchog` en SonarQube Cloud con acceso exclusivo al fork, se desactivó el **Automatic Analysis** en *Administration → Analysis Method* (evitando colisiones con el escáner de CI) y se configuró el análisis mediante **GitHub Actions**.
3. **Gestión segura de credenciales:** Se generó el token de autenticación en SonarQube Cloud y se almacenó como secreto cifrado del repositorio en GitHub bajo el nombre `SONAR_TOKEN` (*Settings → Secrets and variables → Actions*), evitando exponer credenciales en el código fuente.
4. **Definición de propiedades del proyecto (`sonar-project.properties`):** Se creó en la raíz del repositorio para delimitar el alcance del análisis exclusivamente al código fuente de la aplicación (`sonar.sources=src`) y fijar la codificación UTF-8:

```properties
sonar.organization=elenacanchog
sonar.projectKey=elenacanchog_ProyectoGPS-26-27-GA04-elenacanchog
sonar.projectName=ProyectoGPS-26-27-GA04-elenacanchog

# Carpeta con el código fuente a analizar
sonar.sources=src
sonar.exclusions=**/node_modules/**,**/dist/**,**/build/**
sonar.sourceEncoding=UTF-8
```

5. **Pipeline de Integración Continua (`.github/workflows/sonar.yml`):** Se configuró un flujo que se dispara automáticamente en cada `push` a `main` y en cada `pull_request` (`opened`, `synchronize`, `reopened`). Incluye `fetch-depth: 0` en `actions/checkout@v4` para disponer del historial completo de commits (necesario para la detección de código nuevo y autoría):

```yaml
name: SonarCloud

on:
  push:
    branches: [ main ]
  pull_request:
    types: [ opened, synchronize, reopened ]

jobs:
  sonar:
    name: Análisis SonarCloud
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - name: Análisis SonarCloud
        uses: SonarSource/sonarqube-scan-action@fd88b7d7ccbaefd23d8f36f73b59db7a3d246602 # v6
        env:
          SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
```

---

## 3. Análisis Inicial (Línea Base)

Tras integrar la configuración en `main` (commit `79877a1c`) **sin modificar ninguna línea del código funcional**, se ejecutó el primer análisis completo para obtener la línea base de calidad del proyecto:

| Dimensión de Calidad | Incidencias Abiertas (Inicial) | Calificación Inicial | Desglose por Severidad |
| :--- | :---: | :---: | :--- |
| **Security (Seguridad)** | 1 | **C** | 1 High (`.github/workflows/sonar.yml`) |
| **Reliability (Fiabilidad)** | 6 | **D** | 2 High (`src/app.js`) + 4 Medium (`src/almacen.html`, `src/catalogo.html`) |
| **Maintainability (Mantenibilidad)** | 0 | **A** | 0 incidencias |
| **Duplications (Duplicación)** | — | **0,0 %** | Sin bloques duplicados |
| **Total de incidencias abiertas** | **7** | — | **Esfuerzo técnico estimado: 1 h 10 min** |


![Línea base - Summary Overall Code](https://github.com/user-attachments/assets/3aa820b7-6e9d-4c99-b680-78fa49d8364d)

*Figura 1: Estado inicial del proyecto en SonarQube Cloud (Overall Code) antes de aplicar correcciones.*


![Línea base - Listado de Issues](https://github.com/user-attachments/assets/11dbf7d7-c08b-4c53-8708-3e357439ae6c)

*Figura 2: Listado inicial de las 7 incidencias abiertas detectadas en la línea base.*

---

## 4. Metodología y Resolución de Incidencias (7 Pull Requests)

Aunque el enunciado exige resolver al menos 5 incidencias, se han corregido **la totalidad de las 7 incidencias detectadas** siguiendo estrictamente el proceso de desarrollo de la asignatura:

1. Selección de una única incidencia en SonarQube Cloud y copia de su enlace directo.
2. Creación de una rama dedicada desde `main` actualizado siguiendo la convención `fix/sonar-<descripcion>`.
3. Aplicación del cambio mínimo necesario en local y verificación funcional en navegador.
4. Confirmación mediante commit descriptivo y apertura de una **Pull Request contra `main` del fork**, documentando en su descripción la regla incumplida, el fichero/línea y el enlace a la incidencia en SonarCloud.
5. Verificación del análisis automático de la PR en GitHub Actions y del comentario `Quality Gate passed` del bot `sonarqubecloud`.
6. Fusión en `main` mediante **Create a merge commit** (`--no-ff`) para registrar cada hito en la gráfica temporal `Activity`.

### 4.1. Tabla Resumen de Trazabilidad

| PR | Rama (`fix/sonar-...`) | Fichero y Línea | Tipo y Severidad | Regla SonarQube |
| :---: | :--- | :--- | :--- | :--- |
| **#1** | `fix/sonar-workflow-sha` | `.github/workflows/sonar.yml` (L18) | Security · High | `Use full commit SHA hash for this dependency` |
| **#2** | `fix/sonar-argumentos-rechazo` | `src/app.js` (L768) | Reliability · High | `javascript:S930` (Extra arguments in function call) |
| **#3** | `fix/sonar-ordenar-categorias` | `src/app.js` (L794) | Reliability · High | `javascript:S2871` (`Array.prototype.sort()` compare function) |
| **#4** | `fix/sonar-label-stock-almacen` | `src/almacen.html` (L124) | Reliability · Medium | `Web:InputWithoutLabelCheck` (WCAG 2.0 Level A) |
| **#5** | `fix/sonar-label-motivo-rechazo` | `src/almacen.html` (L139) | Reliability · Medium | `Web:InputWithoutLabelCheck` (WCAG 2.0 Level A) |
| **#6** | `fix/sonar-label-busqueda-catalogo` | `src/catalogo.html` (L22) | Reliability · Medium | `Web:InputWithoutLabelCheck` (WCAG 2.0 Level A) |
| **#7** | `fix/sonar-label-categoria-catalogo` | `src/catalogo.html` (L24) | Reliability · Medium | `Web:InputWithoutLabelCheck` (WCAG 2.0 Level A) |

### 4.2. Detalle Técnico de Cada Corrección

#### Incidencia 1 — Fijación del hash SHA completo en GitHub Actions (PR #1)
* **Ubicación:** `.github/workflows/sonar.yml` (línea 18).
* **Problema:** Se referenciaba la acción externa mediante una etiqueta móvil (`SonarSource/sonarqube-scan-action@v5`). En GitHub, las etiquetas son punteros mutables que podrían redirigirse a una revisión comprometida (riesgo de *Supply Chain Security*), además de emplear una versión obsoleta.
* **Solución:** Se consultó el identificador inmutable oficial mediante `git ls-remote --tags` y se fijó el **hash SHA completo de 40 caracteres** correspondiente a la versión `v6` (`@fd88b7d7ccbaefd23d8f36f73b59db7a3d246602 # v6`), manteniendo el comentario de versión para legibilidad. Esto elevó la calificación de Seguridad de **C** a **A**.

#### Incidencia 2 — Coherencia en el número de argumentos al rechazar solicitudes (PR #2)
* **Ubicación:** `src/app.js` (línea 768).
* **Problema (`javascript:S930`):** En la línea 413 (`US-005`) se declaró `rechazarSolicitud(id)` con 1 parámetro, pero en la línea 732 (`US-010`) se reasignó dinámicamente a `rechazarSolicitudConMotivo(id, motivo)`. Al analizar estáticamente la llamada `rechazarSolicitud(solicitudEnRechazoId, input.value)` en la línea 768, SonarQube detectó 2 argumentos frente a la firma original de 1 parámetro.
* **Solución:** Se sustituyó la llamada en la línea 768 por `rechazarSolicitudConMotivo(solicitudEnRechazoId, input.value)`, haciendo coincidir la firma declarada (2 parámetros) con los argumentos enviados.

#### Incidencia 3 — Función comparadora explícita en la ordenación de categorías (PR #3)
* **Ubicación:** `src/app.js` (línea 794, función `obtenerCategorias()`).
* **Problema (`javascript:S2871`):** Invocar `categorias.sort()` sin función comparadora ordena las cadenas según los puntos de código UTF-16 en lugar de las reglas alfabéticas del idioma, provocando ordenaciones erróneas en categorías con tildes en español (*Eléctrica*, *Hidráulica*, *Mecánica*, *Neumática*).
* **Solución:** Se incorporó una función comparadora con soporte Unicode e internacionalización:

```javascript
return categorias.sort(function(a, b) {
    return a.localeCompare(b, "es");
});
```

#### Incidencia 4 — Identificador y etiqueta `<label>` en el ajuste de stock (PR #4)
* **Ubicación:** `src/almacen.html` (línea 124, tabla `tablaInventarioAlmacen`).
* **Problema (`Web:InputWithoutLabelCheck`):** El campo `<input type="number">` de la fila de inventario carecía de atributo `id` y de una etiqueta `<label>` vinculada, incumpliendo el criterio de accesibilidad **WCAG 2.0 Nivel A** para lectores de pantalla.
* **Solución:** Se añadió `id="inputStockEjemplo"` al control `<input>` y se asoció explícitamente mediante `<label for="inputStockEjemplo">Nuevo stock:</label>`.

#### Incidencia 5 — Asociación de `<label>` al área de texto del motivo de rechazo (PR #5)
* **Ubicación:** `src/almacen.html` (línea 139, modal `modalRechazo`).
* **Problema (`Web:InputWithoutLabelCheck`):** Aunque el `<textarea id="inputMotivoRechazo">` disponía de identificador, el texto explicativo superior era un párrafo `<p>` sin vinculación semántica con el control de entrada.
* **Solución:** Se añadió `<label for="inputMotivoRechazo">Motivo del rechazo:</label>` dentro del contenedor `.form-group` del modal.

#### Incidencia 6 — Asociación de `<label>` al campo de búsqueda del catálogo (PR #6)
* **Ubicación:** `src/catalogo.html` (línea 22, `toolbar`).
* **Problema (`Web:InputWithoutLabelCheck`):** El campo `<input type="text" id="inputBusqueda">` dependía exclusivamente del atributo `placeholder`, el cual desaparece al escribir y no sustituye a una etiqueta accesible estándar.
* **Solución:** Se incorporó `<label for="inputBusqueda">Buscar:</label>` vinculado al identificador `inputBusqueda`.

#### Incidencia 7 — Asociación de `<label>` al selector de categorías del catálogo (PR #7)
* **Ubicación:** `src/catalogo.html` (línea 24, `toolbar`).
* **Problema (`Web:InputWithoutLabelCheck`):** El desplegable `<select id="selectFiltroCategoria">` carecía de una etiqueta `<label>` que anunciase su propósito antes de leer las opciones disponibles.
* **Solución:** Se incorporó `<label for="selectFiltroCategoria">Categoría:</label>` vinculado al identificador `selectFiltroCategoria`.

---

## 5. Resultados Finales, Evolución (`Activity`) y Conclusiones

Tras fusionar la séptima Pull Request en `main` (commit `b7b77214`), se ejecutó el análisis final en SonarQube Cloud, verificando que **el 100 % de las incidencias han sido resueltas** y que las **15 ejecuciones de GitHub Actions** (análisis inicial, 7 PRs y 7 merges a `main`) finalizaron con éxito.

### 5.1. Comparativa Antes vs. Después (`Overall Code`)

| Métrica / Dimensión | Línea Base (Inicial) | Estado Final (Tras 7 PRs) | Mejora Obtenida |
| :--- | :---: | :---: | :--- |
| **Security (Seguridad)** | 1 incidencia (**C**) | **0 incidencias (A)** | Reducción del 100 % (+2 niveles) |
| **Reliability (Fiabilidad)** | 6 incidencias (**D**) | **0 incidencias (A)** | Reducción del 100 % (+3 niveles) |
| **Maintainability (Mantenibilidad)** | 0 incidencias (**A**) | **0 incidencias (A)** | Mantenida en nivel óptimo |
| **Duplications (Duplicación)** | 0,0 % | **0,0 %** | Sin código duplicado |
| **Total de incidencias abiertas** | **7** | **0** | **7 incidencias reales corregidas** |

> **Nota técnica sobre la cobertura de tests (`0,0 %`):** En la vista `New Code` de la rama `main`, el perfil por defecto *Sonar way* marca como no cumplida la condición de cobertura (mayor o igual al 80 %) sobre las 3 líneas nuevas modificadas en `src/app.js`. Tal como se recoge en la guía de la asignatura, este valor es esperado al tratarse de una aplicación web frontend en HTML/CSS/JS puro sin suite de pruebas automatizadas que genere un informe `lcov.info`, y no afecta a la validez del análisis estático ni a la resolución de incidencias.

### 5.2. Evidencias Visuales Finales

En la pestaña **Activity** de SonarQube Cloud se observa de forma continua la curva descendente desde las **7 incidencias iniciales** hasta alcanzar **0 incidencias**, reflejando cada una de las 7 integraciones realizadas en `main`.


![Ejecuciones en GitHub Actions](https://github.com/user-attachments/assets/744e0656-5ad0-4180-b810-3595ba86f73c)

*Figura 3: Historial completo de las 15 ejecuciones en verde del workflow SonarCloud en GitHub Actions.*


![Estado final - Summary Overall Code](https://github.com/user-attachments/assets/5e71a60d-dc1a-4de7-ad84-b4442747e291)

*Figura 4: Estado final en SonarQube Cloud (Overall Code) con 0 incidencias abiertas y calificaciones A / A / A.*


![Evolución en Activity](https://github.com/user-attachments/assets/b45f298c-5a94-4090-af8e-275e3c144fb8)

*Figura 5: Evolución temporal en la pestaña Activity mostrando la reducción progresiva de 7 a 0 incidencias.*