# Introduction

Mercury contamination in water poses severe health risks, including kidney damage and neurological disorders due to its toxic nature and bioaccumulation in the food chain. 

Traditional detection methods, such as Atomic Absorption Spectroscopy (AAS), Inductively Coupled Plasma Mass Spectrometry (ICP-MS), and Atomic Fluorescence Spectroscopy (AFS), are accurate but have significant limitations. They require complex sample preparation, expensive equipment, and trained personnel, making them inaccessible for rapid, on-site detection, particularly in developing regions. 

Furthermore, mercury's impact on the environment is profound, affecting aquatic ecosystems globally. The contamination is especially problematic in regions with high industrial activity and artisanal small- scale gold mining, where mercury is often released into water bodies. Therefore, there is a critical need for a detection system that is both effective and accessible.

# New Mercury Detection System

To address these challenges, a novel, cost-effective smartphone-based mercury detection system utilizing a plasmonic colorimetric assay has been developed. 

This method detects mercury in water samples by utilizing gold nanoparticles (Au NPs) that change color in the presence of mercury (II) ions. The system's mobile application calculates and displays the mercury concentration based on the captured images, providing immediate results suitable for on-site detection.

The design of the opto-mechanical attachment used with the smartphone, as shown in Figure 1, includes two LEDs (523 nm green and 625 nm red) powered by button cells, illuminating the sample and control solutions placed in cuvettes. The transmitted light through these cuvettes is captured by the smartphone camera through an external lens, which ensures uniform illumination and accurate imaging. This attachment is lightweight and integrates seamlessly with the smartphone, enabling portable and convenient mercury detection.



<img width="650" alt="Screenshot 2024-11-08 at 5 59 25 PM" src="https://github.com/user-attachments/assets/8e582961-83ab-47bb-a9a0-c023c06fc229">



The system employs a dual-color dual-cuvette colorimetric detection method, utilizing two light sources: a green LED at 523 nm, which serves as a stable reference, and a red LED at 625 nm, significantly affected by the aggregation of Au NPs. The green LED illuminates the bottom half while the red LED illuminates the top half of each cuvette, preventing crosstalk between the lights. 

This dual-light-source approach enhances the accuracy and sensitivity of the detection by minimizing errors and effectively distinguishing between the sample and control signals. This setup enables a two-color ratiometric method, where the green and red transmission signals are compared to quantify mercury concentration.



## Mechanism of Mercury Detection


The schematic, in Figure 2a, shows how mercury (II) ions (Hg2+) cause the aggregation of gold nanoparticles (Au NPs) in the presence of NaCl, leading to a color change used for detection. 

Initially, aptamers bind to mercury(II) ions (Hg²⁺) present in the water sample, leaving the Au NPs exposed. In the presence of sodium chloride (NaCl), the exposed Au NPs aggregate due to the ionic interactions. This aggregation process induces a visible color change from red to blue or purple. The color changes are used to quantify the mercury concentration in parts per billion (ppb). 



<img width="363" alt="Screenshot 2024-11-08 at 6 04 35 PM" src="https://github.com/user-attachments/assets/676b4b27-08a1-4145-ae82-e684fd289430">



The captured image on a smartphone under dual-wavelength illumination is shown in Figure 2b, where the control (Ctrl) and sample cuvettes are illuminated by red (625 nm) and green (523 nm) LEDs. The distance between the illumination spots ensures accurate measurement. 

The image processing steps are detailed in Figure 2c, where the application separates the red and green channels to compute the green-to-red (G/R) ratio, normalizing the sample signal (G/R_S) against the control signal (G/R_C) to quantify mercury concentration. This dual-color approach enhances the accuracy and sensitivity of mercury detection.


# Application Interface and Functionality

The smartphone application offers a user-friendly interface for conducting mercury detection tests and viewing results. Users can start a new test, calibrate the device, view contamination maps, and access instructions from the main menu. 

The application guides users through capturing a transmission image of the sample and control cuvettes using the attached optical reader. It processes the image to compute green-to-red signal ratios, converting these ratios into mercury concentration levels using a pre-stored calibration curve. 

Results are displayed on the screen and stored with time stamps and GPS coordinates for detailed tracking. Users can upload results to a secure server for spatiotemporal mapping, showing variations in mercury levels across different locations and times. The application's main menu, calibration, image processing, result display, and mapping features are illustrated in Figure 3.


<img width="336" alt="Screenshot 2024-11-08 at 6 23 49 PM" src="https://github.com/user-attachments/assets/95bd35cb-2d75-40fd-bdb4-1fcfbf901121">
