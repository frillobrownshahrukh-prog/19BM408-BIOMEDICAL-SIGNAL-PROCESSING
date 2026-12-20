# HAMMING WINDOW BASED FIR FILTER DESIGN
# AIM :
To design a Low Pass FIR filter using Hamming Window and study its frequency characteristics.
# THEORY:

Hamming window is defined as:

w(n)=0.54-0.46cos⁡(2πn/N)

Characteristics:
Reduced side lobes

Better stopband attenuation (~41 dB)

Slightly wider main lobe than rectangular

Reduced ripple

Design Equation:

h(n)=h_d (n)⋅w(n)

Where hd(n) is ideal impulse response.

# ALGORITHM:
1.	Choose N and ωc
2.	Compute ideal impulse response
3.	Generate Hamming window
4.	Multiply and obtain h(n)
5.	Plot magnitude & phase

# MATLAB CODE :


<img width="720" height="1280" alt="WhatsApp Image 2026-12-20 at 9 24 21 AM (12)" src="https://github.com/user-attachments/assets/b22708e0-1650-436d-8b8f-0c4da70f0ae9" />


<img width="720" height="1280" alt="WhatsApp Image 2026-12-20 at 9 24 21 AM (13)" src="https://github.com/user-attachments/assets/0231e44a-0669-4799-ba1a-a6a314a77233" />


<img width="720" height="1280" alt="WhatsApp Image 2026-12-20 at 9 24 21 AM (14)" src="https://github.com/user-attachments/assets/801f997b-7086-4a1e-8159-0550df2ab25d" />

# OUTPUT GRAPH :


<img width="720" height="1280" alt="WhatsApp Image 2026-12-20 at 9 24 21 AM (10)" src="https://github.com/user-attachments/assets/c4c0b367-0248-4f4f-836d-08d264ebcf4f" />


<img width="720" height="1280" alt="WhatsApp Image 2026-12-20 at 9 24 21 AM (11)" src="https://github.com/user-attachments/assets/d48154b6-1e09-4545-a6eb-1d13eb7baf7a" />

# RESULT :
The FIR filter was designed using Hamming window .

