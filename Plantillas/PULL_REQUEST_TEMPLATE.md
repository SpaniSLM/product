<!--
Plantilla de Pull Request
Uso: cópiala en .github/PULL_REQUEST_TEMPLATE.md o úsala con:
gh pr create --body-file Plantillas/PULL_REQUEST_TEMPLATE.md
-->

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

<!-- Si el cambio afecta al rendimiento, calidad del modelo o velocidad, añade aquí los resultados. Si no aplica, puedes borrar esta sección. -->

| Métrica / Benchmark | Antes | Después | Notas (dataset, hardware, batch size) |
| :--- | :---: | :---: | :--- |
| Ejemplo: Loss / Perplexity | - | - | - |
| Ejemplo: Tokens/seg | - | - | - |

## Cómo probarlo / Reproducibilidad

<!-- Indica los comandos exactos, archivos de configuración, requisitos de hardware (ej. VRAM/GPU) o seeds necesarios para reproducir o verificar el cambio. -->

```bash
# Ejemplo:
# pytest tests/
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

<!-- Enlaza aquí los issues que cierra o con los que está relacionado (ej. Closes #12). -->

## Declaración obligatoria del contribuyente

- [ ] He leído y acepto el [CLA](https://github.com/SpaniSLM/parametro-golfo/blob/main/CLA.md) y las [condiciones de contribución](https://github.com/SpaniSLM/parametro-golfo/blob/main/CONTRIBUTING.md).
- [ ] Declaro que tengo derechos suficientes sobre todo el material aportado o autorización para incorporarlo, y que he identificado cualquier contenido de terceros y su licencia.
- [ ] Entiendo que, en la máxima medida permitida por la ley, cedo a SpaniSLM los derechos económicos sobre esta Contribución y que el proyecto se distribuye bajo [Apache-2.0](https://github.com/SpaniSLM/parametro-golfo/blob/main/LICENSE).
- [ ] No incluyo secretos, datos confidenciales ni material de terceros sin autorización y una licencia compatible.
