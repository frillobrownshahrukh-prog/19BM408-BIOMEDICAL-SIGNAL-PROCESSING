# HANNING WINDOW BASED FIR FILTER DESIGN

# AIM:

To design a Low Pass FIR filter using Hanning (Hann) Window and analyze its response.
# THEORY :

Hanning window is defined as:

w(n)=0.5-0.5cos⁡(2πn/N)

Characteristics:

1)Smooth tapering at ends

2)Reduced spectral leakage

3)Moderate stopband attenuation (~31 dB)

4)Wider main lobe than Hamming

Design Equation:

h(n)=h_d (n)⋅w(n)

# ALGORITHM :
1.	Select N and ωc
2.	Compute ideal response
3.	Generate Hanning window
4.	Multiply and obtain FIR coefficients
5.	Plot response

# MATLAB CODE :


<img width="720" height="1280" alt="WhatsApp Image 2026-12-20 at 9 24 21 AM (16)" src="https://github.com/user-attachments/assets/ed4b88bf-8a72-4df0-ae16-3a899a68b28a" />


<img width="720" height="1280" alt="WhatsApp Image 2026-12-20 at 9 24 21 AM (17)" src="https://github.com/user-attachments/assets/d404d0e3-667e-4b0e-b069-dfe15e0919e6" />

# OUTPUT GRAPH :


<img width="720" height="1280" alt="WhatsApp Image 2026-12-20 at 9 24 21 AM (15)" src="https://github.com/user-attachments/assets/0fb4a298-9508-4a84-9685-a6d0c0b3e8fb" />

# RESULT :
The FIR filter was designed using Hanning window.
