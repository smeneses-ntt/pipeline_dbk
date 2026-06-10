<!--
Sync Impact Report
- Version change: template/unratified -> 1.0.0
- Modified principles: placeholder principles -> Databricks lakehouse principles I-VIII
- Added sections: Purpose, Technology Standards, Architecture Rules,
  Data Contracts And Quality Gates, Naming Conventions, Testing And Validation,
  Observability And Operations, Security And Compliance, CI/CD Gates, Governance
- Removed sections: placeholder Section 2 and Section 3
- Templates requiring updates:
  - [updated] .sd3/templates/plan-template.md
  - [updated] .sd3/templates/spec-template.md
  - [updated] .sd3/templates/tasks-template.md
  - [n/a] .sd3/templates/commands/*.md not present in this workspace
  - [n/a] README.md and docs/quickstart.md not present in this workspace
- Follow-up TODOs: None
-->
# Project Constitution: ETL Lakehouse con Databricks

**Version:** 1.0.0
**Ratified:** 2026-06-09
**Last Amended:** 2026-06-10
**Methodology:** SDD - Spec-Driven Development
**Project Objective:** Crear pipelines ETL declarativos sobre Databricks,
desplegados mediante Bundles, siguiendo arquitectura medallion.

## 1. Purpose

Este proyecto construye y opera pipelines ETL/ELT en Databricks para
transformar datos desde fuentes raw hasta productos analiticos gobernados. La
solucion debe ser declarativa, versionada, observable, segura y reproducible
entre entornos.

La arquitectura objetivo es medallion:

- **Bronze:** ingestion raw, trazable, historica y minimamente transformada.
- **Silver:** datos validados, deduplicados, normalizados y listos para
  analisis tecnico.
- **Gold:** productos de datos orientados a negocio, BI, reporting, ML o
  consumo operacional.

## 2. Core Principles

### I. Declarative Pipeline First

Todo pipeline productivo DEBE definirse de forma declarativa usando Lakeflow
Spark Declarative Pipelines en Python o SQL. La logica imperativa solo se
acepta cuando exista una razon tecnica documentada en la spec y revisada en el
plan.

**Mandatos:**

- Declarar tablas, vistas materializadas, streaming tables y flows como
  recursos versionados.
- Evitar notebooks manuales como mecanismo principal de produccion.
- Separar transformacion, configuracion y despliegue.
- Mantener el codigo libre de constantes de entorno, catalogos fijos o rutas
  hardcodeadas.

**Rationale:** La definicion declarativa hace que el pipeline sea auditable,
reproducible y desplegable por CI/CD sin depender de estado manual del
workspace.

### II. Medallion As Data Contract

Cada capa medallion DEBE tener responsabilidades explicitas. No se puede
mezclar semantica de capas para acelerar entregas.

**Mandatos:**

- Bronze conserva fidelidad de origen y metadatos de ingestion.
- Silver aplica calidad, tipos, deduplicacion, reglas tecnicas y normalizacion.
- Gold modela consumo de negocio, metricas, agregaciones y semantica de
  dominio.
- Ningun dataset Gold puede depender directamente de una fuente raw salvo
  excepcion aprobada y documentada.

**Rationale:** La separacion por capas reduce acoplamientos, permite auditoria
por nivel de confianza y evita que reglas de negocio opacas contaminen datos
raw o tecnicos.

### III. Data Quality Is Executable

La calidad de datos DEBE vivir en codigo, expectations, reglas de cuarentena y
checks de pipeline. No basta con documentar supuestos.

**Mandatos:**

- Toda spec debe incluir reglas de calidad, claves, nulos, duplicados, tipos y
  freshness.
- Las reglas criticas deben fallar el pipeline o bloquear promocion.
- Las reglas no criticas deben registrar metricas y/o enviar registros a
  cuarentena.
- Toda excepcion de calidad debe tener owner, severidad y criterio de
  resolucion.

**Rationale:** Las reglas ejecutables convierten los supuestos de datos en
controles verificables, repetibles y trazables a requisitos.

### IV. Versioned Deployment By Default

El despliegue DEBE realizarse con Declarative Automation Bundles, antes
conocidos como Databricks Asset Bundles (DABS). El estado productivo debe poder
reconstruirse desde Git y la configuracion del bundle.

**Mandatos:**

- Cada recurso Databricks productivo debe estar definido en YAML o codigo
  versionado.
- Todo cambio debe pasar por `databricks bundle validate`.
- Los targets minimos son `dev`, `staging` y `prod`.
- Produccion solo se despliega desde ramas o releases autorizadas.

**Rationale:** Los bundles reducen deriva entre entornos y permiten validar,
auditar y reconstruir recursos Databricks desde control de versiones.

### V. Governance And Security By Design

Gobernanza, permisos, linaje, privacidad y secretos se consideran requisitos
funcionales, no tareas finales.

**Mandatos:**

- Usar Unity Catalog para catalogos, esquemas, permisos, linaje y
  clasificacion.
- No almacenar secretos, tokens, hosts privados o credenciales en el
  repositorio.
- Aplicar minimo privilegio por entorno, dominio y capa.
- Identificar PII o datos sensibles en la spec y reflejarlo en permisos, tags,
  mascaras o filtros cuando proceda.

**Rationale:** La seguridad aplicada desde la spec evita redisenos tardios,
reduce exposicion de datos y permite promocionar productos de datos con control
de acceso verificable.

### VI. Incremental, Observable, Recoverable

Los pipelines DEBEN ser incrementales cuando sea viable, medibles durante su
ejecucion y recuperables ante fallos.

**Mandatos:**

- Definir modo de ingestion: batch, triggered incremental o continuous
  streaming.
- Declarar watermarks cuando existan operaciones stateful o datos tardios.
- Registrar metricas de volumen, freshness, errores, rejects y duracion.
- Documentar estrategia de replay, backfill y recuperacion de checkpoints.

**Rationale:** La operacion productiva necesita saber que se proceso, que fallo
y como recuperar el servicio sin reconstrucciones manuales ni perdida de
trazabilidad.

### VII. Performance And Cost Are Acceptance Criteria

Un pipeline correcto pero innecesariamente caro o lento no cumple esta
constitucion.

**Mandatos:**

- Cada spec debe declarar SLOs de latencia, frecuencia, volumen esperado y
  ventana de ejecucion.
- Gold debe optimizarse para patrones reales de consulta.
- Particionado, clustering, liquid clustering u otras optimizaciones deben
  justificarse por acceso y volumen.
- La configuracion de compute debe ser parametrizable por target.

**Rationale:** El coste y la latencia forman parte del valor del producto de
datos y deben validarse con la misma disciplina que la funcionalidad.

### VIII. Specs Before Implementation

Ninguna feature productiva se implementa sin spec aprobada. La spec es el
contrato entre negocio, datos, plataforma y desarrollo.

**Mandatos:**

- Cada feature debe tener `spec.md`, `plan.md` y `tasks.md`.
- La implementacion debe trazar cada tarea a un requisito de la spec.
- Las decisiones tecnicas relevantes se documentan como ADR o en la seccion de
  decisiones del plan.
- El pull request debe incluir evidencia de tests, validacion del bundle y
  checks de calidad.

**Rationale:** La disciplina spec-first mantiene trazabilidad entre necesidad,
diseno, implementacion y evidencia de validacion.

## 3. Technology Standards

### Required Stack

- Databricks Data Intelligence Platform.
- Lakeflow Spark Declarative Pipelines para pipelines batch y streaming en
  Python o SQL.
- Apache Spark / PySpark como motor de procesamiento.
- Delta Lake como formato principal para tablas gestionadas.
- Unity Catalog para gobierno, permisos, linaje y namespaces.
- Declarative Automation Bundles / DABS para definicion, validacion,
  despliegue y ejecucion de recursos.
- Databricks CLI versionada y compatible con el bundle.
- Git como fuente de verdad.
- CI/CD para validacion, tests y despliegue por targets.
- pytest para tests Python cuando aplique.
- SQL checks o queries de validacion para reglas de datos.

### Recommended Project Structure

```text
.
+-- databricks.yml
+-- resources/
|   +-- pipelines.yml
|   +-- jobs.yml
|   +-- permissions.yml
+-- src/
|   +-- <project_name>/
|       +-- pipelines/
|       |   +-- bronze/
|       |   +-- silver/
|       |   +-- gold/
|       +-- transforms/
|       +-- quality/
|       +-- utils/
+-- docs/
    +-- adr/
    +-- runbooks/
```

### Bundle Targets

Cada bundle debe soportar, como minimo:

- **dev:** desarrollo individual o compartido, catalogo/schema aislado.
- **staging:** validacion preproductiva con configuracion equivalente a
  produccion.
- **prod:** ejecucion productiva, permisos restringidos y alertas activas.

Configuracion por target:

- Catalogo y schema.
- Workspace host/profile.
- Compute/serverless settings.
- Permisos.
- Parametros de pipeline.
- Notificaciones y alertas.
- Frecuencia de ejecucion.

## 4. Architecture Rules

### Bronze

Bronze representa la verdad raw del origen.

Debe incluir:

- Datos en formato lo mas cercano posible al origen.
- Metadatos de ingestion: fuente, timestamp, archivo/evento, batch id,
  pipeline id.
- Estrategia de schema evolution.
- Carga incremental cuando aplique.
- Retencion suficiente para replay y auditoria.

No debe incluir:

- Reglas complejas de negocio.
- Agregaciones.
- Limpieza agresiva que pueda destruir fidelidad.

### Silver

Silver representa datos tecnicamente confiables.

Debe incluir:

- Casting de tipos.
- Normalizacion de nombres y estructuras.
- Deduplicacion.
- Tratamiento de nulos.
- Reglas de calidad.
- Cuarentena de registros invalidos cuando aplique.
- Claves tecnicas y/o naturales documentadas.

No debe incluir:

- Metricas finales de negocio sin contrato Gold.
- Accesos directos de BI si el dataset no esta certificado para consumo.

### Gold

Gold representa productos de datos consumibles.

Debe incluir:

- Modelado por dominio.
- Agregaciones, metricas y dimensiones de negocio.
- Semantica estable para consumidores.
- Optimizacion para consultas y dashboards.
- Documentacion de consumidores y owner.

No debe incluir:

- Transformaciones raw opacas.
- Reglas de negocio no documentadas.
- Dependencias directas a Bronze salvo excepcion justificada.

## 5. Data Contracts And Quality Gates

Cada feature de datos DEBE declarar contratos verificables antes de
implementar.

La spec debe capturar:

- Fuentes, entidades, granularidad y claves.
- Esquemas esperados y estrategia de schema evolution.
- Reglas de calidad con severidad y accion en fallo.
- Freshness, latencia, volumen esperado y ventana de ejecucion.
- Identificacion de PII o datos sensibles.
- Estrategia incremental, backfill, replay y retencion.
- Consumidores, owner tecnico y owner de datos.

El plan debe convertir esos contratos en decisiones tecnicas y gates de
validacion. Las tareas deben preservar la trazabilidad requisito -> tarea ->
evidencia.

## 6. Naming Conventions

### Catalogs And Schemas

Patron recomendado:

```text
<env>_<domain>.<layer>.<entity>
```

Ejemplos:

```text
dev_sales.bronze.orders_raw
stg_sales.silver.orders_clean
prod_sales.gold.sales_daily_summary
```

Si la organizacion define catalogos por dominio y schemas por capa, se usara:

```text
<domain_catalog>.<bronze|silver|gold>.<entity>
```

### Tables

- Bronze: `<source>_<entity>_raw`
- Silver: `<entity>_clean`, `<entity>_validated` o `<entity>_normalized`
- Gold: `<business_process>_<grain>_<purpose>`
- Quarantine: `<entity>_quarantine`

### Pipelines

```text
<env>-<domain>-<layer-or-product>-pipeline
```

### Jobs

```text
<env>-<domain>-<product>-job
```

## 7. Testing And Validation

### Data Quality Dimensions

Cada dataset debe evaluar, cuando aplique:

- Completeness.
- Uniqueness.
- Validity.
- Consistency.
- Freshness.
- Referential integrity.
- Timeliness.
- Volume anomalies.

### Required Validation Evidence

Cada pull request productivo debe aportar evidencia de:

- Tests Python con `pytest` cuando exista logica Python.
- Checks SQL o expectations para reglas de datos.
- Validacion de contratos de esquema y claves.
- `databricks bundle validate` para los targets afectados.
- Smoke checks o validacion de datos en staging antes de prod.

## 8. Observability And Operations

Cada pipeline productivo debe tener:

- Owner tecnico.
- Owner de datos.
- Frecuencia de ejecucion.
- SLO de freshness.
- Alertas de fallo.
- Alertas de calidad critica.
- Runbook de recuperacion.
- Procedimiento de replay/backfill.
- Registro de cambios relevante.

Metricas minimas:

- Registros leidos.
- Registros escritos.
- Registros rechazados.
- Duracion.
- Freshness.
- Coste o compute utilizado cuando este disponible.

## 9. Security And Compliance

Reglas obligatorias:

- Secretos solo via secret scopes, variables seguras o autenticacion gestionada.
- No usar credenciales personales en CI/CD.
- Produccion debe usar service principal o identidad gestionada.
- Acceso a Gold por grupos de consumidores.
- Acceso a Silver restringido a equipos tecnicos autorizados.
- Acceso a Bronze limitado a ingenieria, auditoria o roles justificados.
- Todo dato sensible debe clasificarse en la spec.
- Enmascaramiento, row filters o column masks deben aplicarse cuando proceda.

## 10. CI/CD Gates

Una pipeline de CI/CD debe ejecutar como minimo:

```text
1. Static checks
2. Unit tests when Python logic exists
3. Data contract validation
4. databricks bundle validate --target dev
5. databricks bundle validate --target staging
6. Deploy to staging
7. Smoke/data quality checks
8. Manual or automated approval for prod
9. databricks bundle deploy --target prod
```

Produccion no puede depender de pasos manuales no versionados.

## Governance

Esta constitucion prevalece sobre practicas locales, snippets, notebooks o
atajos operativos que contradigan sus principios. Cualquier excepcion debe
documentarse en la spec o plan, incluir owner, alcance, caducidad y criterio de
resolucion, y ser aprobada por el owner tecnico del proyecto.

Los cambios constitucionales requieren:

- Propuesta documentada con impacto sobre principios, plantillas y workflows.
- Revision del owner tecnico y, cuando afecte a datos de negocio, del owner de
  datos.
- Actualizacion de `.sd3/memory/constitution.md` y de las plantillas SD3
  dependientes.
- Sync Impact Report en la cabecera de la constitucion.
- Fecha `Last Amended` en formato ISO `YYYY-MM-DD`.

Versioning:

- **Major:** cambios incompatibles en principios, arquitectura obligatoria,
  reglas de gobierno o requisitos de compliance.
- **Minor:** nuevas reglas, tecnologias, gates, secciones o ampliaciones
  materiales de guias existentes.
- **Patch:** aclaraciones, ejemplos, correcciones menores o cambios editoriales
  sin impacto normativo.

La revision de cumplimiento se ejecuta en cada `spec.md`, `plan.md`, `tasks.md`
y pull request productivo. Ningun despliegue a `prod` debe aprobarse si viola
principios constitucionales sin excepcion registrada.
