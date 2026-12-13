# Congreso Perú (`congreso-pe`)

> **Historial Git automático de proyectos de ley del Congreso bicameral del Perú (2026-2031).**
> `leyes-pe` investiga y verifica en Lean 4. `congreso-pe` versiona cada PDF oficial como commit y notifica cambios.

**102 expedientes versionados** (`185` commits oficiales) · **17 observaciones verificadas** en **7 expedientes** · **12 comparaciones Antes vs. Después** · corte `2026-12-13`

[Explorar Antes vs. Después](https://leyes-pe.crafter.ing/congreso#cambios) · [Motor Lean 4 (`leyes-pe`)](https://github.com/crafter-research/leyes-pe) · [Bóveda Markdown (`/vault`)](https://leyes-pe.crafter.ing/vault) · [RSS](https://leyes-pe.crafter.ing/congreso/feed.xml)

## Cómo suscribirte a cambios

- **Seguir un proyecto puntual:** abre su Issue padre en la pestaña [Issues](../../issues) y pulsa **`Subscribe`** (recibes 1 correo cuando llega un nuevo PDF oficial).
- **Seguir todos los proyectos observados:** pulsa **`Watch -> Custom -> Issues`** arriba a la derecha.
- **Aportar una revisión con cita oficial:** abre una [Discussion](../../discussions) (ver [`CONTRIBUTING.md`](CONTRIBUTING.md)).

## Expedientes con observaciones verificadas

| Expediente | Cámara | Estado | Observaciones | Historial Git | Seguimiento |
| --- | --- | --- | --- | --- | --- |
| `00006-2026-2031-CR` | Congreso | EN COMISIÓN | 2 abiertas | [1 vers.](2026-2031/00006-2026-2031-CR/) | [Ver en web](https://leyes-pe.crafter.ing/congreso?pl=00006-2026-2031-CR#cambios) |
| `00019-2026-2031-CD` | Diputados | EN DEBATE - PLENO | 1 abiertas | [2 vers.](2026-2031/00019-2026-2031-CD/) | [Ver en web](https://leyes-pe.crafter.ing/congreso?pl=00019-2026-2031-CD#cambios) |
| `00040-2026-2031-S` | Senado | AUTÓGRAFA | 4 vigentes en autógrafa, 2 corregidas | [4 vers.](2026-2031/00040-2026-2031-S/) | [Ver en web](https://leyes-pe.crafter.ing/congreso?pl=00040-2026-2031-S#cambios) |
| `00077-2026-2031-CD` | Diputados | APROBADO | 2 abiertas | [2 vers.](2026-2031/00077-2026-2031-CD/) | [Ver en web](https://leyes-pe.crafter.ing/congreso?pl=00077-2026-2031-CD#cambios) |
| `00184-2026-2031-CD` | Diputados | CON DICTAMEN | 2 abiertas | [2 vers.](2026-2031/00184-2026-2031-CD/) | [Ver en web](https://leyes-pe.crafter.ing/congreso?pl=00184-2026-2031-CD#cambios) |
| `00410-2026-2031-CD` | Diputados | CON DICTAMEN | 1 abiertas | [2 vers.](2026-2031/00410-2026-2031-CD/) | [Ver en web](https://leyes-pe.crafter.ing/congreso?pl=00410-2026-2031-CD#cambios) |
| `00721-2026-2031-CD` | Diputados | CON DICTAMEN | 4 abiertas | [1 vers.](2026-2031/00721-2026-2031-CD/) | [Ver en web](https://leyes-pe.crafter.ing/congreso?pl=00721-2026-2031-CD#cambios) |

## Estructura del repositorio

```text
2026-2031/
  00040-2026-2031-S/
    texto.md         # 1 unidad legal por línea (solo pdftotext: git diff y git blame limpios)
    metadata.md      # metadatos fechados exactamente a la etapa del commit
    versiones.json   # manifiesto append-only con archivo_id, método y SHA-256
    ocr/417936.md    # documentos escaneados por OCR separados de texto.md
```

Los textos PDF oficiales del Congreso no se commitean como binarios: cada commit registra su `Archivo-Id` y `PDF-SHA256` verificables contra `api.congreso.gob.pe`.

---

**Aviso legal:** proyecto independiente de [Crafter Research](https://crafter.ing) bajo licencia [MIT](LICENSE). Los textos normativos oficiales del Perú son de dominio público (D.L. N.° 822 art. 9, ver [`NOTICE`](NOTICE)). Información técnica verificable sobre textos del SPLey y SPIJ; no constituye dictamen ni asesoría legal.
