# 2um Au absorber
<img src=https://user-images.githubusercontent.com/13206395/112162183-3724b180-8bc2-11eb-842c-6ca9dc2bb5f1.png width=700px>
<img src=https://user-images.githubusercontent.com/13206395/112162193-39870b80-8bc2-11eb-9750-df11ea5b7471.png width=700px>

# Vacuum details

<img src=https://user-images.githubusercontent.com/13206395/112109845-7504e400-8b88-11eb-8934-86217dea2894.png width=500px>

# SVT details

| Layer | Number of staves | Single stave mass | Single stave dimensions |
| ------|:----------------:| :---------------: | ----------------------: |
| 1st   | 16 | 0.2563 | 0.05 x 20 x 110 |
| 2nd   | 12 | 2.5164 | 0.15 x 40 x 180 |
| 3rd   | 18 | 3.3552 | 0.15 x 40 x 240 |
| 4th   | 23 | 5.0328 | 0.15 x 40 x 360 |
| 5th   | 26 | 6.7104 | 0.15 x 40 x 480 |



# March 16, 2020
* Geometry for electron pipe and upstream pipe from vaccuum space model `Detector chamber 210211 aligned.stp`
* Detector chamber from `Detector chamber 210222.stp`

| visible photon absorbers (yellow) from `Detector chamber 210211 aligned.stp`** |
| --- |
| the absorbers are on both sides, even though only one side is clearly visible <br> <img src=https://user-images.githubusercontent.com/13206395/111383676-ed4a4180-867e-11eb-8e1d-f35ac00edcdd.png width=1000px> |

| **electron pipe with a slit and varying radius from `Detector chamber 210211 aligned.stp`** |
| ---- |
|<img src=https://user-images.githubusercontent.com/13206395/111381439-1917f800-867c-11eb-8169-f4d5ab7a8a64.png width=1000px>|


# February 2020 (DEPRECATED)
* Simulation has an upstream pipe from vacuum space model `Electron beam pipe 200818.stp`
* Detector chamber from `Detector chamber 3-20-20.stp`

### photon absorbers
<img src=https://user-images.githubusercontent.com/13206395/109675678-ffd45f00-7b45-11eb-825b-309d9922fb16.png width=1000px>

***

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
