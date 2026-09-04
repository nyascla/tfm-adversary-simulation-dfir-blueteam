
- [x] En el texto pones "Tabla 5.1" pero el pie dice "Cuadro 5.1", y el índice sale como "Índice de cuadros". Es que babel en español llama Cuadro a las tablas por defecto, creo que con la opción es-tabla, \usepackage[spanish,es-tabla]{babel}, ya te lo cambia.

- [x] El resumen tiene que ir en castellano, valenciano e inglés y tener ente 200 y 500
- [x] dejar las palabras clave en 5 o 6


- [x] Las figuras no las nombras en el texto. La única mención que he visto es a la 3.1, y está en la
página 82, cuando la figura está en la 40. La idea es que una tabla o una imagen esté contada en la
memoria y sirva de refuerzo de lo que explicas, no que vaya suelta ahí en medio. Con un "como se ve
en la figura X" en el párrafo que toca creo que ya sería suficiente. Igual con la tabla de
repositorios del capítulo 6, que tampoco se nombra. Las tablas del capítulo 4 sí que están bien
llamadas desde el texto.


- [x] Los títulos del 3.3.1 y del 3.3.2 acaban con un número suelto, "...MITRE ATT&CK 4" y "...Decisiones
Técnicas 5". Parece un \ref metido dentro del \subsection. Sale también en el índice y puede
parecer una errata.

- [x] En el background de Windows Internals, en el apartado de iterar el PEB para recuperar la base de un
módulo, justo debajo de la lista de pasos, te queda una de aquellas citas sueltas que te comenté, la
de "Versión x64: [4]" y "Versión x86: [5]". En el capítulo 5 sí lo has pasado a prosa, se te ha
debido escapar esa copia.

- [x] Lo de la formación fragmentada, con el módulo de inyección, otro de persistencia y demás, creo que
lo cuentas casi igual en el 1.1, en el 1.2, en el 1.3, luego en el 1.4.1 y otra vez en las
conclusiones. Reducida la repetición: la descripción canónica queda en §1.2 (y se cita en §1.4.1).

- [x] La bibliografía es lo que veo un poco más flojo. Me salen 30 de las 38 referencias apuntando a
repos tuyos, y de las otras 8 ninguna es un artículo ni un libro, son documentación de herramientas
y un vídeo. Igual estaría bien añadir las fuentes de siempre, el paper de la Cyber Kill Chain de
Hutchins, Cloppert y Amin, el de MITRE para ATT&CK y el Windows Internals de Russinovich. Y en el
1.3 cuentas en qué te diferencias de otros recursos formativos sin citar ninguno, y eso creo que es
de lo más fácil que te pueden preguntar en la defensa. Con media docena de referencias buenas quizá
ya lo dejarías bien.


---
# Feedback profesor
- [x] Recortado el background de Windows Internals y añadidas justificaciones por subsección restante.
- [x] Relación problema–solución más visible en §1.1, §1.2 y §6.2.1.
- [x] Conclusiones concretas por objetivo (O1–O4) con logros y limitaciones reales en §6.2.1.
- [x] Distinguidas técnicas ejecutadas vs. solo explicadas con tabla y líneas de estado.
- [x] Citas sueltas tipo "GetModuleHandle: x64:[24]" convertidas a prosa.
- [x] Eliminada la frase "sin spoilers" de `chap-.tex` y `chap-metodologia.tex`.
- [x] Las 4 figuras grandes ahora usan todo el espacio posible.
