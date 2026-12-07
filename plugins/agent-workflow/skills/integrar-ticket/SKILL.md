---
name: integrar-ticket
description: Aterriza un ticket terminado en la rama de integración del proyecto (PR, merge de la rama de integración, pruebas locales, squash, cierre del issue, PR de promoción). Úsala al terminar un ticket de implement-spec o un pedido corto de implement. Argumentos: número de issue y, opcional, la rama de integración.
---

# Integrar un ticket

Aterriza el trabajo ya commiteado de un ticket en la rama de integración del proyecto, con una sola regla de fondo: lo que aterriza es lo que se probó, y cualquier duda se convierte en pendiente para el desarrollador, nunca en una decisión tuya. Sirve igual para un ticket de `implement-spec` y para un pedido corto de `implement`; la única diferencia es que el segundo puede no tener spec padre.

## Entradas

- **Issue**: el número del ticket (`12`) o `owner/repo#12`. Sin issue no hay cierre ni pendiente posible: pídelo.
- **Rama de integración**: el segundo argumento. Si falta, `agent-development-sergio`. Hay una por desarrollador (`agent-development-<desarrollador>`), así que usa la que te dieron.
- **Rama del ticket**: la rama actual de la carpeta donde corres, con el trabajo ya commiteado y el árbol limpio. Si el árbol está sucio o la rama no tiene commits sobre la rama de integración, detente y avisa: no hay nada que aterrizar.

Corre dentro del clon o worktree del proyecto, no en la copia principal de Sergio si ahí hay trabajo suelto.

## Pendiente para el desarrollador

Todo paso que falla termina aquí, sin excepción. Cada paso de abajo te dice cuándo. Hazlo así:

1. Si hubo un merge a medias, `git merge --abort`. Deja la rama del ticket como estaba.
2. Comenta en el issue qué paso falló, el comando o el error exacto (las últimas 40 líneas si es salida de pruebas) y el estado en que quedó todo: rama empujada, PR abierto o no.
3. Pon la etiqueta `ready-for-human` y quita `ready-for-agent` si la tiene.
4. Deja el PR abierto y la rama empujada: el trabajo no se pierde. No cierres el issue.
5. Termina con un reporte de una línea que diga que el ticket quedó pendiente y por qué.

No arregles conflictos, no edites código para que pasen las pruebas, no uses `--admin` ni `--force`. Si lo que falla es el código del ticket, eso es trabajo de otra sesión.

## Pasos

Cada paso termina cuando se cumple la condición que dice; si no se cumple, es pendiente.

1. **Contexto.** `gh repo view --json nameWithOwner,defaultBranchRef` da el repo y la rama por defecto (`main` o `master`). `git fetch --prune origin`. Hecho cuando conoces el repo, la rama por defecto, la rama del ticket y la de integración.

2. **Rama de integración.** Si `git ls-remote --exit-code --heads origin <integración>` no la encuentra (por ejemplo, Sergio mergeó la promoción y GitHub la borró), recréala: `git push origin origin/<defecto>:refs/heads/<integración>`. Hecho cuando existe en `origin`.

3. **PR del ticket.** `git push -u origin <rama-del-ticket>`. Busca un PR abierto de esa rama con `gh pr list --head <rama-del-ticket> --state open`. Si no hay, ábrelo con `gh pr create --base <integración>`; si hay uno con otra base, corrígelo con `gh pr edit --base <integración>`, nunca lo cierres para abrir otro. El squash usa el título y el cuerpo del PR como mensaje del commit, así que escríbelos para `git log`: el título en imperativo y el cuerpo con lo que cambió y por qué, más la línea `Resuelve #N`. Hecho cuando hay un PR no borrador, base = integración y head = la rama del ticket.

4. **Integrar la rama de integración en la del ticket.** `git fetch origin <integración>` y `git merge --no-edit origin/<integración>` (merge, no rebase: el squash descarta esta historia y un rebase obligaría a un force-push). Si hay conflicto, es pendiente. Si el merge trajo commits, `git push`. Hecho cuando la rama del ticket contiene la punta de la rama de integración y está empujada.

5. **Pruebas locales sobre ese resultado.** Se corren en tu máquina aunque el repo tenga CI, porque en algunos proyectos (iliari) el CI no corre contra la rama de integración. Descubre el comando en este orden y usa el primero que exista:
   1. La sección `## Tests` del `CLAUDE.md` del proyecto, o el comando de pruebas que el `CLAUDE.md` o `AGENTS.md` nombran.
   2. Los pasos `run:` de las pruebas en `.github/workflows/*.yml`, con su instalación previa si la tiene.
   3. El script `test` de `package.json`, el target `test` del `Makefile`, o `pytest` si hay `pyproject.toml` con pruebas.

   Si no encuentras ningún comando, o dos fuentes se contradicen, es pendiente: no adivines ni te saltes las pruebas. Corre la suite completa, no solo lo que tocó el ticket. Hecho cuando el comando termina con código 0 sobre el árbol del paso 4; cualquier otro resultado es pendiente. Si las pruebas dejaron cambios sin commitear (archivos generados), descártalos o revisa que no son del ticket antes de seguir.

6. **Guardia de merge.** Vuelve a leer `gh pr view <n> --json baseRefName,headRefName,isDraft,statusCheckRollup`. Mergea solo si la base es la rama de integración, el head es la rama del ticket, no es borrador y ninguna comprobación remota está en rojo. Si alguna sigue corriendo, espera con `gh pr checks <n> --watch --fail-fast` hasta 20 minutos; si termina en rojo o se acaba el tiempo, es pendiente. Que no haya comprobaciones remotas es normal en una rama de integración y no bloquea.

7. **Squash.** `gh pr merge <n> --squash` sin `--admin` y sin borrar la rama de integración. Si el repo exige reglas que impiden el merge, es pendiente. Hecho cuando `gh pr view <n> --json state` dice `MERGED`.

8. **Cerrar el issue.** `Closes #N` solo funciona contra la rama por defecto, así que ciérralo tú: `gh issue close <N> --comment "Aterrizado en <integración> por <url del PR>."`. Hecho cuando `gh issue view <N> --json state` dice `CLOSED`. Si el ticket era un hijo de una spec, no toques la spec: se cierra cuando Sergio mergea la promoción.

9. **PR de promoción.** `gh pr list --base <defecto> --head <integración> --state open`. Si hay uno, no hagas nada. Si no, ábrelo con `gh pr create --base <defecto> --head <integración>`: el título dice que es la promoción de `<integración>` y el cuerpo, que solo el desarrollador lo mergea y siempre con merge commit (nunca squash ni rebase). Si `gh` falla por diff vacío, repórtalo como diferido; no es un error. Nunca mergees este PR, por ningún camino. Hecho cuando existe un PR abierto de la integración a la rama por defecto, o el diff está vacío.

## Reporte

Una línea por hecho: URL del PR del ticket, SHA del commit del squash, issue cerrado, URL del PR de promoción (o por qué no hay), y si fue pendiente, el paso que falló.
