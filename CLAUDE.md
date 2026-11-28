# CLAUDE.md — Plataforma MOOC

Proyecto de la maestría (curso de desarrollo de soluciones cloud). Plataforma web
de cursos masivos abiertos en línea, operada por una sola organización.
Equipo de 4 personas, 4–5 entregas en 13 semanas.

## Dónde está la información

| Documento | Para qué |
| --- | --- |
| `arquitectura/enunciado.md` | Transcripción fiel del PDF del profesor. **Fuente de verdad funcional.** |
| `arquitectura/aclaraciones-profesor.md` | Aclaraciones posteriores, por entrega. Prevalecen sobre el enunciado. |
| `arquitectura/requisitos.md` | Matriz de requisitos con IDs trazables (`RF-`, `CA-`, `RT-`, `CE-`). |
| `arquitectura/alcance-entrega-1.md` | Qué se entregó en la Entrega 1. |
| `arquitectura/alcance-entrega-2.md` | **Alcance de la entrega en curso**: despliegue básico en la nube. |
| `arquitectura/adr/` | Decisiones de arquitectura. Una decisión por archivo, numeradas. |
| `arquitectura/disenos/` | Modelo de datos, API, trabajos asíncronos, máquinas de estado, ruta a GCP. |
| `arquitectura/guia-de-informes.md` | Convenciones de escritura de los informes de arquitectura. Valen para todas las entregas. |
| `arquitectura/despliegue-gcp.md` | Plan ejecutable del despliegue de la Entrega 2 (dos máquinas). Línea base. |
| `arquitectura/alcance-entrega-3.md` | Alcance de la Entrega 3: arquitectura elástica, frontend en la nube, calidad. |
| `arquitectura/despliegue-gcp-entrega3.md` | **Plan ejecutable del despliegue elástico**: grupos, balanceador, cola, autoscalers. |
| `arquitectura/enunciado-entrega-5.md` | Transcripción del PDF de la Entrega 5: funciones serverless y Terraform. |
| `arquitectura/alcance-entrega-5.md` | **Alcance de la entrega en curso**: requisitos con ID (`E5-`), decisiones, preguntas abiertas y fases. |
| `capacity-planning/pruebas_de_carga_entrega2.md` | **Definición e informe de los dos escenarios de carga.** Ruta fijada por el enunciado. |
| `docs/entrega2/` | Documento de arquitectura entregable. Ruta fijada por el enunciado. |
| `arquitectura/pendientes.md` | Notas de trabajo. No es entregable. |
| `arquitectura/preguntas-profesor.md` | Dudas abiertas y sus respuestas. |
| `2026-20 proyecto-plataforma-mooc.pdf` | El PDF original. |

**Regla de precedencia:** aclaración del profesor > enunciado > ADR > código.
Si el código contradice un ADR, o el ADR se actualiza o el código se corrige;
nunca se deja la contradicción en silencio.

## Restricciones que no se negocian

Vienen del enunciado (sección 7) y de la aclaración del profesor:

- **Go** para backend y workers. Monolito modular; el dominio no depende del
  framework HTTP ni del proveedor cloud.
- **Todo corre en Docker / Docker Compose.** No hay toolchain de Go instalada en
  la máquina local: compilar, probar y ejecutar se hace dentro de contenedores.
  Los scripts de `scripts/` tampoco corren en la máquina: van en la imagen
  `mooc-herramientas` (`scripts/Dockerfile`), que el Makefile invoca por debajo.
  Un script nuevo se escribe para esa imagen, no para el bash de quien lo lanza.
- API y workers **sin estado**, escalables a varias instancias
  (`docker compose up --scale api=3 --scale worker=3`).
- **PostgreSQL** es la fuente de verdad transaccional. **Redis** soporta
  sesiones, caché, rate limiting y la cola (asynq).
- **Ningún binario en la base relacional.** Originales, derivados HLS, PDF
  convertidos e imágenes de insignias van a almacenamiento de objetos.
- API REST bajo `/api/v1`, OpenAPI 3.1, errores uniformes, paginación por
  cursor, `ETag` e `Idempotency-Key`.
- Entorno local con **MinIO** (objetos) y **Mailpit** (correo).
- Los workers consumen con **idempotencia, reintentos con backoff y DLQ**.

## Invariantes de dominio

Se rompen fácil y cuestan puntos en la evaluación. Antes de tocar estas áreas,
leer el ADR correspondiente:

1. Una versión de curso **publicada es inmutable**. Toda edición posterior va
   sobre un borrador nuevo. → `adr/0007`
2. El progreso se ancla a **`stable_id`**, no al `id` de fila, para sobrevivir a
   una versión nueva. → `adr/0007`
3. **La clave correcta de un quiz nunca sale del servidor.** Ni en el detalle
   del recurso, ni en el snapshot del intento, ni en la retroalimentación
   cuando la política lo prohíbe. → `adr/0013`
4. El **porcentaje de progreso lo calcula el servidor** a partir de evidencias
   (apertura, heartbeats, permanencia). Un porcentaje enviado por el cliente se
   rechaza y se audita. → `adr/0012`
5. La **insignia se emite una sola vez** por inscripción aprobada, y su URL
   pública no expone el correo del estudiante. → `adr/0008`
6. Un trabajo entregado dos veces **no produce dos salidas**. → `adr/0008`

## Convenciones

- **Documentación y mensajes de commit en español.** Identificadores, nombres de
  paquetes y de tablas en inglés.
- **Pocas dependencias.** `net/http` de la stdlib para el ruteo; se agrega una
  librería solo cuando resuelve algo que la stdlib no. Cada dependencia nueva
  se justifica en un ADR. → `adr/0002`
- **Errores uniformes** en toda la API: mismo cuerpo JSON, mismo formato.
- Las migraciones son **SQL versionado, hacia adelante**. Nada de ORM que
  genere el esquema.
- Los secretos salen de variables de entorno (`.env` local, gestor externo en
  la nube). `.env` nunca se versiona; `.env.example` sí.
- **Nunca se crean claves JSON de cuenta de servicio de GCP**, ni siquiera para
  probar. La autenticación hacia GCP va por Workload Identity Federation. Una
  clave creada "temporalmente" acaba en el repositorio. → `adr/0015` (D3)
- **El contrato manda.** Un endpoint nuevo entra primero en
  `backend/openapi/openapi.yaml`. La API lo sirve en `GET /openapi.yaml`.

## Estado actual

Entrega 1 entregada y grabada. **65 de 90 operaciones** responden; el resto
lleva `x-estado: planificado` en el contrato. El flujo completo se recorre de
punta a punta con `make demo` y la colección entera con `make postman-completo`.

Después de grabar el video se completó el módulo `media`: **escaneo
antimalware con ClamAV** y **transcodificación a HLS** (`worker-media` sobre la
cola `bulk`), más la entrega firmada del manifiesto. La cadena es
`uploaded → scanning → clean → processing → ready`, y lo infectado no llega a
FFmpeg. Ver [`arquitectura/media-plan.md`](arquitectura/media-plan.md) y la nota
de estado al final del `adr/0011`.

También se cerró `media-sessions`: la credencial de reproducción por
inscripción, que en GCP pasa de URL firmada a cookie de CDN sin que el cliente
cambie (ADR-0015, D2).

**Los guiones y el reparto de los videos no se versionan** (`demo/guion.md`,
`demo/guion-entrega2.md`, `demo/reparto.md`): se trabajan en local y están en el `.gitignore`. El
de la Entrega 1 describe lo que se grabó, no el estado actual del repositorio.

**La Entrega 2 es el despliegue básico en la nube**, sobre **dos máquinas
virtuales**: el enunciado prohíbe Cloud Run, CDN, balanceadores, autoescalado y
alta disponibilidad, porque lo que evalúa es la capacidad medida de esa
configuración fija. El alcance está en
[`arquitectura/alcance-entrega-2.md`](arquitectura/alcance-entrega-2.md), la
decisión en `adr/0016` —que corrige el `adr/0015`— y el plan ejecutable en
[`arquitectura/despliegue-gcp.md`](arquitectura/despliegue-gcp.md), que es el
punto de entrada de la conversación que lo ejecute.

La demostración se hace con Postman. Los videos duran como **máximo 20
minutos**. El reparto entre las cuatro personas (`demo/reparto.md`) tampoco se
versiona. Ver
`arquitectura/alcance-entrega-1.md` y `arquitectura/pendientes.md`.

**Antes de empujar, `make ci` y esperar su código de salida.** No basta leer
«Todo en verde» dentro del log: eso lo imprime `make demo`, que es una parte.
Durante el trabajo, `make rapido` (~13 s) cubre formato, arquitectura, `vet` y
pruebas sin detector de carreras.

Las órdenes de Go comparten tres volúmenes de caché —compilación, módulos y
binarios de las herramientas—. Sin la de compilación cada contenedor recompila
el árbol entero: es la diferencia entre `make ci` en minuto y medio y en doce.
Un script nuevo que compile Go usa `$(EN_GO)`, no un `docker run` propio.

**La Entrega 3 es la arquitectura elástica** (`adr/0019`): dos grupos de
instancias (API y workers) de 1 a 3, cada uno con su autoscaler, un balanceador
HTTPS delante de la API y Redis en su propia máquina. El entorno de Terraform
es `infra/environments/entrega3`, que heredó el estado de `entrega2`; este
último está congelado y `make tf` lo rechaza. Los archivos de `deploy/` y
`scripts/` van siempre con LF (`.gitattributes`): Terraform los lee del disco y
los entrega a las máquinas tal cual.

**La Entrega 5 es serverless e infraestructura como código** (`adr/0021`):
`badge.issue` corre en la Cloud Run function `mooc-insignias`, activada por
Eventarc desde su propio topic, y el worker ya no la atiende. El entorno de
Terraform es `infra/environments/entrega5`, que heredó el estado de
`entrega4`, ahora congelado. El módulo de Go se llama `mooc.local/backend`
porque Cloud Run functions exige un punto en la ruta. `make prueba-funcion`
prueba la función en local con el emulador de Pub/Sub.

**El proyecto de GCP `mooc-509602` se cerró el 28 de noviembre de 2026** y se
borra a los 30 días, estado de Terraform incluido. Las URL de Cloud Run de los
informes ya no responden. Un despliegue nuevo necesita otro proyecto, desde
cero, con la guía `docs/entrega5/despliegue.md`.

En entregas siguientes: frontend y despliegue en **GCP**. Las decisiones de hoy
se toman sin amarrarse al proveedor; el mapeo previsto está en
`arquitectura/disenos/ruta-a-gcp.md`.
