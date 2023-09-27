# Connector to Connector Interface Design Trade Offs

These following trade off parameters are for the Connector to Connector Interface. They have an associated weight as well, which we decided at the 9/22/23 meeting and refined at the 9/26/23 meeting.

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
## Latch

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

