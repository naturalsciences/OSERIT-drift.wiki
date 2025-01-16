# Particle States

Every particle has a state.It is defined in the type [PartMain](main-code/type/PartMain) as an integer. It can take several value:

0. At the sea surface
1. In the water column
2. Chemically dispersed
3. Stranded. The particle has reached a shore
4. At the seabed
5. Out of domain, the particle has reached the outside of the area defined in the largest forcing of the simulation
6. In the atmosphere
7. Dissolved
8. Degraded

The state of the particle is used in many processes, but it is not directly an indication if the particle is drifting or not. For that, see [drift_state](main-code/particle-drift_state)

```mermaid
stateDiagram-v2
    
    surface --> stranded : beaching

    column --> surface : resurfacing

    column --> seabed : cf update_depth
    seabed --> column : resuspension

    surface --> out

    dispersed --> out
    stranded --> out
    seabed --> out
    atmosphere --> out
    column --> out
    dissolved --> out
    degraded --> out
```
