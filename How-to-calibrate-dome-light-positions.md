# How to calibrate an RTI dome's light positions - to make a .dome file
## Create a project for this calibration
Start relightlab and click **New project**.

<img width="362" height="335" alt="new-project" src="https://github.com/user-attachments/assets/12ad5eed-dc9c-4348-8cf2-3bcf9cd306ec" />

Select the folder with your set of ball images:

<img width="863" height="427" alt="Screenshot-2025-07-04-095322" src="https://github.com/user-attachments/assets/8ecd7e9d-b62c-4c31-96d1-1836bc6db1d0" />

Once you click **Select Folder** it will open the images list task:

<img width="893" height="648" alt="Screenshot-2025-07-04-100748" src="https://github.com/user-attachments/assets/742da77f-3a25-42a4-8b33-91dcb905fef0" />

## set Scale
The next step is to to select **Scale** on the task menu. Here you set the scale of the images by selecting something you know the size of (we will use the ball):

<img width="1096" height="917" alt="set-scale" src="https://github.com/user-attachments/assets/87dc49a8-76fd-437e-b1a8-91a3eb2a222e" />

Select **Set new scale measurement** and click on the LEFT edge of the ball where it is clear. You can use Zoom in/out and Previous/Next image to find good images for this process. Then click on a point on the RIGHT (you can use top/bottom too). Note that on Windows mouse-scroll zooms and Ctrl-Mouse pans.

Here you can see that it draws a line and can you enter the ball diameter (47.63mm for our typical snooker ball).
Note that the scale can be set using another target such as a ruler etc.
## Calibrate the light positions
Next click on Spheres and click **New reflective sphere**.

<img width="316" height="185" alt="spheres-select" src="https://github.com/user-attachments/assets/5ec1542e-d1f4-4bbb-9be3-d0864e95d275" />

<img width="1286" height="917" alt="click-on-ball" src="https://github.com/user-attachments/assets/76f39b91-c542-4629-a12c-72ece4490cd3" />

The aim is to click on three points around the ball. Here one point has been clicked. Then pan across and use Prev/Next image to choose images where the edge is clear:

this is the second point selected (you can drag the points once you click to place them – to adjust location)
When you click the third point it will show its calculated perimeter.

If it looks good press the OK button on the bottom-right and it will process:

<img width="2048" height="309" alt="processing-sphere" src="https://github.com/user-attachments/assets/70a912ea-f18b-4316-b053-a595afcf9d8b" />

which finishes showing the overall light distribution:

<img width="736" height="316" alt="reflective-spheres" src="https://github.com/user-attachments/assets/5358a1ba-14da-4e61-a54d-e468b8ef22fc" />

Next choose the Lights task and you will see this:

<img width="1825" height="738" alt="lights-task" src="https://github.com/user-attachments/assets/e6311f92-90b2-480d-998f-33fe542006e4" />

For a 1m dome diameter, select **3D light positions on a sphere**, enter its 500mm radius here 

<img width="1085" height="234" alt="dome-summary" src="https://github.com/user-attachments/assets/0c6b7c1c-946d-48f9-bef3-ff851f835138" />

Finally click on “Export dome” on the top right and give it a good name (type .dome as the extention) and location:

<img width="828" height="291" alt="save-dome-file" src="https://github.com/user-attachments/assets/a589edb4-33e3-477c-b492-64a69584297c" />

## Save
Save this project - so you can go back and alter anything: File->Save Project. Keep the .dome file somewhere central to your file management as you will use it to process future image datasets.

You can also save an lp file if you need one of those (we don’t use them any more).