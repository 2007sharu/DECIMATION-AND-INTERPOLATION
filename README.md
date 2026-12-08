# Multirate Signal Processing- Decimation and Interpolation

# AIM: 
          
  To perform decimation and interpolation operations on a disctrete time signal and study the spectrum using SCILAB 

# APPARATUS REQUIRED: 

  PC Installed with SCILAB 

# PROGRAM for Decimation and Interpolation
~~~

clc;
clear;
close;

// MULTIRATE SIGNAL PROCESSING - DECIMATION

// MODIFIED INPUT SIGNAL
n = 0:59;
x = sin(0.15*%pi*n) + 0.4*sin(0.4*%pi*n);

// DECIMATION FACTOR
M = 3;

// ORIGINAL SIGNAL
disp("Original Signal:");
disp(x);

// DECIMATION
y = x(1:M:$);
n1 = 0:M:59;

// DISPLAY DECIMATED SIGNAL
disp("Decimated Signal:");
disp(y);

// PLOT ORIGINAL SIGNAL
scf(1);
clf();

subplot(2,1,1);
plot2d3(n,x);
xtitle("Original Signal","n","Amplitude");
xgrid();

// PLOT DECIMATED SIGNAL
subplot(2,1,2);
plot2d3(n1,y);
xtitle("Decimated Signal (M=3)","n","Amplitude");
xgrid();

disp("Decimation completed successfully.");


clc;
clear;
close;

// MULTIRATE SIGNAL PROCESSING - INTERPOLATION

// MODIFIED INPUT SIGNAL
n = 0:29;
x = sin(0.3*%pi*n);

// INTERPOLATION FACTOR
L = 3;

// ORIGINAL SIGNAL
disp("Original Signal:");
disp(x);

// INTERPOLATION BY ZERO INSERTION
y = zeros(1,L*length(x));

for k = 1:length(x)
    y((k-1)*L+1) = x(k);
end

// NEW SAMPLE INDEX
n1 = 0:length(y)-1;

// DISPLAY INTERPOLATED SIGNAL
disp("Interpolated Signal:");
disp(y);

// PLOT ORIGINAL SIGNAL
scf(1);
clf();

subplot(2,1,1);
plot2d3(n,x);
xtitle("Original Signal","n","Amplitude");
xgrid();

// PLOT INTERPOLATED SIGNAL
subplot(2,1,2);
plot2d3(n1,y);
xtitle("Interpolated Signal (L=3)","n","Amplitude");
xgrid();

disp("Interpolation completed successfully.");

~~~
# OUTPUT and spectrum for Decimation and Interpolation
<img width="723" height="571" alt="image" src="https://github.com/user-attachments/assets/a7b8395b-6578-43fc-b8f1-bf2d4b9d8189" />

<img width="730" height="572" alt="image" src="https://github.com/user-attachments/assets/7e322002-5346-4cb5-a01c-945916e6dd57" />


# RESULT
Thus, The code for Multirate Signal Processing- Decimation and Interpolation was run successfully.
