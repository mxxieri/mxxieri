# Una petición, distintas perspectivas / One request, different perspectives

**Representación conceptual simplificada. No es una traza ejecutada ni un mapa exhaustivo de componentes. Las líneas no afirman causalidad.**

```mermaid
flowchart TB
    P["Petición / Request"] --- E["Perspectiva externa / External view"]
    P --- I["Perspectiva interna / Internal view"]
    P --- S["Estado observado / Observed state"]
    E --- H["HTTP 200"]
    E --- B["success: false"]
    I --- R["request_start"]
    I --- C["capability_check · bootstrap"]
    S --- N["Sin cambios ni escrituras registrados / No changes or writes recorded"]
```

Los rótulos de las hojas remiten a OBS-01. La disposición es editorial; no representa duración, orden causal ni una llamada entre componentes. El orden de los dos eventos se consulta en el cuaderno.

**Simplified conceptual representation, not an executed trace.** Lines organize perspectives; they do not establish causality. Leaf labels refer to OBS-01. Layout does not encode timing or a call graph.
