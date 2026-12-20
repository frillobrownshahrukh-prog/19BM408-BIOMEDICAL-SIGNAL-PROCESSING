<img width="720" height="1280" alt="WhatsApp Image 2026-12-20 at 9 24 22 AM (2)" src="https://github.com/user-attachments/assets/4189a013-3586-463b-9f2d-1a7d4b04de54" /><img width="720" height="1280" alt="WhatsApp Image 2026-12-20 at 9 24 22 AM (3)" src="https://github.com/user-attachments/assets/fc0d43e2-a80c-4d5f-b685-4fe5d041b6fd" /><img width="720" height="1280" alt="WhatsApp Image 2026-12-20 at 9 24 22 AM (3)" src="https://github.com/user-attachments/assets/c62d76fd-d17f-45a1-b22b-378809f04be1" /># Power Spectral Analysis of EEG Signal
# AIM :

To perform spectral analysis of an EEG signal using FFT in MATLAB.

# THEORY :

EEG signals contain multiple frequency components that correspond to different brain activities. Spectral analysis is a technique used to identify the distribution of signal power across different frequency components.
The Fast Fourier Transform (FFT) is an efficient algorithm used to compute the Discrete Fourier Transform (DFT). It converts the signal from the time domain into the frequency domain, allowing us to observe the dominant frequencies present in the EEG signal.
The mathematical expression for the Discrete Fourier Transform is:

X(k)=∑_(n=0)^(N-1)▒〖x(n)〗 e^(-j2πkn/N)

where:
x(n)= input signal
X(k)= frequency spectrum
N= number of samples
Using FFT, the computational complexity is reduced from N² operations to N log₂ N operations, making it suitable for real-time biomedical signal analysis.
Spectral analysis helps in identifying EEG rhythms such as alpha and beta waves, which are important in neurological studies, sleep analysis, and brain-computer interface systems.

# ALGORITHM :
1)Load EEG signal data.
2)Define the sampling frequency.
3)Apply FFT to convert the signal to the frequency domain.    
4)Compute magnitude spectrum.
5) Plot the power spectrum.
6) Identify dominant frequency components.

# MATLAB CODE :


<img width="720" height="1280" alt="WhatsApp Image 2026-12-20 at 9 24 22 AM (2)" src="https://github.com/user-attachments/assets/5fa5a002-38e0-4ff9-9363-1996c38fa802" />


<img width="720" height="1280" alt="WhatsApp Image 2026-12-20 at 9 24 22 AM (3)" src="https://github.com/user-attachments/assets/c20ee8f7-8faa-4836-b763-7d6829a7a9c4" />

# OUTPUT GRAPH :


<img width="720" height="1280" alt="WhatsApp Image 2026-12-20 at 9 24 22 AM (1)" src="https://github.com/user-attachments/assets/f64c3305-cb37-4a43-90bc-906a75fdca29" />

# RESULT :
The EEG signal spectrum was successfully obtained using FFT and frequency components were analyzed.

