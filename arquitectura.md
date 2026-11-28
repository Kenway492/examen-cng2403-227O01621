# Arquitectura propuesta en clúster

```mermaid
flowchart TB
  U[Usuarios] --> S[Service: balanceador de tráfico]
  subgraph CP[Plano de control]
    API[API server / scheduler / controller / etcd]
  end
  S --> R1 & R2 & R3
  subgraph N1[Nodo de trabajo 1]
    R1[Réplica 1]
    R2[Réplica 2]
  end
  subgraph N2[Nodo de trabajo 2]
    R3[Réplica 3]
  end
  API -. administra .-> N1
  API -. administra .-> N2
```

## Esquema en texto

```
           Usuarios
              |
      [ Service (reparte tráfico) ]
        |        |         |
  +-----+--------+--+   +--+-------------+
  | Nodo 1          |   | Nodo 2         |
  | [R1]  [R2]      |   | [R3]           |
  +-----------------+   +----------------+
        ^ Plano de control (API, scheduler, etcd) ^
```

## Falla de un nodo
Si el **Nodo 1 falla**, el plano de control detecta que R1 y R2 no están disponibles y el scheduler las
reubica en el **Nodo 2**, que tiene capacidad libre. El Service solo envía tráfico a réplicas sanas.

```
  Nodo 1 (CAÍDO)          Nodo 2
  [R1 x] [R2 x]    -->    [R3] [R1'] [R2']   (réplicas reprogramadas)
```
Se mantienen tres réplicas y el servicio sigue disponible.
