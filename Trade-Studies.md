# Connector to Connector Interface Design Trade Offs

These following trade off parameters are for the Connector to Connector Interface. They have an associated weight as well, which we decided at the 9/22/23 meeting and refined at the 9/26/23 meeting. Since this is an ongoing process it may change further. The official documents can be accessed through the Microsoft Teams Channel under Files->Trade Studies.

| **Parameter** | **Weight** |
|---------------|------------|
| Cost          | 3          |
| Complexity    | 2          |
| Ergonomics    | 3          |
| Durability    | 2          |
| Complexity    | 2          |
| Tolerance     | 1          |

Originally, Temperature Resistance and Material were included. We felt that these were related to each other, and that type of material we choose deserves its own trade study. 

We decided to research 4 types of Connector to Connector Interfaces based on a [Florida State University](https://web1.eng.famu.fsu.edu/me/senior_design/2022/team513/files/SDT513210917EvidenceManual-1.pdf) research paper.

## Latch Sealing
Latch Sealing uses a stainless-steel circular centering ring piece with an 0-ring made of viton or other material and has an outer circular ring with a latch that locks the two ends together with the centering ring and gasket between allowing for sealing. Material apart from o-ring would be stainless steel and consistent throughout to maintain commonality for change due to environment.

[[https://github.com/IEEE-Robotics-Club/NASA-Minds-2024/blob/main/wiki-images/Latch%20Seal.png|alt=Latch Seal]] 

### Cost  
Latches themselves 4-36$ mostly stainless steel 

### Complexity 
Low complexity with different types of connectors including latches, latch u connectors, male/female connector. 

### Leakage 

### Durability
Long lasting if stainless steel. Corrosion does not occur as there is a lack of oxygen.  

### Ergonomics
Very feasible for an astronaut to attach/detach.  

### Tolerance 

## Lever Lock
The Lever Lock design has two levers that attach to the opposite side of the connection with an O-ring between them to supply a seal allowing for fluid transfer after pulling the levers towards the connection to apply pressure and lock in place. This will have ability for quick release in case of issues with fluid or functionality of the connector or piping attached. The figure below shows the basic design of the Lever Lock fitting.  

[[https://github.com/IEEE-Robotics-Club/NASA-Minds-2024/blob/main/wiki-images/Lever%20Lock.png|alt=Lever Lock Connector]]

### Cost 

The Lever Lock’s Simplicity makes it a low-cost solution, as there are only four main components: The Male and Female Connectors, the Locking Ring, and the O-Ring. Preliminary pricing puts these connectors in the $30-$350 range for the Commercial Off the Shelf Solutions.  

### Complexity 

The Lever Lock is a low-complexity solution to fitting two connections, as the pressure on the locking mechanism is what makes the connection seal.  

### Leakage 

The O-Ring must have a perfect seal for leakage not to occur.  

### Durability 

The Lever lock is not a super durable design. In the event the exposed lever is damaged, the entire seal could be un-unmated. Furthermore, if the lever is vibrated or exposed to a sharp physical impulse force, it may un-latch itself.   

### Ergonomics 

The Lever Lock is very ergonomic, as the mechanism can be designed to quickly and easily connect and disconnect. The lever itself would be easy to use when your hand is restricted by gloves, as the grip strength is not as relevant as the lever force.  

### Tolerance 

Tolerating would have to be quite tight on the Lever lock. The housing in which the O-ring sits would have little room to thermally expand and contract without either putting extra force on the O-Ring, or creating extra space that causes the seal to fail.  

## Bayonet
## Twist and Lock

