# Free-Space Optical Communication (FSO) Implementation

## Aim: 
To implement and analyze a free space optical communication link using a laser/LED transmitter and photodiode/APD receiver.

## Apparatus/Software Required:
Python Colab

## Theory:
	FSO uses light beams to transmit data through free space instead of fiber.
	Performance depends on distance, alignment, and atmospheric attenuation.
	Received power decreases exponentially with distance.

## Formula:
Loss=10⋅〖log⁡〗_10 (P_in/P_out )

## 1
## Setup the Transmitter
Info
Prepare the optical source for transmission.
	Use a Laser/LED source
	Mount it on an optical bench
	Ensure stable power supply

## 2
## Align the Optical Path
Warning
Proper alignment ensures maximum received signal.
	Place transmitter and receiver in line of sight
	Adjust using lenses/mirrors if needed
	Minimize beam divergence

## 3
## Connect the Receiver
Setup the photodiode/APD to detect the optical signal.
	Mount detector opposite to transmitter
	Connect to oscilloscope for signal observation
	Record received power

## 4
## Measure Received Power
Collect data at different distances.
Loss = 10 log10(Pin / Pout)
	Vary distance (1 m, 5 m, 10 m, etc.)
	Note received power in µW
	Calculate link loss

## 5
## Plot Graphs
Visualize performance of FSO link.
	Plot Received Power vs Distance
	Observe exponential decay trend
	Compare with theoretical model

## 6
## Conclude Results
Success
Summarize findings of the experiment.
	Reliable communication up to ~10 m indoors
	Loss increases with distance
	Alignment critical for performance

## Sample Output
<img width="630" height="467" alt="image" src="https://github.com/user-attachments/assets/0ec8bb24-ddfb-4d3a-b0f2-a5b661798ad4" />
<img width="672" height="466" alt="image" src="https://github.com/user-attachments/assets/2a113e54-2433-4072-ba62-16539939e93a" />
<img width="672" height="461" alt="image" src="https://github.com/user-attachments/assets/448e0d3f-a834-4e14-953f-4d429b7a9996" />

## Python Code
```
import numpy as np
import matplotlib.pyplot as plt
wl0, link = 550, 2
vis = np.linspace(0.1, 20, 100)
rain = np.linspace(0, 50, 100)
wave = np.linspace(800, 1600, 100)
def q_factor(v):
    v = np.asarray(v, dtype=float)
    return np.where(v > 50, 1.6, np.where(v > 6, 1.3, 0.585 * v ** (1/3) + 0.34))
atm_loss = 4.343 * (3.91 / vis) * (1550 / wl0) ** (-q_factor(vis)) * link
rain_loss = 1.076 * rain ** 0.67
fog_loss = 4.343 * (3.91 / 2) * (wave / wl0) ** (-q_factor(2)) * link
plots = [
    (vis, atm_loss, "Visibility (km)", "Atmospheric Attenuation (dB)", "FSO Attenuation vs Visibility (Kruze Model)"),
    (rain, rain_loss, "Rain Rate (mm/hr)", "Rain Attenuation (dB/km)", "Rain Attenuation in FSO Link"),
    (wave, fog_loss, "Wavelength (nm)", "Attenuation (dB)", "Attenuation vs Wavelength (Fog Condition)"),
]
for x, y, xl, yl, t in plots:
    plt.plot(x, y)
    plt.xlabel(xl)
    plt.ylabel(yl)
    plt.title(t)
    plt.grid()
    plt.show()
```


## Output
<img width="899" height="930" alt="image" src="https://github.com/user-attachments/assets/ce8c6bf4-eafd-46de-b569-5b1bcb2b4735" />

 <img width="571" height="455" alt="image" src="https://github.com/user-attachments/assets/1951376b-0a90-48d8-969a-5fb35ebcc639" />
 <img width="562" height="455" alt="image" src="https://github.com/user-attachments/assets/bab7b7d3-480b-42c0-bd77-8ff0eaf0426b" />
 <img width="563" height="455" alt="image" src="https://github.com/user-attachments/assets/ef03f0cd-3992-41d2-a927-1f1bb9d43c9f" />



  
## Result
The FSO link was simulated in Python, showing that attenuation rises sharply in dense fog and heavy rain (about 180 dB at 0.1 km visibility and 14.8 dB/km at 50 mm/hr) and falls with longer wavelength.
