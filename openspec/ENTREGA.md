```bash
➜ openspec --version
1.4.1
```

```bash
➜ ls -R openspec
changes     config.yaml ENTREGA.md  specs

openspec/changes:
archive

openspec/changes/archive:

openspec/specs:
```
----
# Parte A

*Micro-tarea:* Validador email


*Pilar 1 — Herramienta:* 
- ¿Cuál eliges? Claude Code
- ¿Por qué esta y no otra? Licencia en curso y familiarización.


*Pilar 2 — Contexto:* ¿Qué información estás aportando? (lenguaje, framework, restricciones, ejemplos…)
 ¿Hay algo del contexto que has decidido omitir conscientemente?
*Pilar 3 — Prompt:* ¿Cómo lo estructuras? (estilo, formato de salida, ejemplos…)
/opsx:propose Create a simple .ts function that validates an string input it's a valid email*Resultado:* ¿Funcionó a la primera o tuviste que iterar?
 Una mejora que harías si volvieras a hacerlo.

 En un entorno real, especificaría más desde un punto de vista de producto, por ejemplo:
 Quiero que al registrarse un usuario se compruebe primero si el email es válido. Sólo debe poder registrarse si esta validación se cumple. En caso contrario, debería devolver un error.

 # Parte B

- El archivo `config.yaml` no es muy equivalente al `AGENTS.md`? Qué lo debería diferenciar?
- El archivo `tasks.md` después de generar con `ospx:propose` no es muy similar o equivalente a un plan?
- Todas las carpetas realmente tienen sentido a largo plazo? La única que a priori yo le veo valor es la de `specs`.