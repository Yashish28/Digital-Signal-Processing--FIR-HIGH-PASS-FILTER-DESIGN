# Digital-Signal-Processing--FIR-HIGH-PASS-FILTER-DESIGN
## AIM:
To generate design of High pass FIR digital filter using Window.
## Software Required:
MAT LAB R2012.
## Algorithm:
Step 1: Open MATLAB and Write the program.

Step 2: Read the values of cut off frequency wc.

Step 2: Read the values of Order of the filter N.

Step 3: Find out the desired impulse response of the hIGH Pass filter Coefficient.

Step 4: Find out the windowing sequence.

Step 5: Plot the magnitude spectrum with x-label and y-label with suitable title.

Step 6: Terminate the program.

## PROGRAM: 
```
clc; % clear screen
clear all; % clear screen
close all; % close all figure windows
wc=input('enter the value of cut off frequency'); 
N=input('enter the value of filter'); 
alpha=(N-1)/2; 
eps=0.001; 
%Low Pass Filter Coefficient
n=0:1:N-1; 
hd=(sin(pi*(n-alpha+eps))-sin((n-alpha+eps)*wc))./(pi*(n-alpha+eps))
%Blackman Window Sequence  
n=0:1:N-1;  
wh=1 - (2*abs(n-alpha))/(N-1)
hn=hd.*wh 
% Plot the Low Pass Filter with Blackman Window Technique
w=0:0.01:pi; 
h=freqz(hn,1,w); 
plot(w/pi,abs(h),'blue');
```
## OUTPUT:

<img width="691" height="621" alt="image" src="https://github.com/user-attachments/assets/451df1c8-7757-4098-a9c5-ebcadf2446b2" />

## RESULT:
<img width="1451" height="831" alt="image" src="https://github.com/user-attachments/assets/08c05973-5d52-464a-8ae9-b68ef8442dec" />

