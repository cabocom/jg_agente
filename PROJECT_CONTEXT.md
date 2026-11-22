# CONTEXTO DE PROYECTO: jg_agente

**Versión del documento:** 1.7.1  
**Fecha de consolidación:** 22 de noviembre de 2026  
**Componente:** Execution Plane (Motor Autónomo de Ejecución)  
**Estado:** Producción / Consolidado en v1.7.1. Endurecimiento Anti-Fallback IA y Seguridad (Fase 2):
- Descomposición SOLID de Clases y Nodos, Tipado Polimórfico SDK y Desacoplamiento Services-API (ISSUE-11 / commits `e305507`, `993f941`, `951bd79`):
  * Descomposición de Clases Monolíticas (Regla 8.1): `CapabilityRegistry` (`app/core/registry.py`) modularizado en sub-registros especializados `ToolRegistry`, `EngineRegistry` y `PluginCatalog` (`app/core/registry_subregistries.py`) preservando compatibilidad transparente (`__getattr__`) y soporte de tipado polimórfico `AgentTool | SDKAgentTool`; `SecurityAuditLogger` modularizado delegando la formulación de eventos en `AuditRecorder` (`app/security/audit_recorder.py`); `SSRFValidator` ajustado a <= 10 métodos públicos delegando helpers de argumentos. Todas las clases del runtime quedan estrictamente con <= 10 métodos públicos.
  * Desacoplamiento Unidireccional Services -> API: Erradicado el 100% de los imports inversos desde `app/services/` hacia `app/api/executions` mediante la extracción de `persist_execution_outcome` en `app/services/execution_persistence_service.py` con respaldo automático a spool de emergencia (`spool_emergency_execution`), unificando la persistencia en `execution_orchestrator.py`, `hitl_interrupt_service.py`, `hitl_resume_service.py` y `background_execution_service.py`.
  * Modularización de Funciones Complejas: Descompuestas en funciones auxiliares <= 40 líneas `plan_node` (`app/nodes/plan.py`), `_resolve_raw_final_response` (`app/nodes/conclude_response_synthesizer.py`), `rollback_node` (`app/nodes/rollback.py`), `verify_node` (`app/nodes/verify.py`), `evaluate_steps_risk` (`app/nodes/risk_assess_evaluator.py`) y `verify_control_plane_auth` (`app/security/auth.py`).
  * Modularidad de ficheros del core (<= 300 LOC, salvo `app/core/config.py` con 302 LOC) y suite completa de 479 tests pasando al 100%.
- Eliminación de Duplicación DRY de Contratos SDK, HMAC y SSRF (ISSUE-10): Unificación y re-exportación directa desde `jg_agente_sdk` (`jg_sdk`) de los contratos canónicos de plugins (`BasePlugin`, `BaseEngine`, `PluginMetadata`, `PlannerEngine`, `VerifierEngine`, `ObserverEngine` en `app/plugins/base.py`), herramientas y resultados (`AgentTool`, `RiskLevel`, `ToolResult`, `ToolType` en `app/models/tools.py`), modelos IO y contexto (`AgentInput`, `AgentOutput`, `UserContext`, `PersistenceMetadata` en `app/models/io.py`), enumeraciones canónicas (`ApprovalStatus`, `ExecutionStatus`, `GoalStatus`, `PersistenceStatus`, `PolicyDecision`, `RiskLevel`, `StepStatus`, `ToolType`, `VerificationStatus` en `app/models/enums.py`), registros cognitivos (`IntentModel`, `PlanStep`, `ExecutionPlan`, `StepExecutionRecord`, `ApprovalRecord`, `AuditRecord`, `SecurityEvaluationResult` en `app/models/records.py`), primitivas criptográficas HMAC (`DEFAULT_MAX_TIMESTAMP_SKEW_SECONDS`, `compute_body_sha256`, `compute_canonical_string`, `compute_hmac_signature`, `verify_hmac_signature` en `app/security/auth.py`), y políticas de red y DNS Pinning (`DEFAULT_BLOCKED_NETWORKS`, `DEFAULT_BLOCKED_HOSTNAMES`, `DEFAULT_ALLOWED_SCHEMES`, `RFC1918_NETWORKS`, `SSRFValidationError` en `app/security/ip_policy.py` y `_build_pinned_info` en `app/security/ssrf_url_inspector.py`). Erradicadas más de 400 líneas de código duplicado y fallbacks obsoletos manteniendo 100% de retrocompatibilidad.
- Corrección de PolicyDecision, Checkpointer Asíncrono e Higiene de Excepciones (ISSUE-09): En `app/api/tools.py`, corregida la verificación de decisiones de seguridad alineándola con `PolicyDecision.REQUIRE_HUMAN_APPROVAL.value` y `PolicyDecision.DENY.value`. En `app/core/checkpointer.py`, implementado `get_checkpointer_async` con reintentos basados en `asyncio.sleep` para la inicialización en el `lifespan` de FastAPI (`app/main.py`), previniendo bloqueos del bucle de eventos. En `app/security/sanitizer.py`, erradicados los bloques ciegos `except Exception: pass` en favor de capturas tipadas `(OSError, ValueError)` con traza de depuración. En `app/core/registration_store.py`, garantizado el cierre preventivo del descriptor de archivo (`fd`) ante fallos previos a la apertura en modo texto.
- Unificación de SSRFValidationError y Captura DNS (ISSUE-08): Eliminada la definición duplicada de `SSRFValidationError` en `app/security/ip_policy.py`, unificándola como SSOT importada desde `jg_sdk.security.ssrf`. Corregida la captura de fallos de resolución DNS en `validate_url`, `validate_url_async`, `resolve_and_pin_url` y `resolve_and_pin_url_async` (`app/security/ssrf_validator.py`) mediante `except (socket.gaierror, SSRFValidationError) as dns_err:`, garantizando que excepciones lanzadas por `resolve_host` no provoquen crash y retornen `(False, ...)`.
- Seguridad de Webhooks y Erradicación de Fuga de Secretos en Plano (ISSUE-07): En `app/services/execution_notification_service.py`, validación obligatoria contra SSRF (`SSRFValidator.assert_safe_url`) de URLs de destino (`callback_url`), rechazando destinos a metadatos cloud (`169.254.169.254`) o localhost/IPs privadas no autorizadas. Erradicación total del envío de `PERMANENT_AGENT_SECRET` en texto plano en las cabeceras `Authorization` y `X-Agent-Secret` tanto en `execution_notification_service.py` como en `app/core/registration_client.py:86-125`, sustituyéndolo exclusivamente por autenticación simétrica firmada con HMAC-SHA256 (`X-Agent-ID`, `X-Timestamp`, `X-Nonce`, `X-Signature`).
- Fail-Loud y Erradicación de Falsos Satisfied (ISSUE-06): En `app/nodes/evaluate.py` y `evaluate_parser.py`, todo fallo de inferencia del LLM evaluador, indisponibilidad, salida vacía o JSON truncado/inválido fuerza estrictamente `GoalStatus.FAILED`, `is_resolved=False` y genera un `ExecutionError(code="LLM_EVALUATION_FAILED", fatal=True)` en el estado. En `app/nodes/reason_classifier.py` y `reason_plan_expander.py`, se propagan directamente las excepciones de inferencia sin absorción ciega y la heurística de cortesía queda confinada a `MockChatModel`. En `reason.py` y `llm_openai.py`, se erradicó la absorción de fallos en `bind_tools` y el envoltorio silencioso `{"input": raw_args}` ante JSON de tool_calls corrupto o truncado (lanzando `ValueError`).
- Prohibición de Mock en Producción (ISSUE-05): Prohibición estricta de `MockChatModel` en entornos de producción (`ENV=production`/`prod`) tanto en arranque (`Settings._resolve_llm_defaults`) como en factoría (`get_chat_model`), con lanzamiento de `RuntimeError`. Erradicación de fallbacks silenciosos a `MockChatModel` ante proveedores no soportados en favor de `ValueError` fail-loud explícito. Refactorización de `reason_intent_resolver.py` mediante `isinstance(model, MockChatModel)` estricto en lugar de inspección heurística por substrings. Suite completa de tests pasando al 100% y Ruff limpio.
- Fase MCP y Runtime Determinista (Issues #83, #84, #85):
  * Exposición de `input_schema`: `CapabilityRegistry.get_capabilities_summary()` inspecciona `args_schema` y emite el esquema OpenAPI JSON Schema estándar en `/capabilities`, permitiendo autodescubrimiento determinista a clientes MCP externos.
  * Invocación Determinista (`POST /tools/{tool_name}/execute`): Router `app/api/tools.py` desacoplado que ejecuta herramientas directamente a través de `SecurityGuard.execute_tool`, aplicando autenticación HMAC-SHA256, RBAC, gobernanza HITL (409 Conflict si requiere aprobación) y trazabilidad completa en `SecurityAuditLogger`.
  * Adopción de `jg_sdk.security.ssrf`: `SSRFValidator` en `app/security/ssrf_validator.py` hereda de `jg_sdk.security.ssrf.SSRFValidator`, eliminando duplicidad de código. Sustituida la importación de `httpcore._backends` en `dns_pinning.py` por las clases públicas exportadas por `httpcore`.
- Refactorización Estructural SOLID v2.0 (jg_agente#82):
  * Router FastAPI (`app/api/executions.py`): Adelgazado de 1.452 LOC a 284 LOC mediante servicios de orquestación (`execution_orchestrator`, `execution_query_service`, `execution_persistence_service`, `hitl_resume_service`, `hitl_interrupt_service`, `execution_notification_service`, `background_execution_service`).
  * Seguridad (`app/security/`): Descomposición de monolitos `ssrf.py` (838 -> 61 LOC) en `dns_pinning.py`, `ip_policy.py`, `safe_http_client.py`, `ssrf_url_inspector.py`, `ssrf_validator.py`. Modularización de `guard.py` (626 -> 232 LOC) en `guard_policy.py`, `sanitizer.py`, `tool_executor.py`. Modularización de `audit.py` (458 -> 278 LOC) en `audit_builders.py`, `audit_persistence.py`.
  * Grafo y Motor Core (`app/core/`): Descomposición de `graph.py` (730 -> 63 LOC) en `graph_builder.py`, `graph_routes.py`, `graph_nodes.py`, `graph_edges.py`, `graph_topology.py` garantizando agnosticismo radical (validado por AST). Modularización de `llm.py` (517 -> 88 LOC) en `llm_openai.py`, `llm_mock.py`, `llm_ratelimit.py`. Modularización de `registration.py` (534 -> 32 LOC) en `registration_client.py`, `registration_service.py`, `registration_store.py`. Modularización de `checkpointer.py` (326 -> 183 LOC) y `plugin_manager.py` (349 -> 229 LOC).
  * Nodos Cognitivos (`app/nodes/`): `reason.py` (609 -> 131 LOC) modularizado en `reason_plan_expander.py`, `reason_classifier.py`, `reason_context.py`, `reason_intent_resolver.py`. `execute.py` (458 -> 185 LOC) modularizado en `execute_step_runner.py`, `execute_approval_context.py`. `human_approval.py` (413 -> 140 LOC) en `human_approval_payload.py`, `human_approval_decision.py`. `conclude.py` (408 -> 166 LOC) en `conclude_response_synthesizer.py`, `conclude_payload_builder.py`. `risk_assess.py` (358 -> 194 LOC) en `risk_assess_evaluator.py`. `evaluate.py` (348 -> 181 LOC) en `evaluate_prompt.py`, `evaluate_parser.py`.
  * Modelos y Prompts (`app/models/`, `app/prompts/`): `manager.py` (539 -> 202 LOC) externalizando constantes en `i18n_constants.py` y `cognitive_strings.py` (< 240 LOC). Modelos desglosados en `enums.py`, `records.py`, `telemetry_schemas.py` sin exceder 225 LOC.
  * Límite Máximo: Ficheros en `app/` acotados a <= 300 LOC (salvo `app/core/config.py` con 302 LOC). Cobertura y retrocompatibilidad al 100% (479 tests pasando).  
- Soporte i18n y Externalización de Prompts (jg_agente#80): Desacoplamiento y externalización de plantillas de prompts de `reason.py` hacia `app/prompts/templates/{es,en,fr,de,it}/` gestionadas por `PromptManager`. Soporte multilingüe en 5 idiomas (Español, Inglés, Francés, Alemán, Italiano), resolución jerárquica de locales (`request.locale -> plugin.default_locale -> settings.DEFAULT_LOCALE -> 'es'`), directivas cognitivas localizadas y trazabilidad de idioma en `CognitiveStepRecord`.
- Integración Canónica con `jg_agente_sdk` (REFACTOR-SDK-001): Establecimiento del SDK como Fuente Única de Verdad (SSOT) para contratos de herramientas (`AgentTool`, `ToolResult`, `RiskLevel`, `ToolType`) y plugins (`BasePlugin`, `BaseEngine`). `app.models.tools.AgentTool` hereda directamente de `jg_sdk.contracts.AgentTool` añadiendo únicamente el adaptador de LangChain (`as_langchain_tool`). Eliminada la duplicidad de 240 líneas de código.
- Razonamiento Iterativo Proactivo y Gobernanza HITL Multi-Paso:
  * Control de Contexto y Protección contra Error 413: Truncamiento defensivo bidireccional (head/tail) de mensajes de herramientas en `execute_step_runner.py` y `evaluate.py` a 2.500 caracteres, previniendo saturación de ventana de contexto (HTTP 413 Payload Too Large) ante salidas voluminosas de subprocesos o comandos `docker logs`.
  * Soporte de re-evaluación semántica en grafo cognitivo con `GoalStatus` (`satisfied`, `needs_more_info`), contador de iteraciones `iteration`/`max_iterations`, y deduplicación semántica (`_normalize_args`) que ignora metadatos artificiales (`request_id`) para evitar bucles ciegos sobre el mismo comando.
  * Planificación y Desglose HITL Transparente (`_expand_full_action_plan_with_llm`): En solicitudes operativas mutativas, el LLM formula de antemano el plan completo de etapas con metadatos de riesgo y acción, impidiendo ocultar mutaciones posteriores tras una primera aprobación.
  * Ejecución Multi-Paso Pre-Aprobada: En `execute_node`, el bypass de HITL autoriza todos los `step_id` del plan validado por el operador.
  * Trazabilidad Saga LIFO Detallada (`rollback_node`): Emite un `CognitiveStepRecord` por cada acción compensatoria ejecutada en orden inverso, permitiendo auditoría granular en el Dashboard.
- Fase 08 completada: Cliente de registro Zero-Trust, bootstrap tokens, CredentialStore (permisos POSIX 0600) y heartbeat periódico.  
- Fase 11 completada: Extracción e integración de plugins especializados (`jg_plugin_conversational`, `jg_plugin_devops` y `jg_plugin_datosgob`).  
- Despliegue Multi-Agente Unificado: Soporte de múltiples perfiles desde la misma imagen Docker mediante `ENABLED_PLUGINS` (`jg_agente_conversacional` en :8001, `jg_agente_devops` en :8002 y `jg_agente_datosgob` en :8881).  
- Persistencia Core y Aislamiento Multi-Agente (GLOBAL-002 / ISSUE-AGENT-003): Cada runtime dispone de su propia base de datos dedicada en el PostgreSQL compartido `jg_agente_postgres` (puerto 5433), garantizando aislamiento absoluto de checkpoints, transacciones e hilos de ejecución sin alterar el agnosticismo del Core.  
- Post-Auditoría Codex (GLOBAL-001 / ISSUE-AGENT-001): Autenticación estricta y anti-replay en router `/executions` con firma canónica HMAC-SHA256 (`METHOD\nPATH\nTIMESTAMP\nSHA256(BODY)`), ventana de 300s y validación de `X-Agent-ID`.  
- Post-Auditoría 2 (GLOBAL-01 / GitLab jg_agente#52): Erradicación total de secretos pre-aprovisionados hardcodeados en orquestación (`docker-compose.yml`); adopción de interpolación obligatoria `${JG_CONVERSATIONAL_SECRET:?err}` y `${JG_DEVOPS_SECRET:?err}` garantizando sincronización simétrica de firmas HMAC con el Dashboard.  
- Post-Auditoría 2 (GLOBAL-02 / GitLab jg_agente#53): Consolidación del flujo criptográfico simétrico para registro dinámico de agentes; jg_agente persiste localmente el `permanent_secret` suministrado por el Dashboard en `.agent_credentials.json` (permisos 0600) y valida las peticiones entrantes contra su secreto único mientras el Dashboard lo preserva cifrado en reposo para computar las cabeceras `X-Signature`.  
- Post-Auditoría 2 (GLOBAL-03 / GitLab jg_agente#54): Compatibilización de tiempos de respuesta del ciclo cognitivo de 9-10 nodos (`observe` a `conclude`); elevación del timeout de conexión síncrona en el Dashboard a 120s (`AGENT_HTTP_TIMEOUT=120`) y consolidación del flujo asíncrono (`sync=false` / `parameters.async=True`) con respuesta inmediata HTTP 202 Accepted encolada en BackgroundTasks y consulta periódica vía `GET /executions/{thread_id}`.  
- Post-Auditoría 2 (GLOBAL-05 / GitLab jg_agente#56): Trazabilidad distribuida y propagación de Correlation-ID; implementación de `app/core/correlation.py` con `ContextVar`, `CorrelationLogFilter` y `CorrelationIdMiddleware` para captura/retorno de `X-Correlation-ID`; inyección en esquemas Pydantic (`AgentInput`, `AgentOutput`, `ExecutionThreadDetail`, `AuditRecord`, `AgentState`), en la orquestación de LangGraph y en el registro persistido de `SecurityAuditLogger` (`CoreAuditRecord.details`).  
- Post-Auditoría 2 (AGENTE-SEC-01 / GitLab jg_agente#57): Mitigación de escape de contenedor y compromiso root; erradicación de montaje directo de `/var/run/docker.sock` y eliminación de `user: "0:0"` en `jg_agente_devops` (ejecución no-root obligatoria UID 10001 `appuser`); integración del servicio `jg_docker_socket_proxy` (`tecnativa/docker-socket-proxy`) con ACLs restrictivas (`CONTAINERS=1`, `POST=1`, `VOLUMES=0`, `EXEC=0`), vinculación de puertos a `127.0.0.1` y protección en código (`PROTECTED_INFRASTRUCTURE_CONTAINERS`).  
- Invocación Síncrona en Adaptador LLM: `OpenAICompatibleChatModel` implementa `_generate()` delegando de forma segura en `_agenerate()` (mediante aislamiento en ThreadPoolExecutor en presencia de event loops activos), permitiendo la interoperabilidad transparente con herramientas y plugins que ejecutan invocaciones síncronas (`llm.invoke()`).
- Suite de Pruebas: Suite completa pasando al 100% (Ruff limpio, MyPy estricto en 151 ficheros de `app/` y `tests/`, 479 tests Pytest).

---

## 1. Propósito del Proyecto

`jg_agente` es el **Execution Plane** (motor autónomo de ejecución desacoplado) del ecosistema. Su propósito exclusivo es ejecutar tareas de razonamiento, planificación y acción orientadas a objetivos mediante grafos de estados (LangGraph), operando como un proceso aislado dentro de una red privada.

`jg_agente` no está expuesto directamente a Internet ni interactúa directamente con usuarios finales. Recibe estímulos normalizados desde el plano de control (`jg_dashboard`) o adaptadores externos autorizados, ejecuta el ciclo cognitivo necesario mediante herramientas (`AgentTool`) y motores de dominio (`Engines`), y devuelve resultados normalizados.

---

## 2. Principios Arquitectónicos Fundamentales

1. **Agnosticismo Radical del Core:**
   El Core de `jg_agente` no contiene conocimiento de dominios específicos (telefonía, devops, finanzas, etc.). Queda terminantemente prohibido el uso de bifurcaciones condicionales basadas en el tipo de agente:
   ```python
   # PROHIBIDO EN EL CORE:
   if agent_type == "conversational":
       ...
   if is_devops:
       ...
   ```
   El comportamiento se define exclusivamente a través de la composición de capacidades (`CapabilityRegistry`) aportadas por los plugins instalados.

2. **Ausencia Absoluta de Interfaces Externas en el Agente:**
   `jg_agente` **NO contiene interfaces de comunicación**. No conoce Asterisk, Telegram, WhatsApp, Slack, Webhooks de terceros ni formatos propietarios.
   - Toda entrada al agente es un `AgentInput` normalizado.
   - Toda salida del agente es un `AgentOutput` normalizado.
   - Todos los protocolos y adaptadores de transporte pertenecen a `jg_dashboard` o a gateways externos.

3. **Separación Estricta de Planos:**
   - **Control Plane (`jg_dashboard`):** Usuarios, RBAC, registro de agentes, emisión de tokens, monitoreo agregado, consola HITL, adaptadores externos.
   - **Execution Plane (`jg_agente`):** Grafo LangGraph, plugins, engines, tools, sandbox de ejecución, persistencia local de ejecuciones y checkpoints.
   - **Regla de oro de persistencia:** `jg_dashboard` **NUNCA** se conecta a la base de datos de `jg_agente`. Toda interacción es vía API REST autenticada (`POST /executions/trigger`, `POST /executions/{id}/approve`, etc.).

4. **Inversión de Control mediante Plugins:**
   Un Plugin es la unidad mínima de extensión distribuible. Los plugins declaran herramientas (`AgentTool`), modelos y engines especializados. El Core orquesta; el plugin provee capacidades.

5. **Seguridad por Diseño (Security First):**
   Toda invocación a herramientas pasa por el `SecurityGuard` del Core, que verifica permisos, niveles de riesgo (`RiskLevel`), sanitización universal recursiva contra inyección de comandos shell y directory traversal (independiente de la clave o profundidad de anidación), directivas SSRF y políticas HITL antes de la ejecución.

6. **Arquitectura en Capas SOLID y Desacoplamiento de Servicios (`app/services/`):**
   Los routers FastAPI (`app/api/`) actúan exclusivamente como adaptadores HTTP delgados (<300 LOC), delegando la lógica de negocio y persistencia a servicios especializados:
   - `execution_orchestrator.py`: Inicialización de estado y ejecución de pipelines cognitivos en LangGraph.
   - `hitl_resume_service.py`: Reanudación y resolución de flujos HITL (`Command(resume=...)`).
   - `hitl_interrupt_service.py`: Captura y serialización de pasos cognitivos en pausas operacionales.
   - `execution_persistence_service.py`: Persistencia transaccional en PostgreSQL con reintentos exponenciales y spooling de emergencia en disco local.
   - `execution_query_service.py`: Consulta y armonización de estado entre el checkpointer de LangGraph y la BD relacional.
   - `execution_notification_service.py`: Emisión de webhooks con autenticación de agente y trazabilidad distribuida.
   - `background_execution_service.py`: Gestión de ejecuciones asíncronas de fondo mediante BackgroundTasks.

7. **Arquitectura de Seguridad Modular y Desacoplada (`app/security/`):**
   El subsistema de seguridad se descompone en submódulos especializados de responsabilidad única (<300 LOC) integrados con `jg_sdk`:
   - `auth.py`: Verificación de autenticación HMAC-SHA256 del Control Plane (`verify_control_plane_auth`) y re-exportación de primitivas criptográficas desde `jg_sdk.security.hmac`.
   - `guard.py`: Fachada de intercepción para `execute_tool()` y sanitización de entrada.
   - `guard_policy.py`: Evaluación desacoplada de políticas de riesgo, RBAC, degradación de checkpoints y HITL.
   - `sanitizer.py`: Detección universal y recursiva de inyección de comandos shell, directory traversal y escapes de jail del workspace.
   - `tool_executor.py`: Invocación física segura (sync/async) con control de timeout determinista y encapsulación de `ToolResult`.
   - `ssrf.py`: Fachada canónica y singleton thread-safe de prevención SSRF.
   - `ssrf_validator.py`: Validador central (`SSRFValidator`) que hereda directamente de `jg_sdk.security.ssrf.SSRFValidator`, inyectando `settings.SSRF_*` y resolución DNS síncrona/asíncrona con DNS Pinning.
   - `dns_pinning.py`: Backends httpcore públicos (`SSRFSafeSyncBackend`, `SSRFSafeAsyncBackend`) con resolución DNS previa y pinning a nivel socket TCP (mitigación TOCTOU).
   - `safe_http_client.py`: Clientes y transportes HTTP seguros (`SSRFSafeTransport`, `SSRFSafeAsyncTransport`).
   - `ip_policy.py`: Re-exportación canónica desde `jg_sdk.security.ssrf` de constantes normativas (`DEFAULT_ALLOWED_SCHEMES`, `DEFAULT_BLOCKED_HOSTNAMES`, `DEFAULT_BLOCKED_NETWORKS`, `RFC1918_NETWORKS`) y excepción `SSRFValidationError`.
   - `ssrf_url_inspector.py`: Análisis léxico preliminar de URLs, delegación de `build_pinned_info` a `jg_sdk.security.ssrf` e inspección recursiva de payloads en herramientas.
   - `audit.py`: Logger de auditoría inmutable en memoria (`SecurityAuditLogger`) con búfer circular.
   - `audit_recorder.py`: Delegado especializado (`AuditRecorder`) para la formulación y registro de eventos de seguridad.
   - `audit_builders.py`: Factoría constructora de `AuditRecord` tipados para decisiones, estímulos, ejecuciones y transiciones de estado.
   - `audit_persistence.py`: Persistencia asíncrona no bloqueante en PostgreSQL (`core_audit_records`) con desacoplamiento de integridad referencial.

8. **Estructura Completa de Módulos (`app/`):**
   ```text
   app/
   ├── main.py                              # Entrypoint FastAPI y ciclo de vida (lifespan)
   ├── api/                                 # Adaptadores HTTP REST delgados
   │   ├── executions.py                    # Ciclo cognitivo y resolución HITL (/executions/*)
   │   ├── telemetry.py                     # Observabilidad (/health, /metrics, /capabilities)
   │   └── tools.py                         # Invocación directa determinista (/tools/{tool_name}/execute)
   ├── core/                                # Motor central, grafo, LLM, plugins y registro
   │   ├── async_compat.py                  # Helpers de interoperabilidad sync/async
   │   ├── boot.py                          # Secuencia de arranque y validación de capacidades
   │   ├── checkpointer.py                  # Inicialización sync/async del checkpointer de LangGraph
   │   ├── checkpointer_allowed_classes.py  # Lista blanca de tipos serializables en checkpoints
   │   ├── config.py                        # Configuración tipada Pydantic Settings
   │   ├── correlation.py                   # ContextVar, filtro y middleware X-Correlation-ID
   │   ├── graph.py / graph_builder.py      # Ensamblaje estático del grafo cognitivo en boot
   │   ├── graph_edges.py / graph_nodes.py  # Enrutamiento, aristas, topología y envoltorios de nodos
   │   ├── graph_routes.py / graph_topology.py
   │   ├── heartbeat.py                     # Servicio periódico de heartbeat hacia jg_dashboard
   │   ├── llm.py / llm_openai.py           # Factoría LLM, cliente OpenAI-compatible, mock y rate-limit
   │   ├── llm_mock.py / llm_ratelimit.py
   │   ├── plugin_loader.py / plugin_manager.py # Descubrimiento y carga de plugins
   │   ├── postgres_saver.py                # Adaptador PostgresSaver para checkpoints
   │   ├── registration*.py                 # Cliente, servicio y store (0600) de registro Zero-Trust
   │   └── registry.py / registry_subregistries.py # CapabilityRegistry, ToolRegistry, EngineRegistry, PluginCatalog
   ├── db/                                  # Capa de persistencia relacional SQLAlchemy
   │   ├── base.py / exceptions.py / models.py / session.py
   ├── models/                              # Contratos y esquemas (re-exportados desde jg_sdk + estado local)
   │   ├── enums.py / io.py / records.py / registration.py / state.py / telemetry_schemas.py / tools.py
   ├── nodes/                               # Nodos del grafo cognitivo LangGraph
   │   ├── observe.py / reason*.py / plan.py / risk_assess*.py / human_approval*.py
   │   └── execute*.py / verify.py / rollback.py / evaluate*.py / conclude*.py
   ├── plugins/                             # Contratos base de plugins y engines (re-exportados de jg_sdk)
   │   └── base.py
   ├── prompts/                             # Gestor i18n, constantes y plantillas en 5 idiomas
   │   ├── manager.py / i18n_constants.py / cognitive_strings.py
   │   └── templates/{es,en,fr,de,it}/{system,hitl_planning,hitl_human,intent_classifier,guidance}.txt
   ├── security/                            # Guard, SSRF (jg_sdk), DNS pinning, HMAC auth y auditoría
   └── services/                            # Orquestación, consultas, persistencia, HITL, webhooks y background
   ```

---

## 3. Matriz de Responsabilidades

| Responsabilidad | Core (`jg_agente`) | Plugins (`jg_plugin_*`) | Dashboard (`jg_dashboard`) |
| :--- | :--- | :--- | :--- |
| **Orquestación del Grafo** | **Exclusiva** (LangGraph) | Prohibida | Invocación remota vía API |
| **Modelos de Entrada/Salida** | Define `AgentInput`/`AgentOutput` | Consume contratos | Normaliza entradas externas |
| **Herramientas de Negocio** | Provee contrato `AgentTool` | **Implementa Tools** | Solo visualiza metadata |
| **Engines de Dominio** | Define interfaces abstractas | Implementa engines concretos | Ninguna |
| **Evaluación de Riesgo** | `SecurityGuard` (Políticas) | Declara metadata de riesgo | Visualiza y aprueba (HITL) |
| **Rollback de Operaciones** | Ejecuta compensaciones | Declara `rollback_func` | Ninguna |
| **Persistencia de Checkpoints** | Tablas `core_*` | Tablas prefijadas `plugin_*` | Tablas propias (DB separada) |
| **Gestión de Identidad/Usuarios** | Ninguna (solo API keys internas) | Ninguna | **Exclusiva** (JWT, RBAC) |
| **Adaptadores (Asterisk, Telegram)** | **Prohibido** | Prohibido | **Exclusiva** |

---

## 4. Contratos Principales del Core

### 4.1 `AgentInput` y `AgentOutput`

```python
from pydantic import BaseModel, Field
from typing import Optional, Dict, Any, List


class AgentInput(BaseModel):
    execution_id: str = Field(..., description="ID único de la ejecución asignado por el invocador")
    thread_id: str = Field(..., description="ID de sesión o hilo conversacional persistente")
    prompt: str = Field(..., description="Estímulo principal de texto normalizado")
    parameters: Dict[str, Any] = Field(
        default_factory=dict, description="Parámetros opcionales del contexto"
    )
    user_context: Optional[Dict[str, Any]] = Field(
        default=None, description="Contexto del usuario autenticado en el Dashboard"
    )
    locale: str = Field(
        default="es", description="Código ISO 639-1 del idioma de interacción ('es', 'en', 'fr', 'de', 'it')"
    )


class AgentOutput(BaseModel):
    execution_id: str
    thread_id: str
    status: str  # "completed", "waiting_approval", "failed", "cancelled"
    response: str
    data: Optional[Dict[str, Any]] = None
    execution_time_ms: float
    requires_approval: bool = False
    pending_approval_id: Optional[str] = None
```

### 4.2 `AgentTool` y `ToolResult`

Toda herramienta en el sistema debe satisfacer el contrato estricto `AgentTool`:

```python
from enum import Enum
from typing import Callable, Optional, Type, Dict, Any
from pydantic import BaseModel


class RiskLevel(str, Enum):
    LOW = "low"
    MEDIUM = "medium"
    HIGH = "high"
    CRITICAL = "critical"


class ToolType(str, Enum):
    READ = "read"
    MUTATION = "mutation"
    INTERACTION = "interaction"


class ToolResult(BaseModel):
    success: bool
    output: Any
    error: Optional[str] = None
    duration_ms: float
    metadata: Dict[str, Any] = {}
    rollback_context: Optional[Dict[str, Any]] = None


class AgentTool(BaseModel):
    name: str
    description: str
    category: str
    version: str = "1.0.0"
    args_schema: Type[BaseModel]
    func: Callable[..., ToolResult]
    risk_level: RiskLevel = RiskLevel.LOW
    required_permissions: List[str] = []
    tool_type: ToolType = ToolType.READ
    read_only: bool = True
    reversible: bool = False
    idempotent: bool = False
    makes_http_requests: bool = False
    timeout_sec: float = 30.0
    rollback_func: Optional[Callable[[Dict[str, Any]], ToolResult]] = None
```

### 4.3 Semántica de Rollback
- Si `reversible == True`, la herramienta DEBE proporcionar obligatoriamente un `rollback_func` válido.
- La ejecución de una herramienta reversible genera un `rollback_context` dentro de su `ToolResult`.
- Si `reversible == False`, cualquier intento de compensación registrará explícitamente `NO_ROLLBACK_AVAILABLE`.
- El planificador o el motor de recuperación jamás contiene condicionales por nombre de herramienta (`if tool_name == ...`). Invoca directamente `tool.rollback_func(rollback_context)`.

---

## 5. Ciclo Cognitivo y Construcción del Grafo

### 5.1 Ciclo Teórico Completo
```text
ESTÍMULO (AgentInput)
   ↓
OBSERVAR (observe)
   ↓
RAZONAR (reason)
   ↓
DECIDIR / PLANIFICAR (plan)
   ↓
EVALUAR RIESGO (risk_assess)
   ↓
APROBACIÓN HUMANA (human_approval - HITL)
   ↓
ACTUAR (execute)
   ↓
VERIFICAR (verify)
   ↓
DIAGNOSTICAR / ROLLBACK (diagnose / rollback)
   ↓
CONCLUIR (conclude)
   ↓
SALIDA (AgentOutput)
```

### 5.2 Ensamblado del Grafo en Tiempo de Boot
El grafo **NO se ensambla dinámicamente en cada ejecución**, sino una única vez durante el inicio de la aplicación en función de las capacidades registradas:

1. **Nodos Base Obligatorios:**
   - `reason`: Análisis del estímulo y toma de decisiones mediante LLM.
   - `execute`: Invocación controlada de herramientas con paso previo por `SecurityGuard`.
   - `evaluate`: Evaluación semántica del objetivo (`satisfied`, `needs_more_info`, `blocked_missing_capability`, `failed`) con síntesis directa al usuario en `explanation` (sin meta-comentarios de auditoría en tercera persona).
   - `conclude`: Síntesis de la respuesta final y emisión de `AgentOutput` (con filtrado defensivo anti-metacomentarios priorizando datos limpios de las herramientas).

2. **Nodos Opcionales Condicionados por Capacidades:**
   - Si `CapabilityRegistry` tiene un `ObserverEngine` registrado → se intercala el nodo `observe` antes de `reason`.
   - Si `CapabilityRegistry` tiene un `PlannerEngine` registrado → se intercala el nodo `plan` tras `reason`.
   - Si se planifican acciones con `RiskLevel >= HIGH` → el Core enlaza automáticamente `risk_assess` y `human_approval`.
   - Si `CapabilityRegistry` tiene un `VerifierEngine` registrado → se enlaza el nodo `verify` tras `execute`.
   - Si un paso falla y la herramienta es reversible → se activa el nodo `rollback`.

### 5.3 Regla de Resolución de Conflictos en Plugins
- En la versión 1.0 (MVP), los engines de ciclo (`ObserverEngine`, `PlannerEngine`, `VerifierEngine`, `DiagnosticEngine`) son **capacidades exclusivas**.
- Puede haber múltiples plugins activos aportando herramientas simultáneamente (ej: `WeatherTool` de plugin conversacional y `DockerRestartTool` de plugin devops).
- Sin embargo, si dos plugins intentan registrar la misma capacidad exclusiva (por ejemplo, dos `PlannerEngine` distintos), el `CapabilityRegistry` abortará inmediatamente el arranque con un error explícito:
  ```text
  BootConflictError: Engine conflict detected for capability 'planner_engine'.
  Registered by 'plugin_devops_v1', attempted by 'plugin_custom_planner'.
  Aborting startup.
  ```
  **Queda terminantemente prohibida la sobrescritura silenciosa ("último registrado gana").**

---

## 6. Persistencia de Datos

Para el MVP se utiliza **una única instancia y base de datos PostgreSQL** para `jg_agente`:
- **Esquema del Core:** Tablas gestionadas por Alembic con prefijo `core_`:
  - `core_executions`: Registro de ejecuciones, tiempos y estados.
  - `core_checkpoints`: Checkpoints de LangGraph (utilizando `PostgresSaver`).
  - `core_audit_records`: Registros del `SecurityAuditLogger`.
- **Esquema de Plugins:** Tablas gestionadas por cada plugin con prefijo obligatorio de dominio:
  - Ejemplo DevOps: `devops_infra_snapshots`, `devops_circuit_breakers`.
  - Ningún plugin puede modificar ni depender directamente de columnas o tablas `core_*`.
- **Checkpointing de `AgentState`:** El campo `environment_snapshot` en `AgentState` se almacena como `Optional[Dict[str, Any]]` en la base de datos para garantizar resiliencia en la serialización/deserialización JSON de LangGraph. Los plugins aportan helpers para hidratar modelos tipados de Pydantic dentro de sus propios nodos.

---

## 7. Protocolo de Registro y Comunicación con `jg_dashboard`

El ciclo de confianza y aprovisionamiento entre `jg_agente` y `jg_dashboard` sigue un flujo estricto:

```text
[Administrador]
      │ 1. Crea agente en Dashboard UI (introduce nombre)
      ▼
[jg_dashboard]
      │ 2. Genera: agent_id (UUID) + bootstrap_token (TTL 24h, 1 solo uso)
      ▼
[Desarrollador / Ops]
      │ 3. Arranca jg_agente inyectando AGENT_BOOTSTRAP_TOKEN y DASHBOARD_URL
      ▼
[jg_agente (Boot)]
      │ 4. POST /agents/register con bootstrap_token
      ▼
[jg_dashboard]
      │ 5. Valida token, marca consumido, emite permanent_agent_secret
      ▼
[jg_agente]
      │ 6. Almacena permanent_agent_secret en disco/entorno local seguro
      │ 7. Inicia ciclo recurrente de heartbeat (POST /agents/heartbeat)
      ▼
[Reinicios Posteriores]
      │ 8. Arranca directamente autenticándose con permanent_agent_secret (sin bootstrap_token)
```

### Endpoints del Agente (API Interna)
- `POST /executions/trigger`: Inicia una ejecución síncrona o asíncrona del grafo cognitivo *(Requiere HMAC `X-Signature`, `X-Timestamp`, `X-Agent-ID`)*.
- `GET /executions/{thread_id}`: Consulta estado actual, checkpoints e historial *(Requiere HMAC `X-Signature`, `X-Timestamp`, `X-Agent-ID`)*.
- `POST /executions/{thread_id}/approve`: Reanuda un flujo pausado por HITL *(Requiere HMAC `X-Signature`, `X-Timestamp`, `X-Agent-ID`)*.
- `POST /executions/{thread_id}/reject`: Cancela un flujo pausado por HITL *(Requiere HMAC `X-Signature`, `X-Timestamp`, `X-Agent-ID`)*.
- `POST /tools/{tool_name}/execute`: Invocación directa, síncrona y determinista de una herramienta registrada en `CapabilityRegistry` a través de `SecurityGuard.execute_tool` sin intermediación del LLM (`app/api/tools.py`). Normaliza la salida con `normalize_to_json_primitives` (`jg_sdk.mcp.normalizer`) y devuelve HTTP 200 (`ToolExecutionResponse`), HTTP 404 si la herramienta no existe, HTTP 409 Conflict si requiere aprobación HITL (`PolicyDecision.REQUIRE_HUMAN_APPROVAL`), o HTTP 403 Forbidden si es bloqueada por política (`PolicyDecision.DENY`) *(Requiere HMAC `X-Signature`, `X-Timestamp`, `X-Agent-ID`)*.
- `GET /capabilities`: Devuelve catálogo de plugins, tools (incluyendo `input_schema` en formato JSON Schema extraído de `args_schema`), engines y versiones cargadas.
- `GET /health` y `GET /metrics`: Telemetría y estado de salud.

> [!NOTE]
> **Contrato Canónico de Autenticación (`/executions/*` y `/tools/*`):**
> `canonical_string = METHOD\nPATH\nTIMESTAMP\nSHA256(RAW_BODY)`  
> La firma HMAC-SHA256 (`verify_control_plane_auth` en `app/security/auth.py`, delegando en `jg_sdk.security.hmac`) se valida con ventana anti-replay de $\pm 300$ segundos contra el secreto permanente del agente. Cualquier discrepancia responde con HTTP 401 Unauthorized.

---

## 8. Subsistema de Internacionalización y Prompts (i18n)

A partir de la versión 2.39.0 (`jg_agente#80`), el nodo cognitivo `reason` y los subsistemas de prompt engineering están completamente desacoplados y localizados:

- **Catálogo de Plantillas (`app/prompts/templates/<locale>/`):**
  - Idiomas soportados: Español (`es`), Inglés (`en`), Francés (`fr`), Alemán (`de`), Italiano (`it`).
  - Plantillas externalizadas en texto plano:
    * `system.txt`: Instrucción canónica del rol y directivas de comportamiento.
    * `hitl_planning.txt`: Desglose estructurado de planes de acción multi-etapa para aprobación HITL.
    * `hitl_human.txt`: Directiva del operador humano con advertencias de riesgo.
    * `intent_classifier.txt`: Clasificación de intenciones y saludos/despedidas triviales.
    * `guidance.txt`: Realimentación cognitiva ante iteraciones sucesivas (`needs_more_info`).

- **Gestor Centralizado y Diccionarios Localizados (`app/prompts/`):**
  - `PromptManager` (`app/prompts/manager.py`), apoyado en `i18n_constants.py` (constantes léxicas, verbos mutativos, saludos y directivas de longitud) y `cognitive_strings.py` (títulos y descripciones de trazas cognitivas).
  - Jerarquía estricta de resolución de locale:
    ```text
    1. request.locale (parámetro de entrada AgentInput)
           ↓ (si es None o vacío)
    2. plugin.default_locale (metadato del plugin activo)
           ↓ (si es None o vacío)
    3. settings.DEFAULT_LOCALE (variable de entorno DEFAULT_LOCALE)
           ↓ (si es None o vacío)
    4. "es" (fallback canónico de seguridad)
    ```
  - Caching LRU en memoria para lectura ultrarrápida de plantillas sin penalización de I/O en runtime.
  - Directivas de concisión y longitud de respuesta adaptadas a cada idioma.
  - Detección de verbos imperativos mutativos y palabras clave de saludo en los 5 idiomas.
  - Metadatos de auditoría `CognitiveStepRecord` (`title`, `action`, `details={"locale": ...}`) completamente localizados.

---

## 9. Criterios de Éxito del MVP

El desarrollo de `jg_agente` se considerará validado únicamente cuando los dos siguientes casos de uso se ejecuten sobre el mismo Core sin ninguna modificación al código base:

1. **Caso A (Agente Conversacional Puro):**
   - Entrada normalizada (`AgentInput`).
   - Flujo de Grafo: `reason` → `execute` (invoca `WeatherTool`) → `conclude`.
   - Salida normalizada (`AgentOutput`).
   - Sin estado de infraestructura ni evaluación de riesgo HITL.

2. **Caso B (Agente DevOps Autónomo):**
   - Entrada normalizada (`AgentInput`: e.g. "Reiniciar contenedor web caído").
   - Flujo de Grafo: `observe` → `reason` → `plan` → `risk_assess` → `human_approval` (interrupción por riesgo HIGH) → aprobación vía Dashboard → `execute` (`DockerRestartTool`) → `verify` → `conclude`.
   - Manejo de Rollback automático en caso de fallo de verificación.

---

## 10. Decisiones Explícitamente Pospuestas (Fuera de Alcance MVP)

Las siguientes funcionalidades no forman parte del MVP y no deben incluirse en el backlog inicial:
- Memoria conversacional multi-turn avanzada persistente entre distintos canales.
- Mocks y adaptadores de telefonía Asterisk / SIP.
- Orquestación multi-agente, jerarquías y delegación de tareas (`AgentProxy`).
- Streaming por WebSockets o Server-Sent Events (SSE).
- Composición de múltiples `PlannerEngines` o pipelines de engines en paralelo.
- Firma criptográfica y verificación de integridad de paquetes de plugins.
- Autenticación mTLS entre Dashboard y Agentes.
- Soporte multitenant dinámico en una sola instancia de agente.
- Despliegue en clusters de Kubernetes y escalado horizontal automático.
