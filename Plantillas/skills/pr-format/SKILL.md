---
name: pr-format
description: Formats and creates Pull Requests with gh CLI following the SpaniSLM open-source AI lab standard (simple summary, change type, benchmarks, and reproducibility). Use when the user asks to create, draft, or format a PR.
---

# Pull Request Format (SpaniSLM)

Use this skill whenever creating or drafting a Pull Request for a lab repository.

## Steps

1. **Inspect the changes** before drafting the PR:
   - Run `git status`, `git diff --stat`, or `git log -n 5 --oneline` to verify what was modified.
2. **Draft the PR body** in **Spanish** using `.github/PULL_REQUEST_TEMPLATE.md` if it exists in the target repo, or the base template below otherwise (PRs must always be written in Spanish and include the mandatory contributor declaration):
   - **No AI slop**: go straight to the point. Avoid filler, generic praise, emojis, or unnecessary verbosity.
   - Explain **what was done** in clear, simple terms.
   - Check the appropriate **change type**.
   - If the change affects model quality, training, evaluation, or performance, fill in the **Benchmarks y Resultados** table. Otherwise, omit it or state "No aplica".
   - Provide exact commands, configs, or seeds under **Cómo probarlo / Reproducibilidad**.
   - Only check **Checklist** items that were actually verified.
   - Always include the **Declaración obligatoria del contribuyente** section.
3. **Create the PR with `gh`** (if requested):
   - Write the drafted body to a temporary file and run `gh pr create --title "<clear title>" --body-file <file>` (avoid inline `--body` with multi-line Markdown to prevent shell quoting issues).
   - If you do not have direct push access to the organization repo, fork it (`gh repo fork --remote --remote-name fork`) and open the PR from the fork.

## Base Template

```markdown
## ¿Qué se ha hecho?

<!-- Explica de forma clara y sencilla qué cambia este PR y por qué es necesario. -->

## Tipo de cambio

- [ ] Nueva funcionalidad / experimento (`feat`)
- [ ] Corrección de error (`fix`)
- [ ] Modelo / entrenamiento / inferencia (`model`)
- [ ] Dataset / preprocesamiento / tokenización (`data`)
- [ ] Evaluación / benchmarks (`eval`)
- [ ] Documentación (`docs`)
- [ ] Refactorización / limpieza (`refactor`)

## Benchmarks y Resultados (si aplica)

| Métrica / Benchmark | Antes | Después | Notas (dataset, hardware, batch size) |
| :--- | :---: | :---: | :--- |
| - | - | - | - |

## Cómo probarlo / Reproducibilidad

```bash
# Comandos, archivos de configuración, seeds o requisitos de hardware (ej. GPU/VRAM)
```

## Artefactos / Experimentos (opcional)

<!-- Enlaza aquí runs de WandB, TensorBoard, Hugging Face Hub, etc. si aplica. -->

## Checklist

- [ ] El código funciona y se ha probado en local.
- [ ] Se han añadido o actualizado las pruebas necesarias (si aplica).
- [ ] Se ha actualizado la documentación o el `README.md` (si aplica).
- [ ] No rompe compatibilidad con checkpoints, tokenizadores o APIs anteriores (o se ha documentado el *breaking change*).
- [ ] Cualquier dataset, modelo o código externo añadido tiene licencia compatible con el proyecto.
- [ ] No se incluyen credenciales, tokens, ni archivos pesados innecesarios (pesos, datasets sin ignorar).

## Issues / PRs relacionados

<!-- Closes #... -->

## Declaración obligatoria del contribuyente

- [ ] He leído y acepto el [CLA](https://github.com/SpaniSLM/parametro-golfo/blob/main/CLA.md) y las [condiciones de contribución](https://github.com/SpaniSLM/parametro-golfo/blob/main/CONTRIBUTING.md).
- [ ] Declaro que tengo derechos suficientes sobre todo el material aportado o autorización para incorporarlo, y que he identificado cualquier contenido de terceros y su licencia.
- [ ] Entiendo que, en la máxima medida permitida por la ley, cedo a SpaniSLM los derechos económicos sobre esta Contribución y que el proyecto se distribuye bajo [Apache-2.0](https://github.com/SpaniSLM/parametro-golfo/blob/main/LICENSE).
- [ ] No incluyo secretos, datos confidenciales ni material de terceros sin autorización y una licencia compatible.
```
