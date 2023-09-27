# Trade-off Parameters

These following trade off parameters are for the Connector to Connector Interface. They have an associated weight as well, which we decided at the 9/22/23 meeting and refined at the 9/26/23 meeting. Since this is an ongoing process it may change further. The official documents can be accessed through the Microsoft Teams Channel under Files->Trade Studies.

| **Parameter** | **Weight** |
|---------------|------------|
| Cost          | 3          |
| Complexity    | 1          |
| Leakage       | 2          |
| Durability    | 2          |
| Material      | 1          |
| Ergonomics    | 3          |
| Tolerance     | 2          |

Originally, Temperature Resistance and Material were included. We felt that these were related to each other, and that type of material we choose deserves its own trade study. 

# Trade Table Calculations

After doing some research, on the different types of connector to connector interfaces, we scored them out of 5. A 5 denotes that this connector to connector interface performs well in the category while a 1 means this it performs poorly. The higher the total score, the better that particular connector performs across all categories.  

| Rel. Weight    | 3    | 0        | 1          | 2       | 2          | 1        | 3          | 2         |       |
|----------------|------|----------|------------|---------|------------|----------|------------|-----------|-------|
| Mechanism type | Cost | Temp res | Complexity | Leakage | Durability | Material | Ergonomics | Tolerance | Total |
| Twist & lock   | 2/5  | 3/5      | 3/5        | 4/5     | 5/5        | 5/5      | 5/5        | 3/5       | 75.0% |
| Lever          | 5/5  | 3/5      | 4/5        | 2/5     | 2/5        | 5/5      | 5/5        | 2/5       | 72.9% |
| Latching       | 4/5  | 3/5      | 5/5        | 4/5     | 2/5        | 5/5      | 2/5        | 4/5       | 68.6% |
| Bayonet        | 1/5  | 1/5      | 0/5        | 5/5     | 0/5        | 5/5      | 1/5        | 0/5       | 30.0% |


# Types of Connector to Connector Interfaces
We decided to research 4 types of Connector to Connector Interfaces based on a [Florida State University](https://web1.eng.famu.fsu.edu/me/senior_design/2022/team513/files/SDT513210917EvidenceManual-1.pdf) research paper. These are Latch Sealing, Lever Lock, Bayonet, and Twist and Lock.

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

Cryogenic bayonets are essentially way to vacuum insulate the contents of a pipe without requiring a separate exterior pipe enclosure under vacuum. They use concentric tubes with a gap that acts as a vacuum insulation lining when connected. They are often very long to provide thermal isolation from the room temperature end of the joint, and reduce heat leak.They are somewhat orientation sensitive as the only thing keeping liquid from moving into the vacuum channel is gravity.

[[https://github.com/IEEE-Robotics-Club/NASA-Minds-2024/blob/main/wiki-images/Bayonet.png|alt=Bayonet]]

### Cost
$1000 according to CryoWorks’ website

### Complexity
Cryogenic bayonet connectors are mechanically very simple, requiring few moving parts.
However, the need for a vapor column/partial isolation vacuum inside the gap between the
inner and outer bayonets, as well as the very long inner tubing makes them difficult to
machine. They also require careful positioning relative to the body of fluid to prevent liquid
from rising into the vacuum gap, as well as upright orientation.

### Leakage
They require O rings to establish proper seals. The inherent need for a column of vapor
means a small amount of leakage. While they are meant to promote thermal insulation by
protecting from the ambient temperature with a small amount of vapor, in space, most of
the temperature increase will be due to heat transfer between the metal components. The
de-mating process is also often quite complex, but does prevent most contamination

### Durability
They are designed to be durable, but the long connection interface leaves vulnerability to dust
buildup, and the tight tolerances could result in interference problems at high temperatures.
This could potentially be alleviated using a wider gap and O-rings.

### Ergonomics
It could be quite difficult to properly align the long tubing in space, especially with the
required tight diameter tolerances imposed on bayonet fittings

### Tolerance
Tolerancing is very strict on cryogenic bayonets due to the requirement of a partial vacuum to be
held in the gap between male and female connectors.

## Twist and Lock

This Twist and Lock design is based on a [cryogenic dry disconnect](https://www.canadagaslng.com/media/6513/cryogenic-dry-disconnect-safety-breakaways_0.pdf) design from Dixon.

[[https://github.com/IEEE-Robotics-Club/NASA-Minds-2024/blob/main/wiki-images/Twist%20and%20Lock.png|alt=Twist and Lock]]

### Cost
Very expensive depending on size: $2,100- $11,000 

### Complexity
Decently complex, as several mechanical elements must be present.

### Leakage
Highly leakage resistant, as the valves open when locked together, and close then they are separated from each other. This eliminates any danger from any spill of cryogenic fluids. 

### Durability
It is a single action, so there is high lifecycle count. 

### Ergonomics
This Dry Disconnect Coupling can be pushed and twisted easily.  

### Tolerance
