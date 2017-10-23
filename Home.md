<h1 align="center">
  <br>
  SPEECH ANALYTICS USING SPECTROGRAM
  <br>
  EXCEL-GUI ANALYZER
  <br>
</h1>

<p align="center">
<a href="">Jordan Michael M. Bolinas</a> | <a href="https://github.com/gillyleadamandaman">Gilly Lea E. Damandaman</a> | <a href="https://github.com/EdilGarcia">Edil Gester T. Garcia</a> | <a href="https://github.com/jedidiahgarcia">Jedidiah P. Garcia</a> 
<br>
<a href="https://github.com/rosasmayooo">Rose Mae S. Pusancho</a> | <a href="https://github.com/lestergaryen">John Lester F. Verceles</a> | <a href="https://github.com/jemzubiri">Ceasar Jem Rick D. Zubiri</a>
</p>
<br>

_Abstract_—An important aid in analysis & display of speech is sound spectrogram. It represents time-frequency intensity display of short time spectrum. The quality of speech can be studied by visual inspection of spectrogram. This is one of the important applications of spectrogram in speech processing especially in speech enhancement. Another application of spectrogram is in isolating voiced and unvoiced regions. But to conclude from visual inspection the clarity of spectrogram is also important. Before plotting the spectrogram, the time domain speech signal is converted to frequency domain. The transform domain used plays vital role in resolution of spectrogram. Generally, Fast Fourier Transform is used to convert the time domain signal into frequency domain signal. This paper discusses the step by step procedure of using this transform for converting the time domain speech signal into frequency domain before plotting spectrogram that is used for speech analytics.

_Index Terms_—Fast Fourier Transform (FFT), Spectrogram, Speech Analytics

This project is designed to create a spectrogram from an recorded audio from Matlab and then the Excel will compute the window function given the parameters of window length and hop size, Fast Fourier Transform with the parameters of the FFT size, and lastly to compute the spectrogram of the samples. Finally, exporting the data back to Matlab and generate a .bmp file of the grayscaled image.

# Instructions

#### 1.) MATLAB GUI

![1_1](https://github.com/DSAP1718/dsap1718_group1_proj/blob/master/Other%20Files/Screenshots/1_1.PNG)
<br>
- Run the *SpectrogramMain.m* then it will show the interface of recording an audio. 

![1_2](https://github.com/DSAP1718/dsap1718_group1_proj/blob/master/Other%20Files/Screenshots/1_2.PNG)
<br>
- Enter desired amount of time that MATLAB will record the voice.

![1_3](https://github.com/DSAP1718/dsap1718_group1_proj/blob/master/Other%20Files/Screenshots/1_3.PNG)
- Click the yes button when another window shows to export in Excel the sample values to Raw Data Sheet. 

#### 2.) Excel GUI

![2_1](https://github.com/DSAP1718/dsap1718_group1_proj/blob/master/Other%20Files/Screenshots/2_1.PNG) 
- Run the *Spectrogram.xlsm* then the Raw Data Sheet will contain the sample values.

- Click the Functions sheet that contains 4 buttons:

![2_1_1](https://github.com/DSAP1718/dsap1718_group1_proj/blob/master/Other%20Files/Screenshots/2_1_1.PNG)
-- **Calculate Window**

![2_1_2](https://github.com/DSAP1718/dsap1718_group1_proj/blob/master/Other%20Files/Screenshots/2_1_2.PNG)
-- **Calculate FFT of Windows**

![2_1_3](https://github.com/DSAP1718/dsap1718_group1_proj/blob/master/Other%20Files/Screenshots/2_1_3.PNG)
-- **Normalize**

![2_1_4](https://github.com/DSAP1718/dsap1718_group1_proj/blob/master/Other%20Files/Screenshots/2_1_4.PNG)
-- **Spectrogram**

- With the parameters:

![2_2_1](https://github.com/DSAP1718/dsap1718_group1_proj/blob/master/Other%20Files/Screenshots/2_2_1.PNG)
-- **FFT Size**

![2_2_2](https://github.com/DSAP1718/dsap1718_group1_proj/blob/master/Other%20Files/Screenshots/2_2_2.PNG)
-- **Window**

![2_2_3](https://github.com/DSAP1718/dsap1718_group1_proj/blob/master/Other%20Files/Screenshots/2_2_3.PNG)
-- **Overlap/Hop size**

##### 2.1) Buttons

![2_2](https://github.com/DSAP1718/dsap1718_group1_proj/blob/master/Other%20Files/Screenshots/2_2.PNG) 
-  **Calculate Window**
-- Click this button to print out values of the windows given the *window* in the parameter fields.

- **Calculate FFT of Windows**
-- Click this button to caculate the FFT of each window. 

- **Normalize** 
-- Click this button to normalize the values of the FFT.

- **Spectrogram**
-- Click this button to compute for the magnitude of each window and the grayscaled values of each window. This will also print the greyscaled values to sheet 3 for Matlab importation.

##### 2.2) Parameters

![2_3](https://github.com/DSAP1718/dsap1718_group1_proj/blob/master/Other%20Files/Screenshots/2_3.PNG)
- **FFT Size**
-- Type the size of radix that it will perform.

- **Window**
-- Type the length of each window. This will be equal to FFT size.
-- *Futher updates will replace this to hanning size*

- **Overlap/Hop size**
-- Type the hop size for each window, also determined the overlap of each window.

#### 3.) MATLAB

![3_1](https://github.com/DSAP1718/dsap1718_group1_proj/blob/master/Other%20Files/Screenshots/3_1.PNG)
- Run the *generateSpec.m* to create a .bmp file of the values from the excel.

# Future Update
The team is currently developing the application to allow larger size of the FFT because the FFT size is striclty at 32 radix and is also improving the output of the program.
