# Welcome to the Online-EDA wiki!

This is an online tool to create schematic diagrams. The electronic parts and components are are visualized by the SVG images and for establishing connections between the parts the javascript library SnapSVG is used. Snapsvg is rich in features for manipulaing the SVGs. The parts are maintained in a separate folder: Parts.

Here is the anatomy of the electronic part.All parts a grouped by default using the `<g>` tag.This is because the snap svg library cannot drag the svg parts using IDs.Also the pins of the components are made up of a `<line>` tag and a `<rect>` tag. The former is for visual representation and the latter is for establishing connections as shown in the below image.

![](https://preview.ibb.co/mHn8NQ/Screenshot_from_2017_08_27_13_08_46.png)

Once the part is added on to the DOM, the part is uniquely identified by an ID. The IDs of the parts are appended using the snapsvg library. A javascript variable keeps track of the number of components added on to the DOM. After the Ids are appended the part looks as shows in the below image.

![part anatomy](https://preview.ibb.co/iX1wP5/Screenshot.png)

![part](http://oi67.tinypic.com/2r25apy.jpg)