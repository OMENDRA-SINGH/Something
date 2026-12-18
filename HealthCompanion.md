1. Write a MATLAB program to read RGB image and then

   i) convert it into grayscale image

   ii) perform image negation on grayscale image obtained in part (i)

```
[file, path] = uigetfile({'*.jpg;*.png;*.bmp;*.tif', 'Image Files'});
rgbImage = imread(fullfile(path, file));
grayImage = rgb2gray(rgbImage);

negativeImage = 255 - grayImage;


figure;

subplot(1,3,1);
imshow(rgbImage);
title('Original RGB Image');

subplot(1,3,2);
imshow(grayImage);
title('Grayscale Image');

subplot(1,3,3);
imshow(negativeImage);
title('Negative Image');


```
2. Write a MATLAB program to extract RGB components of an image and also combine the RGB components to reconstruct the original image.

```
% Program to extract RGB components and reconstruct the image

% Select an image file
[file, path] = uigetfile({'*.jpeg;*.png;*.bmp;*.tif', 'Image Files'});

% Read the selected image
rgbImage = imread(fullfile(path, file));

% Extract RGB components
R = rgbImage(:,:,1);   % Red channel
G = rgbImage(:,:,2);   % Green channel
B = rgbImage(:,:,3);   % Blue channel

% Reconstruct the RGB image
reconstructedImage = cat(3, R, G, B);

% Display the original image
figure;
subplot(1,3,1);
imshow(rgbImage);
title('Original Image');

% Display Red component
subplot(1,3,2);
imshow(R);
title('Red Component');

% Display Green component
subplot(1,3,3);
imshow(G);
title('Green Component');

% Display Blue component
figure;
subplot(1,3,1);
imshow(B);
title('Blue Component');

% Display the reconstructed image
subplot(1,3,2);
imshow(reconstructedImage);
title('Reconstructed Image');
```

3. Write a MATLAB program for power law transformation of an image.

```
% Select an image
[file, path] = uigetfile({'*.jpeg;*.png;*.bmp', 'Select an Image'});

img = imread(fullfile(path, file));

% Convert image to double precision in the range [0,1]
img = im2double(img);

% Gamma value
gamma1 = 0.3; % Change this value as required

gamma2 = 4; 
c = 1;

% Power Law Transformation
output1 = c * (img .^ gamma1);
output2 = c * (img .^ gamma2);

% Display images
figure;

subplot(1,3,1);
imshow(img);
title('Original Image');

subplot(1,3,2);
imshow(output1);
title(['Power Law Transformation (\gamma = 0.3)']);

subplot(1,3,3);
imshow(output2);
title(['Power Law Transformation (\gamma = ', num2str(gamma2), ')']);
```

4. Write a MATLAB program to plot the histogram of a grayscale image.

```
[file, path] = uigetfile({'*.jpeg;*.png;*.bmp;*.tif', 'Image Files'});

% Read the image
img = imread(fullfile(path, file));

% Convert to grayscale
img = rgb2gray(img);

% Get image size
[rows, cols] = size(img);

% Create histogram array for 256 gray levels
histData = zeros(1, 256);

% Count pixels for each gray level
for i = 1:rows
    for j = 1:cols

        % Convert pixel value to double
        grayLevel = double(img(i,j));

        % Increase corresponding gray-level count
        histData(grayLevel + 1) = histData(grayLevel + 1) + 1;

    end
end

% Display results
figure;

subplot(1,3,1);
imshow(img);
title('Grayscale Image');

subplot(1,3,2);
imhist(img);
title('Histogram of Grayscale Image');
xlabel('Gray Level');
ylabel('Number of Pixels');


subplot(1,3,3);
bar(0:255, histData);
title('Histogram Calculated Manually');
xlabel('Gray Level');
ylabel('Number of Pixels');
xlim([0 255]);

```

5. Write a MATLAB program for contrast enhancement of an image using histogram equalization.

```
% Program for contrast enhancement using manual histogram equalization

% Select an image
[file, path] = uigetfile({'*.jpg;*.png;*.bmp;*.tif', 'Image Files'});

% Read the image
img = imread(fullfile(path, file));

% Convert RGB image to grayscale
img = rgb2gray(img);


% Get image dimensions
[rows, cols] = size(img);

% Total number of pixels
N = rows * cols;



histData = zeros(1, 256);

for i = 1:rows
    for j = 1:cols
        grayLevel = double(img(i,j));
        histData(grayLevel + 1) = histData(grayLevel + 1) + 1;
    end
end



prob = histData / N;



cdf = zeros(1, 256);
cdf(1) = prob(1);

for k = 2:256
    cdf(k) = cdf(k-1) + prob(k);
end



newGray = round(255 * cdf);



equalizedImage = zeros(rows, cols, 'uint8');

for i = 1:rows
    for j = 1:cols
        grayLevel = double(img(i,j));
        equalizedImage(i,j) = newGray(grayLevel + 1);
    end
end



builtinImage = histeq(img, 256);



equalizedHist = zeros(1, 256);

for i = 1:rows
    for j = 1:cols
        grayLevel = double(equalizedImage(i,j));
        equalizedHist(grayLevel + 1) = equalizedHist(grayLevel + 1) + 1;
    end
end


figure;

% Row 1: Images

subplot(2,3,1);
imshow(img);
title('Original Grayscale Image');

subplot(2,3,2);
imshow(builtinImage);
title('Equalised Image using Built-in');

subplot(2,3,3);
imshow(equalizedImage);
title('Equalised Image using Manual');

% Row 2: Histograms

subplot(2,3,4);
imhist(img);
title('Original Histogram');
xlabel('Gray Level');
ylabel('Number of Pixels');
xlim([0 255]);

subplot(2,3,5);
imhist(builtinImage);
title('Built-in Equalised Histogram');
xlabel('Gray Level');
ylabel('Number of Pixels');
xlim([0 255]);

subplot(2,3,6);
imhist(equalizedImage);
title('Manual Equalised Histogram');
xlabel('Gray Level');
ylabel('Number of Pixels');
xlim([0 255]);
```

6. Write a MATLAB program to extract bit planes from a grayscale image. Display all the bit planes and also the recombined image.

```
% Program to extract bit planes from a grayscale image
% and reconstruct the original image

% Select an image
[file, path] = uigetfile({'*.jpg;*.png;*.bmp;*.tif', 'Image Files'});

% Read the image
img = imread(fullfile(path, file));

% Convert RGB image to grayscale
if size(img, 3) == 3
    img = rgb2gray(img);
end

% Get image size
[rows, cols] = size(img);

% Create array to store 8 bit planes
bitPlanes = zeros(rows, cols, 8, 'uint8');

% Extract all 8 bit planes
for k = 1:8
    bitPlanes(:,:,k) = bitand(img, uint8(2^(k-1))) > 0;
end

% Display original image and all bit planes
figure;

subplot(1,3,1);
imshow(img);
title('Original Grayscale Image');

for k = 1:8
    r = rem(k, 3);
    if r == 0 
        figure;
    end
        subplot(1,3,r+1);
        imshow(bitPlanes(:,:,k) * 255);
        title(['Bit Plane ', num2str(k)]);
end

% Reconstruct the image
reconstructedImage = zeros(rows, cols, 'uint8');

for k = 1:8
    reconstructedImage = reconstructedImage + ...
        bitPlanes(:,:,k) * uint8(2^(k-1));
end

% Display reconstructed image
figure;
subplot(1,3,1);
imshow(reconstructedImage);
title('Recombined Image');

```

7. Write a MATLAB program for image smoothing using spatial filters.

```
% Program for Image Smoothing using Spatial Filters

[file, path] = uigetfile({'*.jpg;*.png;*.bmp;*.tif', 'Image Files'});
img = imread(fullfile(path, file));

% Convert RGB image to grayscale
if size(img, 3) == 3
    img = rgb2gray(img);
end

% Average (Mean) Filter
meanFilter =  ones(15,15) / 225;
meanImage = imfilter(img, meanFilter);


% Display results
figure;

subplot(1,3,1);
imshow(img);
title('Original Image');

subplot(1,3,2);
imshow(meanImage);
title('Averaging Filter');
```

8. Write a MATLAB program for image sharpening using spatial filters.

```
% Program for Image Sharpening using Spatial Filters

[file, path] = uigetfile({'*.jpg;*.png;*.bmp;*.tif', 'Image Files'});
img = imread(fullfile(path, file));

% Convert RGB image to grayscale
if size(img, 3) == 3
    img = rgb2gray(img);
end

% Laplacian spatial filter
laplacianFilter = [0 -1 0;
    -1  4 -1;
    0 -1 0];

% Apply Laplacian filter
laplacianImage = imfilter(img, laplacianFilter);

% Sharpen the image
sharpenedImage = img + laplacianImage;

% Display results
figure;

subplot(1,3,1);
imshow(img);
title('Original Image');

subplot(1,3,2);
imshow(laplacianImage);
title('Laplacian Image');

subplot(1,3,3);
imshow(sharpenedImage);
title('Sharpened Image');

```

9. Write a MATLAB program to detect the edges in the given image using different operators such as Sobel, Prewitt and Roberts Operators.

```
% Program to detect edges using Sobel, Prewitt and Roberts operators

[file, path] = uigetfile({'*.jpg;*.png;*.bmp;*.tif', 'Image Files'});
img = imread(fullfile(path, file));

% Convert RGB image to grayscale
if size(img, 3) == 3
    img = rgb2gray(img);
end

% Sobel Edge Detection
sobelEdge = edge(img, 'sobel');

% Prewitt Edge Detection
prewittEdge = edge(img, 'prewitt');

% Roberts Edge Detection
robertsEdge = edge(img, 'roberts');

% Display results
figure;

subplot(2,3,1);
imshow(img);
title('Original Grayscale Image');

subplot(2,3,2);
imshow(sobelEdge);
title('Sobel Edge Detection');

subplot(2,3,3);
imshow(prewittEdge);
title('Prewitt Edge Detection');

subplot(2,3,4);
imshow(robertsEdge);
title('Roberts Edge Detection');
```

10. Write a MATLAB program to filter out the image corrupted by salt and pepper noise using median filter. Compare the performance with averaging filter.

```
% Program to remove Salt-and-Pepper noise
% using Median Filter and compare it with Averaging Filter

[file, path] = uigetfile({'*.jpg;*.png;*.bmp;*.tif', 'Image Files'});
img = imread(fullfile(path, file));

% Convert RGB image to grayscale
if size(img, 3) == 3
    img = rgb2gray(img);
end

% Add Salt-and-Pepper noise
noisyImage = imnoise(img, 'salt & pepper', 0.05);

% Apply Median Filter
medianImage = medfilt2(noisyImage, [3 3]);

% Apply Averaging Filter
averageFilter = ones(3,3) / 9;
averageImage = imfilter(noisyImage, averageFilter);

% Display the results
figure;

subplot(2,3,1);
imshow(img);
title('Original Image');

subplot(2,3,2);
imshow(noisyImage);
title('Salt-and-Pepper Noise');

subplot(2,3,4);
imshow(medianImage);
title('Median Filter');

subplot(2,3,5);
imshow(averageImage);
title('Averaging Filter');
```

11. Write a MATLAB program to recover the image using approximately 25% DCT coefficients.

```
% Program to recover an image using approximately 25% DCT coefficients

[file, path] = uigetfile({'*.jpg;*.png;*.bmp;*.tif', 'Image Files'});
img = imread(fullfile(path, file));

% Convert RGB image to grayscale
if size(img,3) == 3
    img = rgb2gray(img);
end

% Convert image to double
img = double(img);

% Calculate 2-D DCT
D = dct2(img);

% Get image dimensions
[M, N] = size(D);

% Create a mask
mask = zeros(M, N);

% Keep approximately 25% of DCT coefficients
mask(1:floor(M/2), 1:floor(N/2)) = 1;

% Retain only selected DCT coefficients
D_reduced = D .* mask;

% Recover image using inverse DCT
recoveredImage = idct2(D_reduced);

% Convert recovered image to uint8
recoveredImage = uint8(max(0, min(255, recoveredImage)));

% Display results
figure;

subplot(2,3,1);
imshow(uint8(img));
title('Original Image');

subplot(2,3,2);
imshow(log(1 + abs(D)), []);
title('DCT Coefficients');

subplot(2,3,3);
imshow(mask, []);
title('25% DCT Mask');

subplot(2,3,4);
imshow(recoveredImage);
title('Recovered Image using 25% DCT');

```

12. a. Write a MATLAB program for DFT-Domain low pass filtering.

    b. Write a MATLAB program for DFT-Domain high pass filtering.

```

% Program for DFT Domain Low Pass and High Pass Filtering

[file, path] = uigetfile({'*.jpg;*.png;*.bmp;*.tif', 'Image Files'});
img = imread(fullfile(path, file));

% Convert RGB image to grayscale
if size(img,3) == 3
    img = rgb2gray(img);
end

% Convert image to double
img = double(img);

% Calculate 2-D DFT
F = fft2(img);

% Shift zero frequency to the center
Fshift = fftshift(F);

% Get image dimensions
[M,N] = size(img);

% Set cutoff frequency
D0 = 30;

% Create filters
LPF = zeros(M,N);
HPF = zeros(M,N);

% Center of frequency domain
u0 = floor(M/2);
v0 = floor(N/2);

% Create Ideal LPF and HPF
for u = 1:M
    for v = 1:N
        
        D = sqrt((u-u0)^2 + (v-v0)^2);
        
        % Low Pass Filter
        if D <= D0
            LPF(u,v) = 1;
        end
        
        % High Pass Filter
        if D > D0
            HPF(u,v) = 1;
        end
    end
end

% Apply filters
FLPF = Fshift .* LPF;
FHPF = Fshift .* HPF;

% Shift back
FLPF = ifftshift(FLPF);
FHPF = ifftshift(FHPF);

% Inverse DFT
LPF_Image = real(ifft2(FLPF));
HPF_Image = real(ifft2(FHPF));

% Normalize images for display
LPF_Image = uint8(255 * mat2gray(LPF_Image));
HPF_Image = uint8(255 * mat2gray(HPF_Image));

% Display results
figure;

subplot(2,3,1);
imshow(uint8(img));
title('Original Image');

subplot(2,3,2);
imshow(log(1 + abs(Fshift)), []);
title('DFT Spectrum');

subplot(2,3,3);
imshow(LPF, []);
title('Low Pass Filter');

subplot(2,3,4);
imshow(LPF_Image);
title('LPF Output');

subplot(2,3,5);
imshow(HPF, []);
title('High Pass Filter');

subplot(2,3,6);
imshow(HPF_Image);
title('HPF Output');

```

13. Write a MATLAB program to obtain the blurred image due to uniform linear motion in x-direction and y-direction at a rate given by \(x_0(t)=at/T\) and \(y_0(t)=bt/T\), respectively. Take a=b=0.1 and T=1.

```
% Program to obtain blurred image due to uniform linear motion
% in x-direction and y-direction

[file, path] = uigetfile({'*.jpg;*.png;*.bmp;*.tif', 'Image Files'});
img = imread(fullfile(path, file));

% Convert RGB image to grayscale
if size(img,3) == 3
    img = rgb2gray(img);
end

img = double(img);

% Parameters
a = 0.1;
b = 0.1;
T = 1;

% Image dimensions
[M,N] = size(img);

% ---------------------------------------------------------
% Calculate DFT of image
% ---------------------------------------------------------

F = fft2(img);
F = fftshift(F);

% ---------------------------------------------------------
% Create motion degradation function H(u,v)
% ---------------------------------------------------------

H = zeros(M,N);

for u = 1:M
    for v = 1:N

        % Frequency coordinates
        U = u - M/2;
        V = v - N/2;

        % Motion degradation function
        z = pi * (U*a + V*b);

        if z == 0
            H(u,v) = 1;
        else
            H(u,v) = (T/z) * sin(z) * exp(-1i*z);
        end
    end
end

% ---------------------------------------------------------
% Obtain blurred image in frequency domain
% ---------------------------------------------------------

G = F .* H;

% Shift back
G = ifftshift(G);

% Inverse DFT
blurredImage = real(ifft2(G));

% Normalize for display
blurredImage = uint8(255 * mat2gray(blurredImage));

% ---------------------------------------------------------
% Display results
% ---------------------------------------------------------

figure;

subplot(1,3,1);
imshow(uint8(img));
title('Original Image');

subplot(1,3,2);
imshow(log(1 + abs(H)), []);
title('Motion Degradation Function');

subplot(1,3,3);
imshow(blurredImage);
title('Motion Blurred Image');
```

14. Write a MATLAB program to compute the Radon Transform for the square image.

```
clc;
clear all;
close all;

% Create a black background
img = zeros(256, 256);

% Draw a white square at the center
img(81:176, 81:176) = 255;

% Define projection angles
theta = 0:180;

% Compute Radon Transform
[R, xp] = radon(img, theta);

% Display the original image and Radon transform
figure;

subplot(1,2,1);
imshow(img, []);
title('White Square on Black Background');

subplot(1,2,2);
imagesc(theta, xp, R);
colormap(gray);
colorbar;
xlabel('Projection Angle (Degrees)');
ylabel('Projection Position');
title('Radon Transform of Square');

```
