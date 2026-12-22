# ETL de Plataforma ISCIII de Biomodelos y Biobancos a Directorio BBMRI

<img width="1998" height="333" alt="Banner PISCIIIBB a BBMRI" src="https://github.com/user-attachments/assets/d8c2480d-3ba6-4ec9-a7d5-84885e1f7213" />

![Estado](https://shields.io/badge/ESTADO-Beta_funcional-yellow)
![Licencia](https://img.shields.io/badge/LICENSE-MIT-green)
![Fecha de lanzamiento](https://shields.io/badge/RELEASE_DATE-17/12/2026-green)

La **Plataforma ISCIII de Biomodelos y Biobancos (PISCIIIBB)**, como nodo español en BBMRI-ERIC, es la encargada de cargar las colecciones y los *facts* de los biobancos españoles al Directorio de BBMRI.

Dado que los biobancos españoles cumplimentan una plantilla propia cuya estructura no es compatible directamente con BBMRI, **`pisciiibb2bbmri.Rmd`** actúa como un *pipeline* ETL que descarga, valida y transforma dichos archivos al formato requerido. Además, genera informes sobre el estado actual del catálogo e identifica incidencias en los archivos subidos al BackOffice.

<img width="1920" height="1080" alt="Esquema del flujo de catálogos" src="https://github.com/user-attachments/assets/0d2c70e8-faa8-4aab-b59f-d9b0e587b5f5" />

## Características del ETL
La ejecución del archivo `entorno_pisciiibb2bbmri.Rmd` en RStudio (pulsando en **Run All**):
* Crea automáticamente la estructura del entorno de trabajo.
* Descarga todos los archivos del BackOffice aportados por los biobancos.
* Genera los archivos Excel compatibles con el Directorio BBMRI.
* Prepara un documento R Markdown (`Estado_Catalogos.Rmd`) que, al compilarse (**Knit**), genera un informe dinámico del estado actual del catálogo.
* Exporta reportes en Excel detallando las incidencias detectadas en colecciones y *facts*.

## Comenzando 🚀
Estas instrucciones te permitirán poner en marcha el proyecto en tu máquina local.

### Prerrequisitos 📋
* **R y RStudio:** El archivo `entorno_pisciiibb2bbmri.Rmd`, `pisciiibb2bbmri.Rmd` y `Estado_Catalogos.Rmd` son documentos R Markdown diseñado para ejecutarse preferiblemente desde RStudio.
* **Word y Excel:** Tanto la plantilla como los archivos generados usan estas herramientas ofimáticas.
* **Credenciales de acceso:** Necesitarás cuentas con permisos de administrador tanto en el BackOffice de la PISCIIIBB como en el Directorio de BBMRI.

### Instalación 🔧
Para preparar el entorno en tu ordenador, simplemente descarga el archivo `entorno_pisciiibb2bbmri.Rmd` y ejecútalo en RStudio.

<img width="339" height="429" alt="Ejecución en RStudio" src="https://github.com/user-attachments/assets/6fd008e0-0f2d-46a8-964f-58a2f0d8f85e" />

Se creará una nueva carpeta con todos los archivos (es posible que algún archivo lo abra en el navegador y no lo descargue directamente, hay que descargarlos)  y la estructura necesaria.

<img width="2000" height="1414" alt="Estructura de carpetas generada" src="https://github.com/user-attachments/assets/5297d2ba-809a-4fc7-be45-4407ca6687fb" />

> [!WARNING]
> **Precauciones importantes 📢**
> Para evitar errores en la ejecución de los scripts:
> * Mantén la estructura de carpetas exactamente tal y como se genera.
> * **No cambies el nombre** de las carpetas ni de los archivos contenidos dentro de `Cosas de R`.

## Guía de uso y despliegue

> [!IMPORTANT]
> Antes de empezar, inicia sesión con tu cuenta de administrador tanto en el **BackOffice de la PISCIIIBB** como en el **Directorio de BBMRI** y mantén ambas sesiones abiertas en el navegador durante todo el proceso.

### Paso 1: Ejecución del ETL principal
1. Accede a la carpeta `Cosas de R` (dentro de la carpeta general `Colecciones nuevas`) y abre `pisciiibb2bbmri.Rmd` en RStudio.
2. Ejecuta todo el código (**Run All**) y espera a que finalice. Se descargarán los archivos subidos por los biobancos desde la PISCIIIBB y se generarán nuevos archivos (con el sufijo de fecha y hora `_aaaa_mm_dd-hh_mm_ss`) en las siguientes carpetas:
   * **`Documentos subidos PISCIIIBB`**: Contiene los archivos originales subidos por los biobancos.
   * **`Documentos producidos`**: Contiene una copia rápida de los Excel principales y las subcarpetas organizadas por categoría:
     * **Carpeta `Colecciones`:**
       * **Subcarpeta `Colecciones problema`:** contiene `Colecciones_problemas_aaaa_mm_dd-hh_mm_ss.xlsx` con las colecciones que no cumplen requisitos, dividido en dos pestañas:
         * `Errores`: solo tres campos (`biobank`, `name` de la colección y `Comentario` donde se encuentra el problema).
         * `Collections`: las colecciones en formato BBMRI que por algún motivo no cumplen requisitos.
       * **Subcarpeta `Colecciones subir`:** contiene **`Colecciones_subir_aaaa_mm_dd-hh_mm_ss.xlsx`**, con las colecciones válidas en formato BBMRI listas para cargar en el [directorio de BBMRI](https://directory.bbmri-eric.eu/BBMRI-ES/updownload).
       * **Subcarpeta `datos_completos_coleccion_pisciiibb`:** contiene `coleccion_pisciii_aaaa_mm_dd-hh_mm_ss.xlsx`, con la unificación de todas las colecciones en formato PISCIIIBB.
       * **Subcarpeta `Informe de errores previos al tratamiento colecciones`:** contiene `informe de errores previo al tratamiento_aaaa_mm_dd-hh_mm_ss.xlsx`, con incidencias más concretas detectadas en los datos brutos de PISCIIIBB.
     * **Carpeta `Facts`:**
       * **Subcarpeta `datos_completos_facts_pisciiibb`:** contiene `facts_pisciii_aaaa_mm_dd-hh_mm_ss.xlsx`, con la unificación de todos los *facts* en formato PISCIIIBB.
       * **Subcarpeta `Facts problema`:** contiene `Facts_problemas_aaaa_mm_dd-hh_mm_ss.xlsx` con los *facts* que no cumplen requisitos, dividido en dos pestañas:
         * `Errores`: solo tres campos (`biobank`, `id` del *fact* y `Comentario` donde se encuentra el problema).
         * `Facts`: los *facts* en formato BBMRI que por algún motivo no cumplen requisitos.
       * **Subcarpeta `Facts subir`:** contiene **`Facts_subir_aaaa_mm_dd-hh_mm_ss.xlsx`**, con los *facts* válidos en formato BBMRI listos para cargar en el [directorio de BBMRI](https://directory.bbmri-eric.eu/BBMRI-ES/updownload).
       * **Subcarpeta `Informe de errores previos al tratamiento Facts`:** contiene `informe de errores previo al tratamiento de los facts_aaaa_mm_dd-hh_mm_ss.xlsx`, con incidencias más concretas en los datos brutos de *facts*.
     * **Carpeta `Samples`:**
       * **Subcarpeta `datos_completos_samples_pisciiibb`:** contiene `samples_pisciii_aaaa_mm_dd-hh_mm_ss.xlsx`, con la unificación de todas las muestras (*samples*) en formato PISCIIIBB.

### Paso 2: Subida al Directorio BBMRI
3. Accede al [Directorio BBMRI-ES](https://bbmri-eric.eu) y carga los archivos **`Colecciones_subir_aaaa_mm_dd-hh_mm_ss.xlsx`** y **`Facts_subir_aaaa_mm_dd-hh_mm_ss.xlsx`**. Los cambios quedarán cargados y serán públicos al día siguiente.

### Paso 3: Generación de informes y limpieza de bajas
4. Vuelve a la carpeta `Cosas de R`, abre `Estado_Catalogos.Rmd` en RStudio y compílalo pulsando el botón **Knit**.

<img width="239" height="100" alt="image" src="https://github.com/user-attachments/assets/4b2c26b0-9764-4908-972a-70e1c828db04" />

5. Este proceso actualizará los archivos base en `Cosas de R` (`BBMRI_biobanks.xlsx`, `CollectionFacts.csv`, `Collections_BBMRI_ES.csv`) y generará en `Documentos producidos/Colecciones`:
   * **Subcarpeta `Colecciones bbmri solo`:** contiene **`bbmri_solo_aaaa_mm_dd-hh_mm_ss.xlsx`**, con las colecciones presentes en BBMRI que ya no están en PISCIIIBB (marcadas con `withdrawn = true` para ocultarlas al cargarlas).
   * **Subcarpeta `Informes estado del catalogo`:** contiene **`Estado de los catalogos aaaa_mm_dd-hh_mm_ss.docx`**, el informe completo en Word sobre el estado actual de ambos catálogos.
6. Si el archivo `bbmri_solo_aaaa_mm_dd-hh_mm_ss.xlsx` contiene registros, impórtalo en el Directorio BBMRI para dar de baja esas colecciones.
7. Vuelve a compilar (**Knit**) `Estado_Catalogos.Rmd` una última vez para que el informe final refleje las bajas aplicadas.

<img width="1536" height="1024" alt="Mapa jerárquico de colecciones y documentos" src="https://github.com/user-attachments/assets/8416dd7e-08a4-4372-ae3f-c698d4cc8e2a" />

## Tecnologías utilizadas
* **R & RStudio** (R Markdown, `knitr`)
* **Microsoft Excel** (tratamiento y validación de plantillas)
* **Microsoft Word** (generación de informes)

## Autor

| <img width="99" height="137" alt="Israel Blasco Ruano" src="https://github.com/user-attachments/assets/c5f529f7-e9b4-49e4-8f6b-8a097d05b5c6" /> |
| :---: |
| **Israel Blasco Ruano** |

## Licencia
