# _**`Definition 1.1`**_


Design a can crushing machine which is **AUTOMATIC** and **PORTABLE** it should be equipped with safety features,  and is reliable, it has storage for the uncrushed and crushed cans.

# _**`Definition 1.2`**_

Design a machine that is **automatic** and **portable** it should be equipped with **safety** features  and is **reliable**,it has **storage** for the uncrushed and crushed cans but the material of the can should be **aluminium** or **tin** and it can crush **only 1 can at a time** and **10 cans in a minute** and should cost **< 5000 ** and machine must be in **blue** colour

# _**`Definition 1.3`**_


 Design a machine that is **automatic**, equipped with safety measures, which is portable and reliable,it has storage for the uncrushed and crushed cans but the material of the can should be aluminium or tin and it can crush only 1 can at a time and 10 cans in a minute and should cost <5000rs and machine must be in blue colour. it has standard parts used in it along with **sensing the presence of can**,it should also **indicate** whether the machine is **on/off** and have **storage/cartridge** for cans with  separate detachable **storage bin for crushed cans**, and should weigh the weight of the crushed can.

# 3.1  SUBSYSTEM 

                          SUBSYSTEM LIST







 Subsystem List
--
SL. No. | Subsystem
|--|------|
1 | Handling System
2 | Indication System
3 | Crushing unit
4 | Storage
5 | Disposal unit







                                INTERACTION DETAILS


Subsystem 1 | subsystem 1 | subsystem 2 | subsystem 3 | subsystem 4
-- | -- | -- | -- | --
Spatial | yes | yes | yes | yes
Data | yes | yes | yes | no
Material | yes | yes | yes | yes
  |   |   |   |  
  |   |   |   |  
Subsystem 2 | Subsystem 1 | subsystem 2 | subsystem 3 | subsystem 4
Spatial | yes | yes | yes | yes
Data | yes | yes | yes | no
Material | yes | yes | yes | yes
  |   |   |   |  
Subsystem 3 | Subsystem 1 | Subsystem 2 | subsystem 3 | subsystem 4
Spatial | yes | yes | yes | yes
Data | yes | yes | yes | no
Material | yes | yes | no | no
  |   |   |   |  
Subsystem 4 | Subsystem 1 | Subsystem 2 | Subsystem 3 | subsystem 4
Spatial | yes | yes | yes | yes
Data | no | no | no | no
Material | no | yes | yes | yes


# 3.2 IDENTIFYING CLIENT`S OBJECTIVE 

## Identifying Client`s Objective

| Sl.no |   Functions from User perspective   |    Functions from designer perspective  |
|-----------|----------------------------------------|-------------------------------------------|
|   1   |   Crush the can   |  Hold the can   |
|   2   |   Automatic       |  Sense the can   |
|   3   |   Portable      |  storage availability |
|4|  - | Move to dispenser|
|5| - | Power supply indicator|
|6|-| Safety  |
| 7| -| Portability |
|8|-|Automatic |
|9|-| Easy to use |
| 10|-| Indicate process initiation|
|11|-|Indicate process completed | 




## Objective Constraints and Function


|  OBJECTIVE |  CONSTRAINTS |  FUNCTION |
|------------|------|-----| 
|automatic| aluminium tin cans| sensing of can|
|equipped with safety features| only 1 can can be crushed at once |has a storage|
|portability| blue colour for the machine| storage for crushed cans|
| use of standard parts| 10 cans can be crushed under a minute| indication|
| reliablity| cost < 5000| move crushed cans to disposal unit|
|----------|---------| weigh the crushed cans|


