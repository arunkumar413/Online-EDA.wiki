# Welcome to the Online-EDA wiki!

This is an online tool to create schematic diagrams. The electronic parts and components are are visualized by the SVG images and for establishing connections between the parts the javascript library SnapSVG is used. Snapsvg is rich in features for manipulaing the SVGs. The parts are maintained in a separate folder: Parts.

Here is the anatomy of the electronic part.All parts a grouped by default using the `<g>` tag.This is because the snap svg library cannot drag the svg parts using IDs.Also the pins of the components are made up of a `<line>` tag and a `<rect>` tag. The former is for visual representation and the latter is for establishing connections as shown in the below image.

![](https://preview.ibb.co/mHn8NQ/Screenshot_from_2017_08_27_13_08_46.png)

Once the part is added on to the DOM, the part is uniquely identified by an ID. The IDs of the parts are appended using the snapsvg library. A javascript variable keeps track of the number of components added on to the DOM. After the Ids are appended the part looks as shows in the below image.

![part anatomy](https://preview.ibb.co/iX1wP5/Screenshot.png)

![part](http://oi67.tinypic.com/2r25apy.jpg)


## Running and testing the project:

1) Download the project source code from https://github.com/arunkumar413/Online-EDA.git
2) Unzip/extract the the contents of the downloaded zip file.
3) cd to the project directory containing the files: home.html,parts.js.editor.js etc,.
4) If you're using python 3.x version on your machine execute this code:
   `python -m http.server`
5) If Python version is 2.X run:
   `python -m SimpleHTTPServer`
6) Visit http://localhost:8000/home.html to access the application.
7) By default, this will run the contents of the directory on a local web server, on port 8000. 
8) For more info on running a simple http server visit https://developer.mozilla.org/en-US/docs/Learn/Common_questions/set_up_a_local_testing_server


**Note:**  If you already have something running on port 8000, you can choose another port by running the server command followed by an alternative port number, e.g. `python -m http.server 7800` (Python 3.x) or `python -m SimpleHTTPServer 7800` (Python 2.x). 
You can then access your content at localhost:7800.