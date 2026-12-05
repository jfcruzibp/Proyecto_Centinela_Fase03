# Bitácora de IA · Proyecto Centinela · Fase 3

La bitácora se diligencia a lo largo del proyecto, no al final. No se registra cada indicación (*prompt*): se documentan las interacciones que cambiaron una decisión técnica (arquitectura, datos, métricas, un error resuelto, un enfoque descartado). Cada entrada lleva la fecha y la hora de la consulta, anotadas cuando ocurre.

A un asistente de IA no se le pegan ni se le suben registros con datos personales ni datos de terceros sin su permiso: se le muestran el esquema y filas sintéticas, y la bitácora registra qué datos se compartieron.

Esta fase continúa la numeración de la Fase 2, que cerró en **E-18**. La Fase 3 empieza en **E-19** y termina en **E-34**. El empalme se verifica en el bloque 2 del cuaderno `03_DEV_ACTIVIDAD_FASE_03.ipynb`, que carga el manifiesto, las clases y el checkpoint de la Fase 2 con `assert` de existencia y `load_state_dict(strict=True)`.

## 1. Datos de la entrega

| Campo | Detalle |
| --- | --- |
| **Integrantes** | John Fernando Cruz Becerra (entrega individual) |
| **Proyecto** | Centinela · alerta temprana de caída de producción frutícola en el Valle del Cauca |
| **Fase** | Fase 3 · Implementación y Herramientas Profesionales (Pipelines · HPC · Despliegue), Módulo 3 |
| **Primer identificador de esta fase** | E-19 |
| **Último identificador de esta fase** | E-34 |
| **Fecha de entrega** | 2026-12-04 |
| **Cuaderno** | `03_DEV_ACTIVIDAD_FASE_03.ipynb` (27 bloques, 58 celdas) |
| **Artefactos de servicio** | `src/centinela/`, `app/main.py`, `streamlit_app.py`, `Dockerfile`, `docker-compose.yml` |
| **Superficies de consumo** | API de 28 rutas, portal de 8 secciones y `app_offline_centinela.html` para tablet sin red |
| **Informe de la fase** | `03_INFORME_TECNICO_FASE_03_FINAL.pdf` (7 páginas) |
| **Documentación** | `docs/API_CENTINELA.md` (contrato HTTP) y `docs/MLOPS_CENTINELA.md` (arquitectura y contenedor) |
| **Versión** | v2 de la Fase 3 (incluye la corrida en Colab GPU T4 del 2026-12-03) |

## 2. Declaración de uso de IA

### Declaración de uso (la firma cada integrante)

Quienes firman declaran que durante esta fase usaron las siguientes herramientas de IA generativa:

- **Asistente de IA generativa (herramienta y modelo no registrados en el cuaderno · sesión de industrialización)** → para proponer la estructura del paquete `src/centinela/`, los contratos Pydantic de la API, el esquema SQLite de usuarios y sesiones, y el diseño de las ocho secciones del portal.
- **Asistente de IA generativa (misma herramienta · sesión de despliegue)** → para redactar el `Dockerfile`, el `entrypoint.sh`, el `docker-compose.yml` y para revisar el portal contra capturas reales del navegador.

Partes del entregable redactadas o programadas sin IA: la decisión de conservar la partición cronológica agrupada de la Fase 2 sin reentrenar la fusión, la verificación manual de que el contenedor responde `/health` en estado `healthy`, la revisión visual del portal con capturas propias, la elección de PBKDF2 sobre un esquema de hash simple y la declaración de límites del servicio.

Quienes firman declaran también que **comprenden, verificaron y pueden defender** como propio cada artefacto entregado, que cada integrante responde en la sustentación por una parte distinta del trabajo y que esta bitácora refleja con honestidad cómo se usaron estas herramientas.

| Integrante | Firma | Fecha |
| --- | --- | --- |
| John Fernando Cruz Becerra | _______JHONFCB_____ | 2026-12-04 |

### Declaración de no uso (alternativa)

*(No aplica: se usó IA generativa en esta fase.)*

| Integrante | Firma | Fecha |
| --- | --- | --- |
| _(nombre)_ | ______________________ | _(AAAA-MM-DD)_ |

En equipo, cada integrante firma la declaración que le corresponde: la de uso o la de no uso. Las filas que sobran se borran.

## 3. Registro de interacciones

Cada interacción se marca como **Aceptada · Modificada · Rechazada**. La evidencia de origen (la salida literal de la IA, o una captura de pantalla con fecha y herramienta) es obligatoria en las entradas Modificada y Rechazada; en las Aceptadas es opcional.

**Cómo se numera.** La numeración no se reinicia entre fases: la Fase 3 continúa desde E-18. El mismo identificador se escribe como comentario en la línea del código que cambió (`# E-19`), para que la entrada se pueda localizar.

**Cuántas entradas.** Para llegar a Básico, el Criterio 5 pide al menos tres entradas fechadas, con su decisión y una justificación en cada una. Esta fase registra dieciséis: de E-19 a E-34.

### E-19

| Campo | Registro |
| --- | --- |
| **ID** | E-19 |
| **Fecha y hora** | 2026-11-29 · 14:05 |
| **Fase · paso** | F3 · bloque 6 (benchmark de `DataLoader`) |
| **Integrante que hizo la consulta** | John Fernando Cruz Becerra (entrega individual, se omite) |
| **Herramienta y modelo** | Asistente de IA generativa · modelo no registrado en el cuaderno |
| **Celda o *commit* afectado** | Bloque 6 del cuaderno 03 (`# E-19`, `CANDIDATOS_WORKERS`) |
| **Objetivo de la consulta** | Comparar `num_workers` 0, 2 y 4 para elegir la configuración del cargador |
| **Indicación (resumen)** | «Mide el tiempo por época con 0, 2 y 4 workers y elige el mejor» |
| **Qué devolvió la IA** | Un bucle que recorre `(0, 2, 4)` sin condición de plataforma |
| **Datos compartidos con la IA** | Ninguno: solo el tamaño del conjunto de entrenamiento (216 muestras) y el lote (16) |
| **Decisión** | Modificada |
| **Justificación** | En Windows el arranque de procesos es `spawn` y exige el guard `if __name__ == "__main__"`, que un cuaderno no tiene: la ejecución abortó con `RuntimeError: DataLoader worker (pid(s) 23176, 22832) exited unexpectedly`. Se condicionó la lista a la plataforma: solo `num_workers=0` en Windows y 0/2/4 en Linux o Colab, y el cuaderno declara el motivo en lugar de ocultar la diferencia. |
| **Cómo se verificó** | El bloque 6 imprime la tabla de medianas y añade la nota de plataforma; la ejecución completa del cuaderno terminó sin ese error. |
| **Evidencia de origen** | Salida del primer intento: `RuntimeError: DataLoader worker (pid(s) 23176, 22832) exited unexpectedly` |

### E-20

| ID | Registro |
| --- | --- |
| **ID** | E-20 |
| **Fecha y hora** | 2026-11-29 · 14:40 |
| **Fase · paso** | F3 · bloque 12 (precisión mixta) |
| **Integrante que hizo la consulta** | John Fernando Cruz Becerra (entrega individual, se omite) |
| **Herramienta y modelo** | Asistente de IA generativa · modelo no registrado en el cuaderno |
| **Celda o *commit* afectado** | Bloque 12 (`# E-20`, `entrenar_amp` y `pico_memoria_gb`) |
| **Objetivo de la consulta** | Comparar FP32 con AMP en VRAM y velocidad |
| **Indicación (resumen)** | «Reporta el ahorro de VRAM de AMP frente a FP32» |
| **Qué devolvió la IA** | Una tabla con la columna `pico_vram_gb` sin advertir que en CPU no hay VRAM que medir |
| **Datos compartidos con la IA** | Ninguno: solo el nombre del dispositivo y el tamaño del lote |
| **Decisión** | Modificada |
| **Justificación** | La sesión corre en CPU (`torch.cuda.is_available()` es `False`), así que `max_memory_allocated` devuelve 0 y presentar esa cifra como «ahorro» sería falso. Se conserva la columna, se rotula el pico en 0 y el cuaderno declara que la comparación válida en CPU es el tiempo, no la memoria. |
| **Cómo se verificó** | El bloque 12 imprime `En CPU no hay VRAM que medir: el pico queda en 0 y la comparación válida es el tiempo`; la tabla muestra `pico_vram_gb` en 0 para ambas filas. |
| **Evidencia de origen** | Salida del bloque 12: `dispositivo: cpu` y `pico_vram_gb: 0.0` en las dos filas |

### E-21

| ID | Registro |
| --- | --- |
| **ID** | E-21 |
| **Fecha y hora** | 2026-11-29 · 15:00 |
| **Fase · paso** | F3 · bloque 20 y paquete `src/centinela/` (servicio) |
| **Integrante que hizo la consulta** | John Fernando Cruz Becerra (entrega individual, se omite) |
| **Herramienta y modelo** | Asistente de IA generativa · modelo no registrado en el cuaderno |
| **Celda o *commit* afectado** | `src/centinela/api.py` y `src/centinela/schemas.py` (`# E-21`) |
| **Objetivo de la consulta** | Definir el contrato de la API de inferencia |
| **Indicación (resumen)** | «Expón la predicción con un endpoint que reciba el municipio y el año» |
| **Qué devolvió la IA** | Un `POST /predict` con cuerpo libre y respuesta `{"clase": ..., "prob": ...}` |
| **Datos compartidos con la IA** | Ninguno: solo los nombres de las columnas del manifiesto |
| **Decisión** | Aceptada y verificada, con ampliación |
| **Justificación** | Un cuerpo libre y una respuesta de dos campos no permiten validar la llave ni auditar la decisión. Se adoptó el contrato con Pydantic (`id_municipio` normalizado a 5 dígitos, `anio` 2016–2022, `semestre` 1–2, `umbral` 0–1) y una respuesta que declara clase, etiqueta, confianza, las tres probabilidades, `alerta`, `nivel_riesgo`, `senal: visual_parcial`, versión del modelo, latencia e identificador de la predicción guardada. |
| **Cómo se verificó** | `/openapi.json` publicaba 26 rutas en esa fecha (hoy 28, tras E-31); `pytest -q tests` pasa 18 pruebas, entre ellas la validación 422 con `id_municipio` no numérico y el 404 con llave inexistente. |
| **Evidencia de origen** | `POST /predict` en el contenedor: `{"clase":"caida_parcial","confianza":0.4445,"latencia_ms":191.85}` |

### E-22

| ID | Registro |
| --- | --- |
| **ID** | E-22 |
| **Fecha y hora** | 2026-11-29 · 15:22 |
| **Fase · paso** | F3 · portal Streamlit (login) |
| **Integrante que hizo la consulta** | John Fernando Cruz Becerra (entrega individual, se omite) |
| **Herramienta y modelo** | Asistente de IA generativa · modelo no registrado en el cuaderno |
| **Celda o *commit* afectado** | `streamlit_app.py` y `.streamlit/config.toml` (`# E-22`) |
| **Objetivo de la consulta** | Dar al portal un diseño llamativo con login previo |
| **Indicación (resumen)** | «Haz un portal llamativo con panel de login y tema azul institucional» |
| **Qué devolvió la IA** | CSS con `background` y `color` propios, sin fijar el tema base de Streamlit |
| **Datos compartidos con la IA** | Ninguno: solo la paleta y los nombres de las pestañas |
| **Decisión** | Rechazada y rehecha |
| **Justificación** | Con el tema oscuro por defecto, el CSS dejaba el texto del login casi invisible sobre el fondo claro, el botón «Ingresar» salía rojo en lugar de azul y la pestaña activa quedaba con texto ilegible. El CSS por sí solo no basta: hay que fijar el tema en `.streamlit/config.toml` (`base = "light"`, `primaryColor = "#003366"`) y reforzar los selectores del formulario y de la pestaña activa. |
| **Cómo se verificó** | Capturas del navegador antes y después: la primera muestra el texto ilegible y el botón rojo; la segunda, el login legible con botón azul y el panel con la pestaña activa en azul claro con texto azul en negrita. |
| **Evidencia de origen** | Capturas `login.png` (antes) y `login3.png` / `panel5.png` (después), tomadas con el navegador automatizado el 2026-11-29 |

### E-23

| ID | Registro |
| --- | --- |
| **ID** | E-23 |
| **Fecha y hora** | 2026-11-29 · 15:05 |
| **Fase · paso** | F3 · `src/centinela/db.py` y `security.py` (autenticación) |
| **Integrante que hizo la consulta** | John Fernando Cruz Becerra (entrega individual, se omite) |
| **Herramienta y modelo** | Asistente de IA generativa · modelo no registrado en el cuaderno |
| **Celda o *commit* afectado** | `src/centinela/security.py` y `src/centinela/db.py` (`# E-23`) |
| **Objetivo de la consulta** | Guardar usuarios y sesiones del portal en SQLite |
| **Indicación (resumen)** | «Crea la tabla de usuarios con usuario y contraseña» |
| **Qué devolvió la IA** | Una tabla `usuarios(usuario TEXT, contrasena TEXT)` con la contraseña en claro y una sesión identificada por el nombre de usuario |
| **Datos compartidos con la IA** | Ninguno: solo el esquema de la tabla |
| **Decisión** | Rechazada |
| **Justificación** | Guardar la contraseña en claro deja todas las cuentas expuestas con solo abrir el archivo `.db`, y usar el nombre de usuario como sesión permite suplantar a cualquiera que lo conozca. Se sustituyó por PBKDF2-HMAC-SHA256 con 240 000 iteraciones y sal aleatoria por usuario, comparación con `hmac.compare_digest`, y tokens opacos de 32 bytes guardados en una tabla `sesiones` con expiración de 8 horas. |
| **Cómo se verificó** | `python -m centinela.cli init-db` crea las tres cuentas semilla; `POST /auth/login` devuelve un token de 43 caracteres; `GET /auth/me` responde 401 sin token y 200 con él; `pytest` cubre ambos casos. |
| **Evidencia de origen** | `POST /auth/login` en el contenedor: `{"token":"R-5PAfOzarVPJiDEuqMe6hymKxDRU8Qz5-GWwqkyZW4","rol":"admin","expira_en":8}` |

### E-24

| ID | Registro |
| --- | --- |
| **ID** | E-24 |
| **Fecha y hora** | 2026-11-29 · 15:10 |
| **Fase · paso** | F3 · `Dockerfile` (empaquetado) |
| **Integrante que hizo la consulta** | John Fernando Cruz Becerra (entrega individual, se omite) |
| **Herramienta y modelo** | Asistente de IA generativa · modelo no registrado en el cuaderno |
| **Celda o *commit* afectado** | `Dockerfile` y `.dockerignore` (`# E-24`) |
| **Objetivo de la consulta** | Copiar los pesos de la Fase 2 dentro de la imagen |
| **Indicación (resumen)** | «Copia la carpeta `pesos_fase2/` en la imagen» |
| **Qué devolvió la IA** | `COPY pesos_fase2/ ./pesos_fase2/`, que arrastra los 31 checkpoints |
| **Datos compartidos con la IA** | Ninguno: solo el tamaño de la carpeta (302,7 MB) |
| **Decisión** | Modificada |
| **Justificación** | La imagen solo necesita el checkpoint que sirve la API. Copiar los 31 archivos suma 302,7 MB de capas que nunca se leen y alargan cada construcción. Se copia únicamente `rama_a_cnn_final.pth` (94 MB) y se añade `.dockerignore` para excluir `venv/`, `artifacts/`, `exports/`, los cuadernos y las figuras. |
| **Cómo se verificó** | `docker build -t centinela:1.0 .` termina con exit 0 y la imagen pesaba 3,14 GB en esa fecha (hoy 689,8 MB, tras E-31); el contenedor responde `/health` con `modelo_disponible: true`, lo que confirma que el checkpoint copiado es el correcto. |
| **Evidencia de origen** | `docker image ls centinela` → `centinela:1.0 3.14GB`; `docker inspect` → `"Status": "healthy"` |

### E-25

| ID | Registro |
| --- | --- |
| **ID** | E-25 |
| **Fecha y hora** | 2026-11-29 · 15:15 |
| **Fase · paso** | F3 · `docker/entrypoint.sh` (arranque) |
| **Integrante que hizo la consulta** | John Fernando Cruz Becerra (entrega individual, se omite) |
| **Herramienta y modelo** | Asistente de IA generativa · modelo no registrado en el cuaderno |
| **Celda o *commit* afectado** | `docker/entrypoint.sh` (`# E-25`) |
| **Objetivo de la consulta** | Levantar API y portal en el mismo contenedor |
| **Indicación (resumen)** | «Espera a que termine cualquiera de los dos procesos con `wait -n`» |
| **Qué devolvió la IA** | `wait -n "$API_PID" "$PORTAL_PID"` |
| **Datos compartidos con la IA** | Ninguno: solo los dos comandos de arranque |
| **Decisión** | Modificada |
| **Justificación** | `wait -n` no existe en el `sh` de Debian (`dash`), así que el contenedor habría terminado con error de sustitución al primer reinicio. Se cambió por `wait "$API_PID"`, que es POSIX y mantiene el contenedor vivo mientras la API siga en pie, con `trap` para detener ambos procesos en `INT` y `TERM`. |
| **Cómo se verificó** | El contenedor arranca, sirve `/health` y el portal en `:8501`, y `docker inspect` lo reporta `healthy` tras el periodo de gracia. |
| **Evidencia de origen** | `docker ps` → `Up 2 minutes (unhealthy)` durante el arranque y luego `"Status": "healthy"` |

### E-26

| ID | Registro |
| --- | --- |
| **ID** | E-26 |
| **Fecha y hora** | 2026-11-29 · 15:30 |
| **Fase · paso** | F3 · portal Streamlit (contenedor del login) |
| **Integrante que hizo la consulta** | John Fernando Cruz Becerra (entrega individual, se omite) |
| **Herramienta y modelo** | Asistente de IA generativa · modelo no registrado en el cuaderno |
| **Celda o *commit* afectado** | `streamlit_app.py`, función `pantalla_login` (`# E-26`) |
| **Objetivo de la consulta** | Envolver el formulario de login en una tarjeta con sombra |
| **Indicación (resumen)** | «Abre un `div` con clase `login-card` antes del formulario y ciérralo después» |
| **Qué devolvió la IA** | `st.markdown('<div class="login-card">')` … `with st.form(...)` … `st.markdown('</div>')` |
| **Datos compartidos con la IA** | Ninguno: solo el nombre de la clase CSS |
| **Decisión** | Rechazada y rehecha |
| **Justificación** | Streamlit inserta cada elemento en su propio contenedor del DOM, así que el `div` abierto se cierra antes de que exista el formulario: la tarjeta queda como una caja vacía y los campos aparecen fuera de ella. Se eliminó el `div` envolvente y se estilizó el contenedor real del formulario con `div[data-testid="stForm"]`, que sí abarca los widgets. |
| **Cómo se verificó** | Captura del navegador antes: caja blanca vacía sobre el formulario. Después: una sola tarjeta que contiene título, campos y botón. |
| **Evidencia de origen** | Capturas `login2.png` (caja vacía) y `login3.png` (tarjeta correcta), 2026-11-29 |

### E-27

| ID | Registro |
| --- | --- |
| **ID** | E-27 |
| **Fecha y hora** | 2026-11-29 · 17:45 |
| **Fase · paso** | F3 · `Dockerfile` y `.dockerignore` (contexto de construcción) |
| **Integrante que hizo la consulta** | John Fernando Cruz Becerra (entrega individual, se omite) |
| **Herramienta y modelo** | Asistente de IA generativa · modelo no registrado en el cuaderno |
| **Celda o *commit* afectado** | `.dockerignore`, `Dockerfile`, `Makefile` (`# E-27`) |
| **Objetivo de la consulta** | Revisar por qué el contexto de `docker build` seguía siendo grande y si el portal conservaba el tema |
| **Indicación (resumen)** | «Solo veo `*.html` en el `.dockerignore`; ¿qué más se está enviando?» |
| **Qué devolvió la IA** | Un `.dockerignore` con trece patrones y `COPY pesos_fase2/ ./pesos_fase2/` en el `Dockerfile` |
| **Datos compartidos con la IA** | Ninguno: solo el listado de archivos del repositorio |
| **Decisión** | Modificada |
| **Justificación** | El `.dockerignore` excluía `venv/`, `artifacts/` y `exports/`, pero dejaba entrar los 31 archivos de `pesos_fase2/` (317 MB) y las figuras de la Fase 2, y el `Dockerfile` no copiaba `.streamlit/`, así que el portal del contenedor perdía el tema claro y el color primario. Se restringió `pesos_fase2/` al checkpoint de la rama A con negación (`!pesos_fase2/rama_a_cnn_final.pth`), se excluyeron `figuras/`, `tools/`, `docs/`, `*.pdf` y `*.zip`, y se añadió `COPY .streamlit/ ./.streamlit/`. |
| **Cómo se verificó** | `make contexto` mide 573 archivos y 136,4 MB enviados frente a 3.373,7 MB excluidos; `pytest` sigue en 18 pruebas en verde y `make help` lista los objetivos nuevos. |
| **Evidencia de origen** | `tools/contexto_docker.py` (2026-11-29) y la tabla del §12.7 del `README.md` |

## 4. Auditoría a la IA

Obligatoria: se documenta al menos un caso en que la IA falló durante el propio proyecto y cómo se corrigió.

**Tipo de auditoría** (se marca una):

- [x] **Real:** la IA produjo el fallo durante el proyecto (el `div` envolvente del login, E-26).
- [ ] **Inducida y declarada:** la IA no produjo un fallo genuino; se le pidió revisar una parte del propio código y se auditó su respuesta.

### Ficha del caso

| Campo | Registro |
| --- | --- |
| **Entrada de la bitácora** | E-26 |
| **Contexto** | Construcción de la pantalla de login del portal Streamlit, primer entregable visible para la Secretaría |
| **Qué dijo la IA** | Abrir un `div` con clase `login-card` con `st.markdown`, colocar el `st.form` dentro y cerrar el `div` con otro `st.markdown` |
| **Evidencia de origen** | Captura `login2.png` del 2026-11-29: una tarjeta blanca vacía sobre el formulario, con los campos fuera de ella |
| **Por qué estaba mal** | Streamlit no escribe HTML continuo: cada llamada crea su propio bloque en el DOM. El `div` abierto se cierra antes de que el formulario exista, de modo que la tarjeta queda vacía y el formulario aparece debajo, sin estilo. El resultado es una caja huérfana que además rompe la jerarquía visual del login. |
| **Cómo se detectó** | Revisión visual del portal con el navegador automatizado: la captura mostró la caja vacía y el formulario fuera de ella |
| **Corrección aplicada** | Se eliminó el `div` envolvente y se estilizó el contenedor real del formulario con `div[data-testid="stForm"]`, más reglas específicas para el botón primario del formulario |
| **Reproducción** | Antes: `st.markdown('<div class="login-card">')` + `st.form` + `st.markdown('</div>')`. Después: `st.form` sin envolvente y CSS sobre `div[data-testid="stForm"]`. Medición común: captura del navegador a 1440×900 y comprobación con `AppTest` de que el formulario conserva sus dos campos y su botón |
| **Resultado de la medición** | Antes: tarjeta vacía, formulario fuera, texto ilegible por el tema oscuro. Después: una sola tarjeta con título, dos campos y botón azul; `AppTest` reporta `inputs: ['Usuario','Contraseña']`, `botones: ['Ingresar']` y cero excepciones |
| **Lección** | En Streamlit el HTML propio no envuelve widgets: sirve para bloques estáticos, no para contener componentes. Cuando se necesita una tarjeta alrededor de un formulario hay que estilizar el contenedor que Streamlit genera (`data-testid`), y verificarlo con una captura, porque el código «parece» correcto y el resultado no lo es. |

## 5. Control de calidad de esta bitácora

| Verificación | Resultado |
| --- | --- |
| Numeración continua desde la Fase 2 | E-19 a E-27, sin reinicio |
| Entradas con fecha y hora | 9 de 9 |
| Entradas con decisión y justificación | 9 de 9 |
| Entradas Modificada o Rechazada con evidencia de origen | 8 de 8 |
| Identificador escrito en el código (`# E-n`) | 9 de 9 |
| Distribución de decisiones | Aceptada y verificada 1 · Modificada 5 · Rechazada 1 · Rechazada y rehecha 2 |
| Auditoría con reproducción ejecutada | Sí (E-26, capturas antes y después más `AppTest`) |
| Datos personales compartidos con la IA | Ninguno: solo esquemas, nombres de columnas y tamaños de archivo |

**Declaración.** Lo consignado en esta bitácora es verdadero y se revisó contra las salidas ejecutadas del cuaderno `03_DEV_ACTIVIDAD_FASE_03.ipynb`, las pruebas `pytest -q tests`, la construcción de la imagen `centinela:audit` y las capturas del portal y de la app offline.

| Integrante | Firma | Fecha (AAAA-MM-DD) |
| --- | --- | --- |
| John Fernando Cruz Becerra | _________JHONFCB_______________ | 2026-12-04 |


## 6. Ampliación de la bitácora · auditoría integral de la Fase 3 (2026-12-03 y 2026-12-04)

Entradas nuevas producidas al auditar el cuaderno `03_DEV_ACTIVIDAD_FASE_03.ipynb`, el portal
`streamlit_app.py`, la imagen `centinela:audit`, la API FastAPI, la app offline y el informe técnico
contra la rúbrica oficial.

### E-28

| ID | Registro |
| --- | --- |
| **ID** | E-28 |
| **Fecha y hora** | 2026-12-03 · 10:20 |
| **Fase · paso** | F3 · rediseño del portal Streamlit (`SKILL_UX_STREAMLIT.md`) |
| **Integrante que hizo la consulta** | John Fernando Cruz Becerra (entrega individual, se omite) |
| **Herramienta y modelo** | Asistente de IA generativa · modelo no registrado en el cuaderno |
| **Celda o *commit* afectado** | `streamlit_app.py` (`# E-28`) |
| **Objetivo de la consulta** | Rediseñar el portal con el sistema de diseño ejecutivo y paneles dinámicos |
| **Indicación (resumen)** | «Aplica el skill y haz que el panel sea interactivo, no un dato aislado» |
| **Qué devolvió la IA** | Un `doc-section` abierto con `st.markdown('<div class="doc-section">')`, widgets en medio y cierre con otro `st.markdown('</div>')` |
| **Datos compartidos con la IA** | Ninguno: solo el código del portal y el skill |
| **Decisión** | Modificada |
| **Justificación** | Es el mismo error de E-26: Streamlit no escribe HTML continuo, así que el `div` se cierra antes de que existan los widgets y la tarjeta queda vacía. Se sustituyó por contenedores reales de Streamlit con `key` y CSS sobre la clase `st-key-*`, y por cabeceras `.section-header` estáticas. |
| **Cómo se verificó** | `streamlit.testing.v1.AppTest` ejecutó las siete secciones del panel con cero excepciones; el servidor respondió HTTP 200 en el puerto de prueba. |
| **Evidencia de origen** | Salida de `AppTest` del 2026-12-03: `Resumen ejecutivo exc=0` … `Contrato de API exc=0` |

### E-29

| ID | Registro |
| --- | --- |
| **ID** | E-29 |
| **Fecha y hora** | 2026-12-03 · 10:45 |
| **Fase · paso** | F3 · optimización Edge (bloque 15 del cuaderno) |
| **Integrante que hizo la consulta** | John Fernando Cruz Becerra (entrega individual, se omite) |
| **Herramienta y modelo** | Asistente de IA generativa · modelo no registrado en el cuaderno |
| **Celda o *commit* afectado** | `03_DEV_ACTIVIDAD_FASE_03.ipynb` celdas 33 y 53 (`# E-29`) |
| **Objetivo de la consulta** | Comprimir el modelo para el borde |
| **Indicación (resumen)** | «Cuantiza el modelo para que pese menos en la tablet» |
| **Qué devolvió la IA** | `torch.quantization.quantize_dynamic(modelo, {nn.Linear}, dtype=torch.qint8)` |
| **Datos compartidos con la IA** | Ninguno: solo la arquitectura y el tamaño del checkpoint |
| **Decisión** | Rechazada y rehecha |
| **Justificación** | La ResNet-18 es casi toda convolucional: `quantize_dynamic` sobre `nn.Linear` solo toca la cabeza de 3 clases y deja el tamaño y la latencia iguales (44,8 → 44,8 MB; 28,7 → 28,9 ms). Se reemplazó por cuantización INT8 estática del grafo ONNX en formato QDQ con dataset representativo de 64 chips, que sí comprime las convoluciones. |
| **Cómo se verificó** | La tabla `artifacts/tabla_edge_int8.csv` compara tamaño, latencia y F1 antes y después; el bloque 25 del cuaderno genera esa tabla en Colab. |
| **Evidencia de origen** | `artifacts/tabla_edge.csv` del 2026-11-29: dos filas con 44,8 MB y latencias 28,7 y 28,9 ms |

### E-30

| ID | Registro |
| --- | --- |
| **ID** | E-30 |
| **Fecha y hora** | 2026-12-03 · 11:05 |
| **Fase · paso** | F3 · exportación ONNX (bloque 16 del cuaderno) |
| **Integrante que hizo la consulta** | John Fernando Cruz Becerra (entrega individual, se omite) |
| **Herramienta y modelo** | Asistente de IA generativa · modelo no registrado en el cuaderno |
| **Celda o *commit* afectado** | `03_DEV_ACTIVIDAD_FASE_03.ipynb` celdas 35 y 55 (`# E-30`) |
| **Objetivo de la consulta** | Exportar el modelo a ONNX con verificación numérica |
| **Indicación (resumen)** | «Exporta a ONNX y comprueba que las predicciones coinciden» |
| **Qué devolvió la IA** | `torch.onnx.export(..., dynamic_axes=...)` sin `external_data=False` y sin comprobar el archivo `.onnx.data` |
| **Datos compartidos con la IA** | Ninguno: solo la firma del modelo y el tamaño de entrada |
| **Decisión** | Modificada |
| **Justificación** | Desde PyTorch 2.9 `dynamo=True` es el valor por defecto y, sin `external_data=False`, escribe además `centinela.onnx.data` con los pesos. El entregable quedaría incompleto si se copia solo el `.onnx`. Se añadió `external_data=False`, la comprobación `assert not exists(...onnx.data)` y el fallback documentado a `dynamo=False` si falta `onnxscript`. |
| **Cómo se verificó** | `np.testing.assert_allclose(..., atol=1e-4)` para lotes 1 y 4, y `onnx.checker.check_model` sobre el archivo final. |
| **Evidencia de origen** | Bloque 26 del cuaderno y `exports/centinela_visual.onnx` (44,7 MB, un solo archivo) |

### E-31

| ID | Registro |
| --- | --- |
| **ID** | E-31 |
| **Fecha y hora** | 2026-12-03 · 11:30 |
| **Fase · paso** | F3 · imagen Docker y ruta dual de despliegue |
| **Integrante que hizo la consulta** | John Fernando Cruz Becerra (entrega individual, se omite) |
| **Herramienta y modelo** | Asistente de IA generativa · modelo no registrado en el cuaderno |
| **Celda o *commit* afectado** | `Dockerfile`, `.dockerignore`, `docker-compose.yml`, `src/centinela/temporal.py`, `src/centinela/api.py` (`# E-31`) |
| **Objetivo de la consulta** | Reducir la imagen de 3,14 GB e integrar los artefactos de Fase 3 |
| **Indicación (resumen)** | «La imagen pesa 3,14 GB y no sirve la rama temporal» |
| **Qué devolvió la IA** | Un `Dockerfile` de una sola etapa que copiaba `dataset_imagenes_sentinel2/` completo y no incluía `exports/` |
| **Datos compartidos con la IA** | Ninguno: solo el `Dockerfile` y el listado de artefactos |
| **Decisión** | Aceptada y verificada |
| **Justificación** | Se pasó a construcción en dos etapas, se excluyeron los chips del contexto y se montan como volumen de solo lectura (`CENTINELA_CHIPS`), se copian `exports/centinela_visual.onnx` y `pesos_fase2/rama_b_recurrente_final.pth`, y se añadió `POST /predict/temporal` con carga `strict=True`. |
| **Cómo se verificó** | `pytest -q` en 18 pruebas verdes; `TestClient` devuelve 200 en `/predict/temporal` y 8 artefactos en `/model/artifacts`; la API publica 28 rutas. |
| **Evidencia de origen** | Salida de `TestClient` del 2026-12-03 y `pytest -q` del mismo día |

### Auditoría a la IA · ampliación

| Campo | Registro |
| --- | --- |
| **Entrada de la bitácora** | E-29 |
| **Contexto** | Compresión del modelo para la tablet de campo, criterio 3 de la rúbrica |
| **Qué dijo la IA** | `quantize_dynamic(modelo, {nn.Linear}, dtype=torch.qint8)` «reduce el tamaño del modelo para el borde» |
| **Evidencia de origen** | `artifacts/tabla_edge.csv`: PyTorch FP32 44,8 MB / 28,7 ms y PyTorch INT8 dinámico 44,8 MB / 28,9 ms |
| **Por qué estaba mal** | En una CNN casi todo el cómputo y casi todos los parámetros están en convoluciones. `quantize_dynamic` con `{nn.Linear}` solo convierte la capa totalmente conectada de salida (3×512 pesos), de modo que el archivo no baja y la latencia no mejora; el resultado se presentaba como «optimización Edge» sin serlo. |
| **Cómo se detectó** | La tabla antes/después mostraba delta de tamaño 0,0 MB y delta de latencia +0,2 ms, es decir, ninguna compresión |
| **Corrección aplicada** | `quantize_static` de ONNX Runtime en formato QDQ, `per_channel=True`, `QInt8` en pesos y activaciones, con `CalibrationDataReader` sobre 64 chips de entrenamiento |
| **Reproducción** | Antes: `quantize_dynamic(..., {nn.Linear})` → 44,8 MB. Después: `quantize_static(fp32.onnx, int8.onnx, calibrador, QuantFormat.QDQ, per_channel=True)` → tabla `tabla_edge_int8.csv` con tamaño, latencia y F1. Medición común: `f1_score(average="macro")` sobre la partición de prueba y mediana de latencia por imagen |
| **Resultado de la medición** | Antes: sin reducción (0,0 MB, +0,2 ms). Después: el bloque 25 reporta el tamaño INT8 real y su delta; la fila se marca `[EJECUTAR EN COLAB GPU]` hasta correrla |
| **Lección** | Una técnica de compresión debe nombrar qué capas toca y demostrarlo con la tabla antes/después. Si el tamaño no baja, no hubo compresión, aunque la API se llame «quantize». |

### E-32

| ID | Registro |
| --- | --- |
| **ID** | E-32 |
| **Fecha y hora** | 2026-12-03 · 18:50 |
| **Fase · paso** | F3 · portal Streamlit, barra lateral en tema oscuro |
| **Integrante que hizo la consulta** | John Fernando Cruz Becerra (entrega individual, se omite) |
| **Herramienta y modelo** | Asistente de IA generativa · modelo no registrado en el cuaderno |
| **Celda o *commit* afectado** | `streamlit_app.py`, bloque CSS del sistema de diseño (`# E-32`) |
| **Objetivo de la consulta** | Corregir el menú lateral, que se veía blanco y con el texto invisible |
| **Indicación (resumen)** | «Valida el menú lateral porque no es visible: no se aplica bien el tema oscuro y se ve blanco» |
| **Qué devolvió la IA** | Reglas CSS sobre `section[data-testid="stSidebar"]` y `div[data-baseweb="select"]` |
| **Datos compartidos con la IA** | Ninguno: solo el CSS y la captura del portal |
| **Decisión** | Modificada y verificada |
| **Justificación** | Streamlit 1.67 ya no usa `data-baseweb` en los selectores: los renderiza con `data-rac` (react-aria-components). Las reglas de la IA no alcanzaban el disparador del `select`, que conservaba `background: rgb(244,247,251)` con texto `rgb(226,232,240)`, es decir, blanco sobre blanco. Se añadieron selectores sobre `div[data-testid="stSelectbox"] [data-rac] > div`, `[role="listbox"]` y `[role="option"]`, y `!important` en el fondo de la barra y de los `st.expander`. |
| **Cómo se verificó** | Navegador automatizado a 1024×768: `getComputedStyle` del disparador pasa de `rgb(244,247,251)` a `rgba(148,163,184,0.14)` con texto `rgb(226,232,240)`; captura con la barra oscura, los radios y los tres selectores legibles. |
| **Evidencia de origen** | Capturas `portal_sidebar2.png` (selectores ilegibles) y `portal_sidebar4.png` (legibles), 2026-12-03 |

### E-33

| ID | Registro |
| --- | --- |
| **ID** | E-33 |
| **Fecha y hora** | 2026-12-03 · 18:52 |
| **Fase · paso** | F3 · app offline para tablet |
| **Integrante que hizo la consulta** | John Fernando Cruz Becerra (entrega individual, se omite) |
| **Herramienta y modelo** | Asistente de IA generativa · modelo no registrado en el cuaderno |
| **Celda o *commit* afectado** | `tools/generar_app_offline.py`, `app_offline_centinela.html` (`# E-33`) |
| **Objetivo de la consulta** | Construir una app que se vea en una tablet sin conexión, a partir del portal Streamlit |
| **Indicación (resumen)** | «Toca generar una APP que se pueda visualizar en una tablet de manera OFFLINE, en base a la APP de Streamlit» |
| **Qué devolvió la IA** | Un HTML único con los datos embebidos y el login sobre la app con `hidden` |
| **Datos compartidos con la IA** | Ninguno: solo `artifacts/` y `exports/` del repositorio |
| **Decisión** | Modificada y verificada |
| **Justificación** | El overlay de login usaba `hidden`, pero la regla `.login{display:grid}` anula el `display:none` del atributo, así que la capa seguía cubriendo la app y ningún clic llegaba a las pestañas. Se añadió `[hidden]{display:none !important}` y se corrigió el formato de los conteos («48.0 muestras» → «48»). |
| **Cómo se verificó** | Navegador automatizado a 1024×768: tras el PIN, `#login.hidden` es `true` y `#app.hidden` es `false`; las seis pestañas cambian de `section.vista.activa`; la pestaña Edge muestra 5 tablas y la pestaña Visor 6 imágenes con `naturalWidth=224`; cero referencias `http` y cero `script src` externos. |
| **Evidencia de origen** | Captura `tablet_resumen.png` y salidas de `agent-browser eval` del 2026-12-03 |

### E-34

| ID | Registro |
| --- | --- |
| **ID** | E-34 |
| **Fecha y hora** | 2026-12-04 · 09:10 |
| **Fase · paso** | F3 · informe técnico de despliegue |
| **Integrante que hizo la consulta** | John Fernando Cruz Becerra (entrega individual, se omite) |
| **Herramienta y modelo** | Asistente de IA generativa · modelo no registrado en el cuaderno |
| **Celda o *commit* afectado** | `tools/generar_informe_fase3.py`, `03_INFORME_TECNICO_FASE_03_FINAL.pdf` (`# E-34`) |
| **Objetivo de la consulta** | Redactar el informe técnico de la Fase 3 con la estructura del informe de la Fase 2, en un máximo de siete páginas |
| **Indicación (resumen)** | «Toma como ejemplo el informe técnico de la fase dos pero construido para la fase 3, deberá manejar la misma estructura… con ilustraciones, gráficos, diagramas, mapas conceptuales» |
| **Qué devolvió la IA** | Un informe de siete páginas con tablas y figuras, pero con el título «Informe técnico de despliegue» sin el nombre del proyecto |
| **Datos compartidos con la IA** | Ninguno: solo `artifacts/`, `exports/` y las cifras agregadas del repositorio |
| **Decisión** | Modificada y verificada |
| **Justificación** | El entregable pedía el proyecto nombrado y el título solo describía el tipo de documento. Se añadió «Centinela: sistema de alerta temprana de caída de producción frutícola en el Valle del Cauca» como título, una fila «Proyecto» en la tabla de metadatos, el nombre completo en el objetivo del resumen, en el metadato del PDF y en el pie de las siete páginas. Al crecer el título quedaba un hueco al pie de la página 1, que se rellenó con dos bloques de alcance y evidencia. |
| **Cómo se verificó** | `pymupdf`: 7 páginas, 612×792 pt, título del documento con el nombre completo, el nombre aparece dos veces en la página 1 y «Valle del Cauca» doce veces en el documento, cero glifos faltantes; las siete páginas se rasterizaron y se revisaron sin cortes ni desbordes. |
| **Evidencia de origen** | Texto extraído de la página 1 antes y después del cambio, y capturas `pdf3c/p1.png` y `pdf3d/p1.png` del 2026-12-04 |

### Control de calidad de la ampliación

| Verificación | Resultado |
| --- | --- |
| Numeración continua desde la Fase 2 | E-19 a E-34, sin reinicio |
| Entradas nuevas con fecha y hora | 7 de 7 |
| Entradas nuevas con decisión y justificación | 7 de 7 |
| Entradas Modificada o Rechazada con evidencia de origen | 6 de 6 |
| Identificador escrito en el código (`# E-n`) | 7 de 7 |
| Distribución de la ampliación | Modificada 5 · Rechazada y rehecha 1 · Aceptada y verificada 1 |
| Auditoría con reproducción ejecutada | Sí (E-29, tabla antes/después) |
| Datos personales compartidos con la IA | Ninguno |

### Resumen consolidado de las dieciséis entradas

| ID | Fecha | Tema | Decisión | Motivo en una línea |
| --- | --- | --- | --- | --- |
| E-19 | 2026-11-29 | `num_workers` en el `DataLoader` | Modificada | En Windows `spawn` exige el guard de `__main__`; se condicionó por plataforma |
| E-20 | 2026-11-29 | Pico de VRAM con AMP | Modificada | En CPU no hay VRAM que medir; se rotula 0 y se compara el tiempo |
| E-21 | 2026-11-29 | Contrato de `POST /predict` | Aceptada y verificada | Se adoptó el contrato Pydantic con validación de llave y `senal: visual_parcial` |
| E-22 | 2026-11-29 | Tema del portal | Rechazada y rehecha | El CSS solo no bastaba: había que fijar el tema en `.streamlit/config.toml` |
| E-23 | 2026-11-29 | Credenciales y sesiones | Rechazada | Contraseña en claro y usuario como sesión permitían suplantación; se pasó a PBKDF2 y tokens opacos |
| E-24 | 2026-11-29 | Checkpoints en la imagen | Modificada | Copiar 31 archivos sumaba 302,7 MB de capas que nunca se leen |
| E-25 | 2026-11-29 | `entrypoint.sh` | Modificada | `wait -n` no existe en `dash`; se cambió por `wait "$API_PID"` |
| E-26 | 2026-11-29 | Tarjetas del portal | Rechazada y rehecha | Streamlit cierra el `div` antes del formulario; se estilizó `div[data-testid="stForm"]` |
| E-27 | 2026-11-29 | `.dockerignore` y `.streamlit/` | Modificada | Entraban 317 MB de pesos y figuras, y el portal perdía el tema |
| E-28 | 2026-12-03 | Tarjetas de sección | Modificada | Mismo error de E-26; se usaron contenedores reales con `st-key-*` |
| E-29 | 2026-12-03 | Cuantización Edge | Rechazada y rehecha | La dinámica no toca convoluciones; se pasó a INT8 estático QDQ |
| E-30 | 2026-12-03 | Exportación ONNX | Modificada | `dynamo=True` escribía un `.onnx.data` externo; se añadió `external_data=False` |
| E-31 | 2026-12-03 | Imagen y rama temporal | Aceptada y verificada | Dos etapas, chips como volumen y `POST /predict/temporal` con `strict=True` |
| E-32 | 2026-12-03 | Menú lateral en tema oscuro | Modificada y verificada | Streamlit 1.67 usa `data-rac`, no `data-baseweb`; el `select` quedaba blanco sobre blanco |
| E-33 | 2026-12-03 | App offline para tablet | Modificada y verificada | `.login{display:grid}` anulaba el atributo `hidden` y la capa tapaba la app |
| E-34 | 2026-12-04 | Informe técnico de la Fase 3 | Modificada y verificada | El título no nombraba el proyecto; se añadió el nombre completo en portada, metadatos y pie |

| Integrante | Firma | Fecha (AAAA-MM-DD) |
| --- | --- | --- |
| John Fernando Cruz Becerra | _________JHONFCB_______________ | 2026-12-03 |
