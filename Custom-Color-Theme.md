1. Download the template and host it locally on your web server. 
2. Open the images folder and copy one of the existing named color folders (blue, purple, green etc) to a new folder. Name this folder with your new color scheme. In this example the new theme is named calcite.                              
![Explorer](https://dl.dropboxusercontent.com/u/24627279/screenshots/Screen%20Shot%202013-12-10%20at%2012.55.33%20PM.png)
3. Open each of the images in the new folder in an image editor like PhotoShop or Gimp and modify the image to fit your new color scheme. 
4. In the css folder copy one of the existing named color css files to a new file and give it the name of your new color scheme. 
![New css file](https://dl.dropboxusercontent.com/u/24627279/screenshots/Screen%20Shot%202013-12-10%20at%2012.57.15%20PM.png)
5. Open the new css file, in this example calcite.css in your favorite text editor and do a find/replace to replace the old color scheme name with your new one. In this example we copied the green.css file so we want to replace all instances of green with calcite. Save the updates. 
6. Now you need to update all the colors in the css file with your new color scheme. In the basic viewer css files colors are specified using [Hex values](http://en.wikipedia.org/wiki/Web_colors). Hex values can be three or six digit values preceded by a # sign. For example: #CCC or #DCF09A. You can use a [color generator](http://www.colorpicker.com/) to generate new hex values for your colors. Once you've updated all the values save the css file. 
7. Open the index.html file and enter your value for the theme option. In our example we'll set the new theme value to be 'calcite'. 
![Theme value](https://dl.dropboxusercontent.com/u/24627279/screenshots/Screen%20Shot%202013-12-10%20at%201.05.29%20PM.png)
8. Save your changes and run the application to see your new color scheme. 