---
tipo: concepto
etiquetas: []
---

# {{title}}

## Definición
<!-- Con palabras propias, en 2 o 3 líneas -->

## Cómo lo leen las distintas tradiciones
- **Desde la filosofía y las ciencias:** 
- **Desde las tradiciones espirituales:** 

## Dónde aparece

```base
filters:
  and:
    - file.hasLink(this.file)
views:
  - type: table
    name: Menciones
    order:
      - file.name
      - tipo
      - autor
```
