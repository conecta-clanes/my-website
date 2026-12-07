# ✏️ Metodología PER — Planear · Ejecutar · Revisar

## Introducción

Esta propuesta no sustituye la documentación oficial, no nos hacemos responsables del mal uso.

La metodología PER en el mundo también se le conoce com o PDCA(Plan, Do, Check, Act)
![PDCA](https://mitti.com/_next/image?url=https%3A%2F%2Fimages.ctfassets.net%2Fueprkma36dz5%2F72TD1x2DDrHqqosNGcoXmo%2Ffa9cb737f95ee2e4fef35a6eb84f33a4%2FEl-ciclo-PDCA.png&w=640&q=75)


## Tecnologías usadas

- [Claude Code](https://claude.com/product/claude-code) 

## Diagrama Metodología PER

```mermaid
flowchart LR
    P(["🎯 PLANEAR"])
    E(["⚡ EJECUTAR"])
    R(["🔍 REVISAR"])

    P --> E
    E --> R
    R -->|"Mejora continua"| P

    subgraph plan ["📋 Planear"]
        P1["Definir objetivos"]
        P2["Diseñar actividades"]
        P3["Asignar roles y recursos"]
        P4["Establecer plazos"]
        P1 --> P2 --> P3 --> P4
    end

    subgraph exec ["🚀 Ejecutar"]
        E1["Poner en marcha el plan"]
        E2["Acompañar el proceso"]
        E3["Registrar lo sucedido"]
        E1 --> E2 --> E3
    end

    subgraph rev ["🔎 Revisar"]
        R1["Evaluar resultados"]
        R2["Reflexionar aprendizajes"]
        R3["Identificar mejoras"]
        R1 --> R2 --> R3
    end

    P --- plan
    E --- exec
    R --- rev
```


## Referencias

Asociación de Scouts de México. (2024). *Guía de Scouter de Clan de Rovers*. ASMAC. https://drive.scouts.org.mx/s/nPfaxYwRB4Ryiyw

Asociación de Scouts de México. (2024). *Las Rutas Rover 2024*. ASMAC. https://drive.scouts.org.mx/s/qnisYDHz4TNbDpi

##### Autora

    - Yolanda Castillo