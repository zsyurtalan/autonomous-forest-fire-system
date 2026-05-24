\# Autonomous Forest Fire Management System



A NetLogo-based multi-agent simulation of autonomous wildfire detection and suppression.



\## Features



\* Scouter agents for fire detection

\* Ground firefighting units with water limitations

\* Wind-dependent asymmetric fire spread

\* Multiple tree types with different fire resistance

\* Dynamic fire propagation

\* Base refill system

\* Success/failure evaluation metrics



\## Agent Types



\### Scouters



\* Detect fires within vision radius

\* Broadcast fire coordinates

\* Remain near active fires



\### Ground Units



\* Carry limited water supply

\* Extinguish fires

\* Return to base for refill

\* Avoid collisions



\## Forest States



| Color  | Meaning               |

| ------ | --------------------- |

| Green  | Healthy tree          |

| Red    | Burning               |

| Orange | Burning for long time |

| Yellow | Extinguished          |

| Black  | Burned completely     |



\## Simulation Parameters



\* number-of-scouters

\* number-of-units

\* fire-spread-rate

\* wind-direction

\* max-water

\* unit-speed

\* scouter-speed



\## Interesting Findings



\* Wind dramatically increases spread rate

\* Pine forests burn faster than oak forests

\* Too few units causes inevitable collapse

\* Corner fires are harder to suppress due to travel distance



\## Screenshots



\### Interface



!\[Interface](screenshots/interface.png)



\### Simulation Example



!\[Simulation](screenshots/simulation1.png)



\## Requirements



\* NetLogo 6.x



\## Author



Zeynep Sıla Yurtalan



