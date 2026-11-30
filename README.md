# EXP-3-CHARACTERISTICS-STUDY-OF-METAL-OXIDE-SEMICONDUCTOR-FIELD-EFFECT-TRANSISTOR-MOSFET-
1. AIM
To simulate the drain and transfer characteristics of a MOSFET using LTspice software and to determine its drain resistance and transconductance.
2. APPARATUS / SOFTWARE REQUIRED
•	PC/Laptop
•	LTspice simulation software
•	MOSFET device/model
•	DC voltage sources
•	Voltage/current probes
3. THEORY
3.1 Transfer Characteristics
In MOSFET applications, the input signal is the gate-to-source voltage VGS and the output is the drain current ID. The ability of a MOSFET to amplify the signal is given by the output/input ratio called transconductance.
Transconductance:
gm = dID / dVGS    (with VDS kept constant)
The transfer characteristic represents the relationship between ID and VGS for a constant VDS.
3.2 Drain Characteristics
A MOSFET operates in three regions:
1.	Cut-off region
2.	Linear/Ohmic region
3.	Saturation region
Cut-off Region: The MOSFET is in cut-off when VGS < VT. The drain current is approximately zero.
Linear Region: The MOSFET operates in the linear region when VGS > VT and VDS < (VGS − VT).
Saturation Region: The MOSFET operates in saturation when VGS > VT and VDS ≥ (VGS − VT).
Drain resistance is obtained from the slope of the drain characteristic:
rd = dVDS / dID    (with VGS kept constant)
4. CIRCUIT DIAGRAM
A. Transfer Characteristics – Connect the MOSFET circuit in LTspice. VGS is varied while maintaining a constant VDS, and the corresponding ID is observed.
<img width="1920" height="1016" alt="IMG_20261130_075842" src="https://github.com/user-attachments/assets/c4ea0f4c-719d-4067-8892-9f5600fbfaec" />

B. Drain Characteristics – Connect the MOSFET circuit in LTspice. VDS is varied for different constant values of VGS, and the corresponding ID is observed.
<img width="1904" height="984" alt="IMG_20261130_075937" src="https://github.com/user-attachments/assets/ec05352e-4de9-4edb-b025-81e25c375dbd" />

5. PROCEDURE
A. Transfer Characteristics
4.	Connect the MOSFET circuit as per the circuit diagram in LTspice.
5.	Set the required VGS and VDS values.
6.	Set the required DC sweep parameters and secondary values.
7.	Place the voltage/current probe at the required terminal of the MOSFET.	
10.	Run the simulation.
11.	Observe and plot the relationship between ID and VGS.
12.	Determine the transconductance gm from the slope of the transfer characteristic.
B. Drain Characteristics
13.	Connect the MOSFET circuit as per the circuit diagram in LTspice.
14.	Set the required VGS and VDS values.
15.	Set the required DC sweep parameters and secondary sweep values.
16.	Place the voltage/current probe at the required terminal of the MOSFET.
17.	Run the simulation.
18.	Observe and plot the relationship between ID and VDS for different values of VGS.
19.	Identify the cut-off, linear and saturation regions.
20.	Determine the drain resistance rd from the slope of the drain characteristic.
6. OBSERVATION
A. Transfer Characteristics
S. No.	VGS (V)	VDS (V)	ID (mA)
1			
2			
3			
4			
5			
6			
7			
8			
Graph: Plot ID vs. VGS for constant VDS.
B. Drain Characteristics
<img width="1920" height="1020" alt="IMG_20261130_075852" src="https://github.com/user-attachments/assets/fee26412-7393-43ac-b11d-9394f75e5779" />
OUTPUT
<img width="1920" height="1012" alt="IMG_20261130_075949" src="https://github.com/user-attachments/assets/81919654-a51f-483f-a6d5-d15b50d4b34c" />

S. No.	VDS (V)	VGS (V)	ID (mA)
1			
2			
3			
4			
5			
6			
7			
8			
Repeat the observation for different constant values of VGS.
Simulation Results

 ID vs. VDS for different values of VGS.



8. CALCULATIONS
Transconductance:
gm = ΔID / ΔVGS
Therefore,  gm = __________________ S
Drain Resistance:
rd = ΔVDS / ΔID
Therefore,  rd = __________________ Ω
9. RESULT
Thus, the drain and transfer characteristics of the MOSFET were simulated using LTspice. The values of transconductance (gm) and drain resistance (rd) were determined from the respective characteristics.
gm = __________________ S
rd = __________________ Ω
10. PRECAUTIONS
•	Check the MOSFET terminal connections before starting the simulation.
•	Use appropriate voltage sweep limits.
•	Keep VDS constant while obtaining transfer characteristics.
•	Keep VGS constant for each drain-characteristic curve.
