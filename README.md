# Name

Geometry-based kinetic simulation of DNA-nano/microparticle motor
https://github.com/TakanoriHarashima/DNA_nano-microparticle_motor_simulation_GillespieAlgorithm//blob/main/DNAmotor_simulation_Gillespie_AdaptiveField_v11.02.py

# Manuscript

Takanori Harashima, Artificial DNA-nano/microparticle motors: Factors governing speed, run-length, and unidirectionality revealed by geometry-based kinetic simulations (under revision)

# Features

Details of the algorithm and description of the simulation parameters are referred in the manuscript. First, a two-dimensional pixel matrix was defined to model the RNAs on the glass surface. Pixel size was normalized by the DNA density on the AuNP. RNAs were randomly distributed with a ratio of the RNA density to the DNA density. Reaction at a single RNA site is assumed to contain three sequential elementary steps: DNA/RNA hybridization, RNase H binding to DNA/RNA duplex, and RNA hydrolysis. The reaction proceeds within the accessible area of DNA with the radius of 28.0 nm. Rate constants of the three elementary steps, konDNA/RNA, k E, and kcatE are the simulation parameters. Simulation steps proceeded in units of reaction events. The reaction site and time step is determined based on Gillespie algorithm. Constraint of the motor position was considered by introducing mobile region of each DNA/RNA hybrid (25.2 nm). The motor position was determined randomly within the region where all mobile regions overlap. Unless all mobile regions overlapped, the motor position was fixed. 

# Environment Tested
  - Windows 10 Pro  
  - Anaconda 3  
  - python 3.9  
  - Spyder IDE 5.4.1  
  - ffmpeg 4.2.3  

(Non-standard hardware is not required.)  

# Requirement
Python packages
| Package  | Version |
| ------------- | ------------- |
| pandas  | 1.4.4  |
| numpy  | 1.21.5  |
| scipy  | 1.9.1  |
| opencv-python  | 4.7.0.68  |
| matplotlib  | 3.5.2  |
| psutil  | 5.9.0  |
| glob2  | 0.7  |

# Installation Guide
Whole installation procedure typically takes ~1 hour on a normal desktop computer.  
**1. Install Anaconda:**  
  - https://www.anaconda.com/download

**2. Open Spyder:**  
  - To run the bundled version of Spyder after installing it with Anaconda, the recommended method on Windows is to launch it via the Start menu shortcut. On other platforms, open Anaconda Navigator, scroll to Spyder under Home and click Launch.
  - https://docs.spyder-ide.org/current/installation.html

**3. Install required python modules:**  
  - Download requirements.txt from Github.  
  - Open a console and install required python modules.  
    ```pip install -r requirements.txt```
    
**4. Run the simulation:**  
  - Download 	***DNAmotor_simulation_Gillespie_AdaptiveField_v11.02.py*** from Github.
  - Spyder -> File -> Open -> Select DNAmotor_simulation_Gillespie_v03.py
  - Set parameters.
  - Run File (push F5 key) and simulation starts.


Here is the typical parameter set for the simulation.  
```
####################################################################################
# Geometric parameters (Fixed parameters)
particle_size = 100                    # Diameter of AuNP [nm]
r_particle = particle_size / 2         # Radius of AuNP [nm]
RNA_density =0.022                     # Surface density of RNAs on substrate[molecules/nm2]
DNA_density =0.10                      # Surface density of DNAs on AuNP [molecules/nm2]
##############################################################################
```
```
# Basic parameters
globalfol = r'Directory\to\perform\DNAmotor\simulation'
date = 'DATE'
RNA_size = 600                        # Full range of RNA substrate (px)  (default:2000)
tmax_simu = 100000                     # Uplimit for simulation (sec)  (default:100000)
N_simu = 50                             # Nunber of trajectory generate (default:5)
frame_per_event = 10000               # Span frame to check the progress of simulation (default:1000)
foli=1                              # ID of the condition of kinetic parameters (default:0)
# Kinetic parameters
khyb_list = np.array([0.8])                  # DNA/RNA Hybridization rate [s-1]
konE_list = np.array([1.0]) *10**6           # RNase H binding rate [M-1 s-1]
kcat_list = np.array([3.0])                    # RNA hydrolysis rate [s-1] 
RNaseH_list = np.array([36,144,360,720,1440,3600,7200])                 # RNase H condition [nM]
#######################
SIMULATION = True # Run the new simulation
SUMMERIZE = True # Output rough summary of the simulation
```
  
# Author

* Dr. Takanori Harashima
* Institute for Molecular Science, National Institutes of Natural Sciences, Okazaki, Aichi 444-8787, Japan
* harashima@ims.ac.jp

# License

Our simulation code used in this study is provided under the MIT License.

