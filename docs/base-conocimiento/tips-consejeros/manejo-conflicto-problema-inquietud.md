# 💡 Manejo de conflictos, problema o inquietud que no es de vida o muerte

## Introducción

Esta propuesta no sustituye la documentación oficial, no nos hacemos responsables del mal uso.

Ésta es un propuesta sobre de como manejar algún conflicto, problema o inquitud de un Rover

## Referencias

Asociación de Scouts de México. (2023). *Reglamento Scout ASMAC*. ASMAC. https://drive.scouts.org.mx/s/c03KBj14wbujN7V

Asociación de Scouts de México. (2024). *Guía de Scouter de Clan de Rovers*. ASMAC. https://drive.scouts.org.mx/s/nPfaxYwRB4Ryiyw

Asociación de Scouts de México. (2024). *Las Rutas Rover 2024*. ASMAC. https://drive.scouts.org.mx/s/qnisYDHz4TNbDpi

---

## Tecnologías usadas

- [Claude Code](https://claude.com/product/claude-code) 


## Diagrama Manejo de Conflictos

```mermaid
stateDiagram-v2
    state "Un Rover tiene una inquitud" as s0
    state "Expresarlo en el Parlamento" as s1

    state "El tema se da por cerrado" as tc

    state "Buscar directamente a los Consejeros" as bdc
    state "Pedir que se asiente en el acta del Parlamento" as pap

    state "Buscar a los representantes juveniles" as rj

    state "Buscar al Consejo de Grupo" as cg

    state "Buscar instancias superiores" as is
    
    state es_tercera_vez <<choice>>    
    state expresarlo_parlamento <<choice>>

    state buscar_representantes_juveniles <<choice>>

    state tema_resuelto <<choice>>

    state tema_resueltoIS <<choice>>
    
    [*] --> s0
    s0 --> s1
    s1 --> expresarlo_parlamento
    expresarlo_parlamento --> es_tercera_vez : no se resolvió
    expresarlo_parlamento --> tc : se resolvió
    tc --> [*]
    es_tercera_vez --> bdc : es la tecera vez?
    es_tercera_vez --> pap : no es la tecera vez?

    pap --> s1 : volver a llevarlo al parlamento

    bdc-->buscar_representantes_juveniles
    buscar_representantes_juveniles--> rj : no se resolvió
    buscar_representantes_juveniles--> tc: se resolvió
    
    rj --> tema_resuelto
    tema_resuelto --> tc: se resolvió

    tema_resuelto --> cg : no resolvió
    
    cg --> tema_resueltoIS

    tema_resueltoIS --> tc: se resolvió
    tema_resueltoIS --> is: no se resolvió
    
    
```


Por **Instancias superiores** nos referimos a Provincia o Nacional


##### Autora

- Yolanda Castillo