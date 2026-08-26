# Guion de la defensa — TFM

**Simulación realista de adversarios como herramienta formativa para DFIR y Blue Team**

Guion diapositiva a diapositiva. Para cada una: contenido en pantalla (bullets), qué decir en voz alta (guion) y elemento visual. El tribunal ya ha leído la memoria: el guion evita reexplicar teoría y se centra en decisiones, resultados y valor añadido.

Compilación de la presentación:

```
cd presentacion
latexmk -pdf presentacion.tex     # o: pdflatex presentacion.tex (x2)
```

---

## S1 · Portada

**Pantalla:** título, autor, director, máster, fecha (placeholders `<AUTOR>`, `<DIRECTOR/A>`, `<MÁSTER>`, `<FECHA>` — rellenar en `presentacion.tex`).

**Guion:**
> Buenas, gracias por estar aquí. Presento mi Trabajo de Fin de Máster: una simulación realista de adversario diseñada como herramienta de formación para analistas DFIR y Blue Team. La idea central: para defender bien hay que entender cómo ataca el adversario — y eso es exactamente lo que este trabajo pone en manos del analista.

**Visual:** portada limpia, sin imagen. Sobriedad.

---

## S2 · Agenda

**Bullets:** 7 bloques (motivación → objetivos → diseño → incidente → desarrollo → resultados → conclusiones).

**Guion:**
> Estructura de la defensa: primero el porqué —el problema formativo que motiva el trabajo—, luego los objetivos, el diseño del escenario y, como núcleo, dos bloques: el incidente reconstruido fase a fase con su trazabilidad forense, y el desarrollo ofensivo de cada payload. Cierro con resultados, limitaciones y trabajo futuro.

**Visual:** índice numerado en dos columnas.

---

## S3 · El problema: formación fragmentada

**Bullets:** técnicas aisladas / artefactos descontextualizados / IOCs sin lógica / síntomas, no causas.

**Guion:**
> El punto de partida es un problema estructural de la formación en ciberseguridad: los recursos enseñan técnicas por separado —un módulo de inyección, otro de persistencia, otro de forense— o entregan artefactos ya generados sin mostrar el ataque que los produjo. El analista así formado reconoce indicadores sueltos, pero no entiende la cadena que los conecta. Y en un incidente real, lo que importa es precisamente esa cadena.

**Visual:** diagrama TikZ — módulos sueltos vs. cadena de intrusión real.

---

## S4 · La premisa que vertebra el trabajo

**Bullets:** premisa (cita) / simulación de adversarios con fin formativo / escenario completo como recurso.

**Guion:**
> La premisa es simple: un analista que comprende cómo el adversario construye sus herramientas y por qué las encadena está mejor preparado para detectarlas e investigarlas. Por eso el trabajo se enmarca en simulación de adversarios, pero con un giro: no para evaluar controles, sino como recurso formativo. El Red Team construye y ejecuta; los artefactos quedan; el Blue Team reconstruye y aprende. Y el ciclo se cierra: entender al atacante mejora al defensor.

**Visual:** ciclo Red Team → Artefactos → Blue Team, con flecha de retorno.

---

## S5 · Diferenciación frente a otros recursos

**Bullets:** pilar 1 (CKC completa) / pilar 2 (payloads manuales) / reproducibilidad total.

**Guion:**
> Dos cosas diferencian este trabajo. Primero, cobertura integral: no es una técnica, es la intrusión completa, desde un BadUSB hasta las acciones finales, mostrando cómo cada fase condiciona la siguiente. Segundo, profundidad: todos los payloads están desarrollados a mano —el shellcode en ensamblador, el DLL hijacking desde cero, la carga reflectiva sin herramientas automáticas— y todo el código fuente está publicado. El analista no solo lee: puede compilar, modificar y experimentar.

**Visual:** dos bloques laterales (pilar 1 / pilar 2).

---

## S6 · Objetivo general y descomposición

**Bullets:** objetivo general + O1 (CKC completa), O2 (payloads manuales), O3 (artefactos trazables), O4 (documentación dual).

**Guion:**
> El objetivo general es fortalecer la capacidad de detección, investigación y respuesta del analista mediante un ciberataque realista ejecutado en laboratorio. Se descompone en cuatro subobjetivos: ejecutar la intrusión completa a lo largo de la Kill Chain; desarrollar manualmente todos los payloads; generar artefactos forenses con trazabilidad completa a MITRE ATT&CK; y documentar el ataque desde una doble perspectiva, defensiva y ofensiva, como recurso autónomo. El diagrama resume el pipeline: diseño manual, ejecución en laboratorio, artefactos trazables y, como resultado, el material de formación.

**Visual:** figura de contribución de la memoria (`assets/contribucion.png`).

---

## S7 · Marcos de referencia: CKC + MITRE ATT&CK

**Bullets:** CKC = secuencia y dependencias / ATT&CK = táctica-técnica-procedimiento / combinación en la memoria.

**Guion:**
> Dos marcos estructuran el trabajo. La Cyber Kill Chain aporta el orden: siete fases con dependencias claras. MITRE ATT&CK aporta la granularidad: cada acción se clasifica por táctica —el para qué—, técnica —el qué— y procedimiento —el cómo—. En la memoria se usan combinados: la Kill Chain ordena la intrusión y ATT&CK clasifica cada acción, y cada técnica queda vinculada a los artefactos donde deja evidencia. No insisto más: están desarrollados en el capítulo de background.

**Visual:** dos columnas con etiquetas de color (CKC azul / ATT&CK violeta).

---

## S8 · Escenario: atacante ad hoc en dos etapas

**Bullets:** atacante ad hoc didáctico / Stage 1: BadUSB → reverse shell / Stage 2: DLL Hijacking → Sliver en memoria.

**Guion:**
> El escenario no emula un APT concreto: el atacante es ad hoc, diseñado para maximizar el valor formativo. El ataque se estructura en dos etapas. Stage 1: acceso físico con un BadUSB, evasión de AMSI y una reverse shell escrita en ensamblador. Stage 2: transición a un implante serio —Sliver C2 cargado en memoria mediante DLL Hijacking weaponizado— con persistencia. Este mapa muestra actores, infraestructura y flujo completo.

**Visual:** `assets/fig-ataque-flow.png` (mapa de las dos fases).

---

## S9 · Laboratorio: víctima realista + telemetría completa

**Bullets:** GOAD-Light + Win11 con Defender/AMSI / Sysmon + Suricata / AWS: CDN + shell + Sliver / KAPE.

**Guion:**
> El laboratorio tiene dos lados. El de la víctima: una estación Windows 11 actualizada, unida a un dominio Active Directory GOAD-Light, con las protecciones nativas activas —Defender, SmartScreen, AMSI— y telemetría reforzada con Sysmon en endpoint y Suricata en red. El del atacante, en AWS: tres nodos separados —un CDN de entrega de payloads, un servidor desechable para la reverse shell y el servidor Sliver C2—. Toda la recolección de evidencias se hizo con KAPE. Importante: nada de esto es un entorno debilitado a propósito; las protecciones estaban activas.

**Visual:** dos columnas víctima/atacante con etiquetas de color.

---

## S10 · La intrusión completa en la Cyber Kill Chain

**Bullets:** 7 fases / 4 etapas operativas / cada acción mapeada a ATT&CK.

**Guion:**
> Esta es la visión global del ataque: las siete fases de la Kill Chain, agrupadas en cuatro momentos operativos —preparación, Stage 1, Stage 2 e impacto—. A partir de aquí, las siguientes diapositivas recorren las fases ejecutadas con un formato fijo: qué hizo el atacante, qué técnica ATT&CK empleó y dónde queda la evidencia forense. Esa triple trazabilidad es el corazón del trabajo.

**Visual:** `assets/fig-ckc-flow.png` a página casi completa.

---

## S11 · Entrega — BadUSB como vector de acceso físico

**Bullets:** HID legítimo / inyección de pulsaciones Win+R → PowerShell / T1091 + T1674 / evidencia: eventos USB, Sysmon EID 1.

**Guion:**
> La entrega es física: un BadUSB que el sistema enumera como teclado HID legítimo. Esa es la debilidad estructural que explota —Windows no tiene mecanismo nativo para distinguir un teclado malicioso—, y por eso elude filtros de correo, proxies y políticas de bloqueo de almacenamiento USB. Inyecta pulsaciones a velocidad de máquina: Win+R, PowerShell, descarga y ejecución. En ATT&CK: T1091 y T1674. Y deja rastro: la enumeración del dispositivo en los eventos del sistema y la creación del proceso PowerShell en Sysmon, con explorer como padre — una paternidad anómala que el analista debe aprender a ver.

**Visual:** layout tricolor acción / ATT&CK / evidencia (formato firma del bloque).

---

## S12 · Explotación — Stage 1: de contacto físico a control remoto

**Bullets:** bypass AMSI / descarga a `$env:TEMP` (GUID) / reverse shell TCP saliente / T1059.001, T1204.002, T1105, T1021 / evidencia: EID 4104, Sysmon 1+3, $MFT.

**Guion:**
> Stage 1 convierte el contacto físico efímero en control remoto. Primero se neutraliza AMSI en memoria —lo detallo en el bloque de desarrollo—, luego el script descarga un binario con nombre de GUID al directorio temporal, lo renombra y lo ejecuta oculto. Ese binario es la reverse shell: conexión saliente, porque los firewalls corporativos bloquean lo entrante pero no lo que sale. La evidencia es rica: el Event ID 4104 registra el script íntegro aunque esté ofuscado, Sysmon captura proceso y conexión, y la MFT fija las marcas temporales de la descarga.

**Visual:** mismo layout tricolor.

---

## S13 · Instalación — Stage 2: DLL Hijacking sobre Calibre

**Bullets:** copia a ruta escribible en PATH / DLL original renombrada / proxy malicioso / T1222, T1574.001, T1036.005, T1105 / evidencia: $MFT, Sysmon 11+7.

**Guion:**
> La reverse shell es frágil: muere con la sesión. Stage 2 busca supervivencia y sigilo. El atacante copia el ejecutable legítimo de Calibre a un directorio escribible del usuario que además está en el PATH, renombra la DLL legítima y deposita una maliciosa con el nombre original. Windows busca las DLL primero en el directorio del ejecutable: carga la nuestra. Y gracias al proxying, la aplicación sigue funcionando — el usuario no nota nada y el código malicioso hereda la reputación de un proceso firmado. La secuencia completa —copia, creación, renombrado— queda en la MFT, y Sysmon registra la creación de la DLL y su carga en el proceso legítimo.

**Visual:** layout tricolor. Detalle del mecanismo en S20.

---

## S14 · Persistencia — tarea programada con LOLBins

**Bullets:** `CalibreUpdater` diaria / invoca `calibre-debug.exe` → recarga DLL / camuflaje de actualización / T1053 / evidencia: TaskScheduler 106/200/201, XML.

**Guion:**
> La persistencia se resuelve sin introducir ningún binario nuevo: una tarea programada diaria llamada CalibreUpdater —nombre creíble, coherente con el software instalado— que simplemente invoca el binario legítimo de Calibre. Al ejecutarse, el DLL hijacking hace el resto: el implante se reactiva solo. Es un LOLBin en toda regla. Y es detectable: el registro de la tarea y cada ejecución quedan en el log del Programador de Tareas, además del XML de definición en disco.

**Visual:** layout tricolor + snippet `schtasks` (listings).

---

## S15 · Mando y Control — implante Sliver 100 % en memoria

**Bullets:** Reflective Loading / fileless / beaconing HTTPS / T1620, T1071.001, T1573 / evidencia: RAM (RWX unbacked), Sysmon 3, Suricata.

**Guion:**
> El C2 es el salto de calidad del ataque. La DLL maliciosa descarga el implante de Sliver y lo carga por reflective loading: directamente en memoria, sin LoadLibrary, sin tocar disco. La comunicación es beaconing HTTPS cifrado, indistinguible a simple vista de navegación legítima. ¿Dónde está la evidencia si no hay archivos? En los dos sitios que quedan: la memoria —una región ejecutable sin respaldo en disco, unbacked memory, que Volatility identifica— y la red —Suricata ve el certificado autofirmado, el JA3 anómalo y el patrón periódico del beaconing—. Es la lección forense clave del escenario: fileless no significa invisible.

**Visual:** layout tricolor.

---

## S16 · Acciones sobre el objetivo — impacto simulado controlado

**Bullets:** assembly .NET in-memory / `desktop_proof.txt` / simula ransomware sin daño / T1565 / evidencia: EID 11, CLR en proceso no-.NET, USN Journal.

**Guion:**
> La fase final demuestra capacidad, no causa daño: desde Sliver se inyecta un assembly .NET en memoria que crea un fichero indicador en el escritorio del usuario. Es deliberadamente benigno, pero demuestra exactamente la capacidad que tendría un ransomware —ejecución arbitraria y escritura en disco en el contexto del usuario—. Y deja una firma forense muy didáctica: el runtime de .NET cargándose dentro de un proceso que no es una aplicación .NET. Esa anomalía es un indicador que el analista debe aprender a cazar.

**Visual:** layout tricolor.

---

## S17 · Técnicas: ejecutadas vs. documentadas

**Bullets:** 7 ejecutadas (lista) / 4 documentadas como trabajo futuro (syscalls, BOF/COFF, shared library side loading, AD).

**Guion:**
> Antes de entrar en el desarrollo, honestidad técnica: esta es la línea entre lo ejecutado y lo documentado. Todo lo de la izquierda se implementó, se ejecutó en el laboratorio y generó artefactos analizables. Lo de la derecha —syscalls directas e indirectas, BOF/COFF, side loading en post-explotación y la explotación de Active Directory— está analizado en profundidad en la memoria pero no se integró en el ataque final, y es el trabajo futuro natural.

**Visual:** dos columnas verde (ejecutado) / gris (futuro).

---

## S18 · Shellcode en ensamblador: los tres pilares

**Bullets:** PIC (call-pop) / runtime linking (PEB → Export Table) / ABI x86-x64 / hashing de APIs / payload final: reverse shell x86.

**Guion:**
> El shellcode de la reverse shell está escrito a mano en ensamblador, y eso exige resolver tres problemas fundamentales. Uno, independencia de posición: el patrón call-pop que ven permite al código localizar su propia dirección en memoria. Dos, runtime linking: sin linker ni loader, el shellcode recorre el PEB, enumera los módulos cargados y resuelve funciones desde la Export Table —un GetProcAddress hecho a mano—. Tres, la ABI: alineación de pila a 16 bytes y shadow space en x64, o las llamadas fallan en silencio. Además, los nombres de API van hasheados para no dejar cadenas en claro. ¿Por qué a mano y no con msfvenom? Porque el objetivo es que el analista entienda cada byte.

**Visual:** snippet ASM del patrón call-pop (listings).

---

## S19 · Evasión de AMSI: memory patching via Reflection

**Bullets:** AMSI inspecciona antes de ejecutar / técnica 1: parchear AmsiScanBuffer / técnica 2 (usada): reflexión sobre amsiInitFailed.

**Guion:**
> Como la ejecución inicial es PowerShell, la primera defensa a vencer es AMSI. Se documentan dos técnicas: el parcheo directo de AmsiScanBuffer para forzar un retorno limpio —eficaz pero detectable— y la que finalmente se usó: reflexión sobre la clase interna AmsiUtils para marcar amsiInitFailed como verdadero. AMSI interpreta que su propia inicialización falló y se desactiva para toda la sesión, con la DLL cargada y aparentemente operativa. No se rompe nada: se le convence de que está roto.

**Visual:** diagrama de flujo PowerShell → amsi.dll → ejecución permitida.

---

## S20 · Weaponización del DLL Hijacking: Side Loading + Proxying

**Bullets:** side loading (directorio del EXE) / proxying con .def (ordinales) / objetivo: calibre-launcher.dll (HijackLibs) / generador .def propio en Python.

**Guion:**
> Aquí está la pieza central del Stage 2. El side loading coloca nuestra DLL junto al ejecutable —posición uno del orden de búsqueda de Windows—. Pero sustituir la DLL rompería la aplicación, y una aplicación que no arranca es una alarma. La solución es el proxying: nuestra DLL exporta los mismos símbolos y reenvía las llamadas a la original renombrada mediante un fichero .def que conserva hasta los ordinales. Es un man-in-the-middle dentro del cargador de DLLs: Calibre funciona con normalidad mientras nuestro código se ejecuta en su interior. El objetivo se eligió con el catálogo HijackLibs, y el .def se genera con un script Python propio, también publicado.

**Visual:** diagrama exe → DLL proxy → DLL original + implante.

---

## S21 · Reflective Loading: el implante nunca toca disco

**Bullets:** 7 pasos de la carga manual / sin LoadLibrary / evidencia solo en RAM.

**Guion:**
> La carga reflectiva reproduce a mano el trabajo del loader de Windows: se interpretan las cabeceras PE, se reserva memoria, se mapean las secciones en sus RVA, se resuelve la tabla de importaciones, se aplican relocaciones y finalmente se invoca DllMain. El resultado: el implante de Sliver vive en una región de memoria ejecutable sin respaldo en disco, y se evitan las APIs de carga que los productos de seguridad monitorizan con hooks. Toda la detección basada en archivos queda ciega; la evidencia existe únicamente en el volcado de memoria.

**Visual:** diagrama vertical bytes PE → región RWX unbacked → implante activo.

---

## S22 · Infraestructura C2: separación de funciones en AWS

**Bullets:** 3 nodos (CDN / shell desechable / Sliver) / nada apunta al C2 real / anti-fingerprinting.

**Guion:**
> La infraestructura del atacante se diseñó con la misma lógica que una operación real: separación de funciones. El CDN entrega los payloads, un servidor desechable recibe la reverse shell inicial y el C2 de Sliver solo habla con el implante ya establecido. Ningún artefacto inicial apunta al C2 real, así que aunque el analista queme la primera infraestructura, el mando y control sobrevive. Además Sliver incorpora anti-fingerprinting frente a los escaneos de threat intelligence que buscan servidores C2 con configuraciones por defecto.

**Visual:** diagrama TikZ workstation → tres nodos AWS.

---

## S23 · Post-explotación: assemblies .NET en memoria

**Bullets:** CLR hosting en el proceso / in-process / proceso sacrificado (documentado) / indicador: CLR en proceso no-.NET.

**Guion:**
> Para las acciones finales, Sliver permite ejecutar assemblies .NET cargando el CLR dentro del propio proceso comprometido —runtime hosting—. Es como un shellcode, pero con toda la potencia del ecosistema .NET y código en C#. En el escenario se ejecutó in-process para el indicador de impacto; la variante en proceso sacrificado queda documentada. Y repito el punto forense, porque es de las lecciones más valiosas del trabajo: un CLR apareciendo en un proceso que no es .NET es una anomalía detectable y muy reveladora.

**Visual:** diagrama implante → CLR → assembly.

---

## S24 · Corpus de artefactos forenses generado

**Bullets:** RAM dump / event logs (4104, Sysmon, TaskScheduler, Security) / $MFT, Prefetch, Amcache / Suricata / KAPE.

**Guion:**
> El primer resultado tangible: el corpus completo de evidencias. Volcado de memoria, los cuatro canales de logs relevantes, los tres artefactos clásicos del sistema de archivos y las capturas de red. Todo adquirido con KAPE usando targets estándar de la industria —SANS Triage y EventLogs—. Cobertura completa: cada fase de la kill chain dejó al menos un artefacto observable, y eso es lo que da valor al ejercicio.

**Visual:** dos columnas endpoint/red + adquisición.

---

## S25 · Trazabilidad bidireccional acción ↔ evidencia

**Bullets:** tabla maestra fase → técnica → artefacto (6 filas).

**Guion:**
> Esta tabla es el resumen ejecutivo del trabajo entero: para cada fase, la técnica ATT&CK y el artefacto donde se manifiesta. La trazabilidad es bidireccional por diseño: el analista puede partir de una evidencia —por ejemplo, un EID 4104— y llegar a la acción del atacante, o partir de la acción y saber exactamente dónde buscar. Y permite verificar la completitud de la investigación: si alguna fila queda sin evidencia encontrada, el análisis no está terminado.

**Visual:** tabla con zebra (fila por fase CKC).

---

## S26 · Validación con herramientas forenses estándar

**Bullets:** Volatility 3 (unbacked) / EvtxECmd / PECmd-MFTECmd / Wireshark / 100 % detectable.

**Guion:**
> Los artefactos no solo existen: se validó que son analizables con las herramientas estándar de la industria. Volatility 3 para localizar el implante en memoria unbacked, EvtxECmd para la línea temporal de eventos, PECmd y MFTECmd para ejecuciones y sistema de archivos, Wireshark para el beaconing. El cien por cien de las acciones ejecutadas dejó evidencia detectable. Honestidad aquí: el análisis se hizo con versiones concretas de las herramientas, y algunas trazas del bypass de AMSI en memoria requieren plugins avanzados de Volatility.

**Visual:** placeholders para capturas (Volatility / EvtxECmd) — **sustituir por capturas reales del laboratorio**.

---

## S27 · Reproducibilidad total: la kill chain, paso a paso

**Bullets:** guía hands-on / tabla maestra paso→repo→comando→evidencia / tiempos (30 + 45–60 + 15 min) / uso responsable / 3 repos.

**Guion:**
> El trabajo no se queda en "esto ocurrió": cualquiera puede reconstruirlo. El capítulo de reproducción es una ruta lineal —qué descargar, cómo compilar, cómo verificar cada paso— sostenida por una tabla maestra que cruza cada paso con el repositorio, el comando, el resultado esperado y la evidencia que lo confirma en la víctima. Tres repositorios públicos lo materializan: shellcode-toolkit compila la reverse shell real con un comando; dll-hijack-toolkit regenera el Stage 2 completo sobre cualquier aplicación del catálogo HijackLibs; y All-Things-Cybersecurity recoge las PoCs auxiliares —BadUSB, bypasses de AMSI, el assembly final—. La cadena entera se levanta en unas dos horas de laboratorio. Y una nota necesaria: todo va saneado con marcadores y es de uso exclusivo en entorno controlado y desechable.

**Visual:** tabla compacta de repositorios + bullets. Refuerzo oral del valor "open source" del TFM.

---

## S28 · Entregables del trabajo

**Bullets:** memoria (documentación dual) / código público GitHub / pack de evidencias.

**Guion:**
> Tres entregables. La memoria, con la documentación dual: el incidente desde la óptica defensiva y el desarrollo desde la ofensiva. El código fuente completo en los tres repositorios públicos que acabo de enseñar. Y el pack de evidencias listo para que cualquier analista reconstruya el caso de forma autónoma, eligiendo su nivel de profundidad: puede intentar resolverlo solo con los artefactos, consultar la guía de evidencias, o bajar al código de cada técnica.

**Visual:** tres cajas (memoria / código / evidencias).

---

## S29 · Cumplimiento de objetivos

**Bullets:** tabla O1–O4, todos cumplidos + conclusión transversal sobre internals.

**Guion:**
> Los cuatro objetivos se cumplieron. La intrusión completa se ejecutó con las defensas nativas activas —no fue un entorno facilitado—. Todos los payloads son desarrollo propio con código publicado. La trazabilidad está validada con herramientas estándar. Y la documentación dual existe y es autónoma. Y hay una conclusión transversal que va más allá del escenario: el análisis defensivo avanzado no puede hacerse desde firmas superficiales; exige entender la máquina —memoria virtual, formato PE, carga dinámica—. Ese es el nivel al que este recurso intenta llevar al analista.

**Visual:** tabla O1–O4 con estado en verde.

---

## S30 · Limitaciones del trabajo

**Bullets:** syscalls no integradas / validación solo vs Defender-AMSI / sin explotación AD / efectividad pedagógica no medida.

**Guion:**
> Las limitaciones, declaradas: las syscalls directas e indirectas están analizadas pero no integradas en los payloads. La evasión se validó contra Defender y AMSI, no contra EDR comerciales —no puedo afirmar que sobreviva a CrowdStrike o SentinelOne—. La intrusión ocurre en una sola máquina: el dominio GOAD-Light existe en el laboratorio pero no se explotó. Y la efectividad pedagógica del recurso se sostiene en el diseño, no en una validación empírica con analistas. Estas limitaciones no son un cierre: son el punto de partida exacto del trabajo futuro.

**Visual:** lista simple + caja de síntesis.

---

## S31 · Trabajo futuro

**Bullets:** syscalls directas/indirectas + BOF/COFF / explotación AD (Kerberoasting, PtH/PtT, ACLs) / EDR comerciales / validación empírica.

**Guion:**
> El trabajo futuro crece en tres direcciones. Sofisticación ofensiva: integrar syscalls directas e indirectas para evadir los hooks en ntdll, y post-explotación con BOF/COFF. Ampliación del escenario: movimiento lateral y escalada en el dominio Active Directory —Kerberoasting, Pass-the-Hash, abuso de ACLs—, que convertiría el ejercicio en una intrusión corporativa completa. Y validación: frente a EDR comerciales y con analistas reales. La propiedad interesante es que cada extensión genera nuevos artefactos forenses: el recurso formativo crece con el escenario.

**Visual:** dos columnas (sofisticación / ampliación).

---

## S32 · Gracias / preguntas

**Bullets:** agradecimiento + QRs (placeholders).

**Guion:**
> Y con esto termino. Gracias al tribunal por su tiempo y su lectura. Quedo a su disposición para cualquier pregunta —tanto del lado ofensivo del desarrollo como del análisis forense de las evidencias—. En pantalla tienen los enlaces al código y al pack de evidencias.

**Visual:** dos placeholders QR — **generar los QR reales** (repos GitHub + carpeta Drive) antes de la defensa.

---

## Notas finales de preparación

- **Rellenar placeholders**: `<AUTOR>`, `<DIRECTOR/A>`, `<MÁSTER>`, `<FECHA>` en `presentacion.tex`.
- **Capturas reales**: sustituir los placeholders de S26 por capturas de Volatility 3 / EvtxECmd del laboratorio; generar QR reales para S32 (p. ej. con `qrcode` o cualquier generador, guardar en `assets/` e incluir con `\includegraphics`).
- **Recorte rápido** (si hay límite de tiempo): S7 (marcos), S19 (AMSI), S23 (.NET) y S28 (entregables) son las primeras candidatas a eliminar sin romper la narrativa. Núcleo intocable: S3–S6, S8, S10–S16, S20–S21, S24–S27, S29–S31.
- **Ensayo**: el bloque 4 (S10–S16) es el corazón de la defensa; cronometrarlo primero.
