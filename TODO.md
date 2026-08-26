
- [ ] en el punto 6.4.3 indicar que ese mini c2 esta en el repo del shellcode en la carpeta tools
- [ ] en el punto 6.5.2 no se puede hacer copy de la dll legitima a la carpeta /input porque estan en maquinas diferentes, lo que haces en obtener una version de la dll legitima y ponerla en la carpeta input normalemnte instalando la misma version del ejecutable objetivo en otra maquina de prueba de este modo consigues una copia de la dll legiima para obtener sus exports y asi  poder hacer el proxy
---

- [x] `chap-metodologia.tex:152` — Vista previa de la reproducción completa del ataque.
- [x] `chap-metodologia.tex:180` — Añadir un cuarto bloque de navegación hacia el nuevo capítulo.
- [x] `chap-reproduccion.tex:4` — Redactar la introducción del capítulo nuevo.
- [x] `chap-reproduccion.tex:22` — Destacar y resaltar los repositorios de GitHub (CRÍTICO).
- [x] `chap-reproduccion.tex:43` — Redactar requerimientos: hardware (BadUSB/Flipper/Rubber Ducky), máquina.
- [x] `chap-reproduccion.tex:51` — Redactar la tabla maestra: Paso | Repo/archivo | Comando.
- [x] `chap-reproduccion.tex:64` — Redactar Fase 1, subdividiendo.
- [x] `chap-reproduccion.tex:72` — Redactar Fase 2, subdividiendo.
- [x] `chap-reproduccion.tex:81` — Redactar Fase 3: ejecución del assembly .NET desde el implante, creación.
- [x] `chap-reproduccion.tex:88` — Redactar Verificación: cómo comprobar en cada paso que la fase quedó.
- [x] `chap-reproduccion.tex:95` — Redactar Troubleshooting: fallos habituales y su resolución.

# Conclusiones (extras/results.tex) — incorporar el capítulo de reproducción
- [x] Referenciar el Capítulo~\ref{chap:reproduccion} en las conclusiones de O1 (escenario reproducible de principio a fin).
- [x] En O2: destacar que los repos de GitHub del capítulo de reproducción permiten regenerar todos los payloads (reproducibilidad del objetivo didáctico).
- [x] En O4: ampliar la "documentación dual" (defensiva/red-team) con la perspectiva de reproducción paso a paso.
- [x] Añadir la cadena completa (fases 1–3, tabla maestra Paso|Repo|Comando) como resultado del escenario "reproducible".
- [x] Mencionar los enlaces a los repos de GitHub con las herramientas de creación de payloads en la sección de Resultados.
- [x] (extra) Migradas todas las citas de mal-dev-lab (repo ya no público) a los repos canónicos: shellcode-toolkit / dll-hijack-toolkit / All-Things-Cybersecurity. Corregida inconsistencia netutils.dll → calibre-launcher.dll en results.tex.


---
# Feedback profesor
- [x] Recortado el background de Windows Internals y añadidas justificaciones por subsección restante.
- [x] Relación problema–solución más visible en §1.1, §1.2 y §6.2.1.
- [x] Conclusiones concretas por objetivo (O1–O4) con logros y limitaciones reales en §6.2.1.
- [x] Distinguidas técnicas ejecutadas vs. solo explicadas con tabla y líneas de estado.
- [x] Citas sueltas tipo "GetModuleHandle: x64:[24]" convertidas a prosa.
- [x] Eliminada la frase "sin spoilers" de `chap-.tex` y `chap-metodologia.tex`.
- [x] Las 4 figuras grandes ahora usan todo el espacio posible.
