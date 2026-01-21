# Impact-of-PV-STATCOM-on-Transmission-Line-Protection

This project investigates the impact of PV-STATCOM (Photovoltaic Static Synchronous Compensator) on the distance protection of transmission lines in modern power systems.
With increasing penetration of photovoltaic (PV) systems, traditional protection schemes face challenges due to altered fault currents and impedance characteristics. This work evaluates how repurposing PV inverters as STATCOMs affects relay accuracy, voltage stability, and fault detection.

The study is implemented on a modified IEEE 9-bus power system and analyzed through detailed time-domain simulations in PSCAD/EMTDC.

⚙️ System Description

  Test System: Modified IEEE 9-Bus Network
  
  PV Integration: 80 MW PV plant connected at Bus-5
  
  Operating Modes:
  
    P-Mode: PV delivers active power to the grid
    Q-Mode: PV operates as STATCOM, providing reactive power support
    
  Protection Scheme: Distance relay with Mho characteristic
  
The PV inverter operates in a dual-function mode, supplying active power during daytime and switching to reactive power compensation during low or zero irradiance conditions.

🛡️ Protection Scheme Implemented

The distance protection algorithm consists of:

1. Signal Processing Module
   
     FFT-based extraction of fundamental voltage and current components
     Positive, negative, and zero-sequence component calculation
   
2. Distance Relay Logic
   
     Impedance (R–X) calculation using phase and sequence quantities
     Zone-based fault detection (Zone-1, Zone-2, Zone-3) using Mho relay characteristics
     Trip signal generation when impedance enters the protection zone
   
🔍 Fault Analysis

  The system is tested under triple line-to-ground (LLLG) faults at different locations:
    Zone-1: Near-end faults
    Zone-2: Mid-line faults
    Zone-3: Far-end faults
    
  Observations:
  
    Without PV-STATCOM:
    
      Impedance trajectories are scattered and unstable, increasing the risk of relay misoperation.
      
    With PV-STATCOM (P-Mode):
    
      Moderate improvement in relay behavior due to active power injection, but limited voltage support during faults.
      
    With PV-STATCOM (Q-Mode):
    
      Significant improvement in voltage stability, well-contained impedance trajectories, and enhanced relay selectivity.
      
📊 Key Results

  Improved voltage stability during fault conditions
  
  Enhanced distance relay accuracy and selectivity
  
  Better impedance trajectory confinement in Q-mode
  
  Demonstrated cost-effective use of existing PV inverters as STATCOMs
  
🧠 Key Learnings

  PV-STATCOM significantly influences distance protection behavior
  
  Reactive power support (Q-mode) is critical for reliable protection
  
  Inverter-based resources must be considered while designing modern protection schemes
  
  
🛠️ Tools & Technologies

  PSCAD/EMTDC
  
  Power System Protection
  
  FACTS Devices (STATCOM)
  
  FFT & Sequence Component Analysis
  
  Distance Relay (Mho Characteristic)
  
  
📚 Reference

  This project is based on an IEEE-style research study on PV-STATCOM and transmission line protection.




