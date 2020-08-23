# How to create interactive code wheels

First you have to have the pictures of the discs of course. These must be adjusted to a 800x800 pixel image with a transparent background, example from photoshop:

<p align="center">
  <img src="https://user-images.githubusercontent.com/28935079/90976876-34d17a80-e541-11ea-934c-92b92fcc6ece.png">
</p>

<p align="center">
  <img src="https://user-images.githubusercontent.com/28935079/90976892-5b8fb100-e541-11ea-88c0-a38145e1fce5.png">
</p>

Save them as *.png.

Convert to base64, for example using this online [tool](https://www.browserling.com/tools/image-to-base64).

Copy a [template](https://github.com/Beylie/WikiTest/files/5113856/codewheeltemplates.zip).

either 
template_code-wheel-2wheels.HTM (for code wheel with 2 wheels)
or
template_code-wheel-3wheels.HTM (for code wheel with 3 wheels)

<p>Edit the HTM file with any HTML editor (Notepad++ works fine)<br>
2-wheel:<br>
   Lines 5, 6, 7, 520, 521<br>
        change title and name of the game<br>
   Line 385<br>
        copy the base64-code from (2) for the background-wheel and replace the current base64 code<br>
   Line 393<br>
        copy the base64-code from (2) for the top-wheel and replace the current base64 code<br>
3-wheel:<br>
- Lines 5, 6, 7, 527, 528<br>
  - change title and name of the game<br>
- Line 384<br>
  - copy the base64-code from (2) for the background-wheel and replace the current base64 code<br>
- Line 392<br>
  - copy the base64-code from (2) for the middle-wheel and replace the current base64 code<br>
- Line 400<br>
  - copy the base64-code from (2) for the top-wheel and replace the current base64 code</p>