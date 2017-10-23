<h1 align="center">
  <br>
  <a href="https://github.com/DSAP1718/dsap1718_group4_proj"><img src="./img/sample.jpg"/></a>
  <br>
  <br>
  SPEECH ANALYTICS USING SPECTROGRAM
  <br>
  EXCEL-GUI ANALYZER
  <br>
</h1>

<p align="center">
<a href="">Jordan Michael M. Bolinas</a> | <a href="">Gilly Lea E. Damandaman</a> | <a href="">Edil Gester T. Garcia</a> | <a href="">Jedidiah P. Garcia</a> 
<br>
<a href="">Rose Mae S. Pusancho</a> | <a href="">John Lester F. Verceles</a> | <a href="">Ceasar Jem Rick D. Zubiri</a>
</p>
<br>

This project is designed to creates a spectrogram from an recorded audio from Matlab and then the Excel will compute the window function given the parameters of window length and hop size, Fast Fourier Transform with the parameters of the FFT size, and lastly to compute the spectrogram of the samples. Finally, exporting the data back to Matlab and generate a .bmp file of the grayscaled image.

# Instructions

#### 1.) Matlab GUI
- Run the SpectrogramMain.m and it will show an interface with a record time. 
- Enter desired amount of time Matlab will record.
- After recording, another window will show and it will export the sample values to the first sheet name [Raw Data] 
#### 2.) Excel GUI 
- After exporting the data from Matlab to Excel, the first sheet will contain the samples.
- The second sheet, the "*Functions*" sheet, will contain 4 buttons:
-- Calculate Window
-- Calculate FFT of Windows
-- Normalise
-- Spectrogram
- With the parameters:
-- FFT Size
-- Window
-- Overlap/Hop size

##### 2.1) Buttons 
-  Calculate Window 
-- This will print out values of the windows given the *window* in the parameter fields.
- Calculate FFT of Windows 
-- This will caculate the FFT of each window. 
- Normalize 
-- This will normalize the values of the FFT.
- Spectrogram
-- This will compute for the magnitude of each window and the grayscaled values of each window. This will also print the greyscaled values to sheet 3 for Matlab importation.

##### 2.1) Parameters
- FFT Size
-- The size of Radix that it will perform
- Window
-- The length of each window. This will be equal to FFT size.
-- *Futher updates will replace this to hanning size*
- Overlap/Hop size
-- The hop size for each window, also determined the overlap of each window.

#### 3.) Back to Matlab
- Running the *generateSpec.m* will create a .bmp file of the values from the excel.

# Future Update
The team is currently developing the application to allow larger size of the FFT because the FFT size is striclty at 32 radix and is also improving the output of the program.
