# February 2020
* Simulation has an upstream pipe from August 2020
* New version from November 2020 is available


***

### photon absorbers for Nov 2020

![image](https://user-images.githubusercontent.com/13206395/109675644-f814ba80-7b45-11eb-93fd-d12f4cd31f96.png)

#### zoomed version
![image](https://user-images.githubusercontent.com/13206395/109675662-fba84180-7b45-11eb-863e-9faf96c26f65.png)

***

### photon absorbers for August 2020 **(in simulation)**


![image](https://user-images.githubusercontent.com/13206395/109675678-ffd45f00-7b45-11eb-825b-309d9922fb16.png)


# Appendix
## FreeCAD commands:
* Compound, Union, Refine shape, 3D offset (fill solid)

* Make shell:<br>
`shell = Part.makeShell(objectlist)`<br>
`Part.show(shell)`

* rotate:<br>
`import Draft`<br>
`from FreeCAD import Vector`<br>
`Draft.rotate(Gui.Selection.getSelection(), 90, center=Vector(0,0,0), axis=Vector(0,1,0), copy=False)`<br>

* export:<br>
`[Mesh.export([o], '/home/user/'+o.Label.replace(' ','_')+'.stl') for o in Gui.Selection.getSelection()]`<br>
