# Feedback profesor

## ✅ HECHO

**1. Background Windows Internals demasiado extenso**
— recortadas subsecciones no usadas en el TFM (tablas de páginas multinivel, MMU/TLB, ejemplo 6 pasos, Linux vs Windows, KUSER_SHARED_DATA, ejemplo parcheo PE). Añadidas justificaciones TFM-específicas en cada subsección restante.

**2. Hacer más visible relación problema–solución**
— §1.1: frase explícita "recursos formativos presentan técnicas aisladas". §1.2: invertida estructura, problema primero. §6.2.1: párrafo de cierre del problema antes de los objetivos.

**3. Conclusiones concretas por objetivo**
— §6.2.1 reescrito con 4 bloques `\paragraph{}` (O1–O4), cada uno con logros específicos y limitaciones reales. Se nombran: syscalls no integradas, solo Defender testado, intrusión en una máquina, AD no explotado, efectividad pedagógica no validada.

**4. Diferenciar técnicas ejecutadas vs. solo explicadas**
— Tabla en intro de `chap-red-team-notes.tex` con dos grupos: ejecutado / trabajo futuro. Recuadro `\begin{framed}` al inicio de §Syscalls. Líneas de estado en cada subsección de §Acciones finales (BOF/COFF y Shared Library = futuro; .NET = ejecutado con descripción de la PoC).

**5. Citas sueltas tipo "GetModuleHandle: x64:[24] x86:[25]"**
— `GetModuleHandle`-like, `GetProcAddress`-like y MessageBox convertidos a prosa que describe qué hace cada implementación antes de citar. Aplicado en `chap-red-team-notes.tex`.

**6. Frase "Si deseas analizar el caso sin spoilers, no continúes leyendo."**
— eliminada de `chap-.tex` y `chap-metodologia.tex`.

---

**7. Imágenes con poca resolución / texto ilegible**
— Las 4 figuras grandes (contribucion, fig-dual-perspective, fig-ataque-flow, fig-ckc-flow) convertidas a página landscape completa con `pdflscape` (`\begin{landscape}`) y `width=\linewidth` (~24.7 cm vs ~16 cm anteriores, +50%). Las 2 figuras en `\begin{center}` (fig-syscall-path, fig-annex-win-process-genealogy) convertidas a entorno `\begin{figure}[H]` correcto con `\textwidth` y `\caption`/`\label` propios.
