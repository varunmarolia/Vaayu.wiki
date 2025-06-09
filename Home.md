Welcome to the Vaayu wiki!

# Functional requirements
- [x] Implement Heat recovery ventilation using off the shelf available resources
     - Two way/reversible, low noise, speed controlled DC fan that works in low ( > 0 'C) temperature
     - fan capacity should be enough to have fresh air for 2 adults.
- [x] Retro fit. The HA must fit inside a 100mm ID (OD 103mm) PVC pipe. The pipe is rolled into 15 mm thick wall insulation. Minimum ventilation hole in the wall is therefore 130mm.
- [x] Changeable filters for clean air using off the shelf filters 
- [x] Defrosting capability using onboard heater
- [x] follow common EU standards for ventilation system
- [x] 3D printable and injection moldable plastic design
- [x] water resistant / avoidance design
- [x] Smart thing, IoT capable using project Akashvani1
- [x] Easy access push buttons for setup and system reset
- [x] clear indication (wide angles) for system status and mode of operation
- [x] Easy assembly 
- [ ] filter change indication ?
    - Can I deduce the airflow changes using Tachometer feedback and PWM signal input ?
    - Should there be a way to let system know that air filters have been changed ?
 
- The system must have three different modes of operation that can be configured using onboard push button
    - [x] OFF mode. The ventilation is OFF i.e. heater and fan off
    - [x] Inlet only mode. i.e. the fan would transfer clean/filtered air from outside to inside the room
    - [x] Auto mode. i.e. based on temperature of heat accumulator and room temperature the system decide the mode of operation.

- [x] A soft reset push button that would reboot the system.

# Electronics design requirements
- [x] Two boards design for easy maintenance 
   1) Controller board. Includes the Akashavani1 module with all the electronic drivers, push buttons and LEDs
   2) Power supply SMPS board. i.e. Can be changed if it were to malfunction or require less or more power
- [x] push in or screw terminal blocks for connections
    - 2 pins 12volt and GND 
    - 4 pins Fan connections Supply, GND, PWM, Tachometer
    - 2 pins polyimide Heater
    - 2 pins NTC for HA
- [x] UART pins for control debug and may be firmware upload over UART
- [x] 5 x 2 pin small JTAG header for SWD + SWO for board debugging and flashing
- [x] Support for 2.4GHz wireless communication
- [ ] Support for Sub GHz wireless communication ?
    - Find/design a good place to put the Sub GHz antenna
- LEDs and Push buttons
    - [x] 1 x Bi-color led for showing different operation mode.
        - LED off for OFF mode
        - LED green for Inlet mode
        - LED Yellow for Auto mode
    - [x] 2 x Push buttons for mode and System Reset 
 
## Electronics Calculations

# Mechanical design requirements
## Fan selection and calculation
 - A reversible, low noise and speed controllable fan with working voltage 12. What should be the minimum airflow
-------------
### Facts
 - An average adult requires 
    - 19.3 liters/minute  = 0.0193 m3/minute for light work 
    - 40 liters/minute  = 0.04 m3/minute for moderate work
    - 59.2 liters/minute  = 0.06 m3/minute for heavy work
 - This means per adult we would need at least 0.06 m3/minute (assuming higher side) air exchange
 - **Ventilation standard (EU and ASHRAE) suggest to have 0.6 m3/minute per adult (10 liter/second/adult) air flow to have oxygen and remove VOCs and CO2, which is 10 times the air intake of heavy work for single adult.**  
 - The recommended air change rate is of 4 to 6 air change/hour for general spaces as per [engineering toolbox](https://www.engineeringtoolbox.com/air-change-rate-room-d_867.html).
--------------
### Assumption
 - The amount of air require for one adult is 0.6 m3/ minute (from ventilation standard EU and ASHRAE). For 2 adults it is 1.2 m3/minute
 - for 3 x 3 x 3 meter = 27 m3 room the minimum air exchange would be,
   Air supply rate = Air change rate * Room volume
   For 4 air changes per hour this is (4 * 27)/60 = 1.8 m3/minute 
`Best fan for given constraint I could find is Sanyo Denki America Inc.'s MFG#: 9RF0912P1H001` [fan axial](https://www.digikey.com/en/products/detail/sanyo-denki-america-inc/9RF0912P1H001/7101919?s=N4IgTCBcDaIJwCUBiAGOBGMAFdAJFK6IAugL5A)

## HA (Heat Accumulator) Design thoughts and physics
### Purpose of an HA
In order to perform HRV I need something that could store heat that can be extracted later on. Available HRV in the market uses alumina ceramic HA. From manufacturing point of view this is the better choice but for DIY I don't see how it could be made at home with required amount of precision. 
  
### Constraints and requirements
- [x] Must fit in 100mm ID pipe with length < wall length - 10 cm
- [x] Must be able to make using off the shelf materials
- [x] Must be able to modify length, shape and size as per need
- [x] weather resilient
- [x] easy to maintain i.e. clean and possibly wash
- [x] easy to install and remove
- [x] embedded air filters that can be easily replaced
- [x] embedded heater for defrosting and initial heating
- [x] embedded NTC for measuring temperature of the HA

### Material
- The thermal conductivity and specific heat capacity of alumina ceramic is 12 to 38.5 W/(m.K) and 421 - 955 J/(kg.K). Compare this with aluminum the thermal conductivity is 205-237 W/(m.K) and specific heat capacity is 900 J/(Kg.K). Clearly the thermal capacity of alumina is higher and conductivity is low. This means it takes longer to heat/cool the HA block made out of alumina ceramic and it stores more energy in smaller size than aluminum.
- Aluminum has much higher thermal conductivity. meaning it will heat and cool(i.e. heat cold air) much faster.
- Best off the shelf material I could find was aluminum pipe of 6 mm OD and 4mm ID diameter that can be cut to specific length cheaply available pipe cutter. 
- HA made out of aluminum pipes has to be bigger than it's alumina ceramic counter part as the specific heat capacity of alumina ceramic is higher than aluminum.
- So the questions are, how big the HA should be? What shape ? What type of heater and temperature sensor? where to install them?

### calculations

***
### Facts
- An aluminum pipe of 6mm OD and 4MM ID having length of 150mm, weighs around 5.83 grams
- There are 3 ways heat can be transferred, Conduction, Convection and Radiation. For this application I do not see radiation playing out anyway (except may be in minor heat losses). The conduction heat transfer would happen between heater and aluminum pipes and in-between pipes. The convection heat transfer would happen from turbulent air flow from FAN.
- In order to achieve maximum heat transfer via conduction from heater and convection through air, aluminum pipes are arranged in hexagonal pattern where each pipe is in contact with another 6 pipes around it.  
- In order to fit this structure in the 100mm ID pipe, total of 211 pipes are required (calculated practically in fusion360). **Total weight of the aluminum block would be 211 * 5.83 grams = 1.23 Kg**
- The steady state temperature of the aluminum block without heater or Fan would lay somewhere between(median) Room temperature and outside temperature. During Winter time the temperature outside could go as low as -20 'C but the room temperature would stay somewhere between 18 to 20 'C because of the heat exchangers. This means the minimum temperature the aluminum should go is -2 'C. This effect is result of temperature stacking and pressure difference cause by hot(inside) and cold(outside) air which would cause natural air exchange between the room and the outside atmosphere. 
***

### calculation of Conductive Heat transfer using heater via 
- In order to heat the block using only the 10watt heater to raise the temperature by 10 degrees Celsius how much time will be required ?
    - `Time t (seconds) = Mass(Kg) x Specific heat capacity (J/kg.K) x Delta T (K) / Power(watt)`
    - It takes > 1107 seconds = 18.45 minutes to make a difference of 10 degrees
 
### calculation of Convective heat transfer
- same equation `Time t (seconds) = Mass(Kg) x Specific heat capacity (J/kg.K) x Delta T (K) / Power(watt)` will apply but need to find Watt or Heat transfer rate(W) through convection.
- using newtons law of cooling `Q (Heat transfer rate Watt) = h (convection heat transfer co-efficient) x A (Surface area) x DeltaT(temperature difference of HA and RT)`
- To find h I can use `h = C x V^n` V = air velocity while C and n are empirical constants. for air they are 5.7 and 0.8 accordingly.
- To calculate air velocity in the 100 mm ID pipe and fan air volume rate of 1.2 m3/minute using ` V (air velocity) = Q (Volumetric flow rate) / A (cross sectional area)`for 100 mm  diameter, cross-sectional Area = pi . r ^ 2 = 0.00785 m^2 and Velocity  = 0.02 / 0.00785 = 2.55 m/s
- Since the aluminum HA along with air filters will also act as resistance to air flow lets half the air speed for better estimation = 1.25 m/s
- h is approx. = 5.7 x (1.25) ^ 0.8 = 7.2 W/m2.K
- Surface area A for 400mm ID and 211 pipes would be L . 2 . pi . r  . 211 = 0.15 x 2 x 3.14 x 0.002 x 211 = 0.4 m2
- Plugin all values with deltaT(difference between HA and RT) of 10'C Q = 7.2 x 0.4 x 10 = 28.8 Watt
- time = 1.23 x 900 x 10 / 28.8 = 6.4 minutes 
- In a nut shell it looks like longer the tubes are, higher the mass and total surface area which leads to higher heat transfer and lower heating time. Is that correct ? That sounds counter intuitive as it should take more thermal energy to heat the higher mass to achieve the same temperature difference due to higher heat capacitance ! Obviously surface area increases and therefore better heat transfer which offsets the heat required due to increased mass by some margin ! 