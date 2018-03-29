![image](https://github.com/MG-RAST/Retina/raw/master/tutorial/progress.png)  

Renders a status image of a progress with hover overs.

### options
* **width** - Default is ``400``
* **radius** - Default is ``10``
* **border** - Default is ``2``
* **placement** - Default is ``bottom``
* **data** - Array of objects that represent milestones in the progress. The objects have the following properties:
  * **name** - name of the milestone
  * **title** - title of the milestone
  * **content** - the text displayed in the hoverover
* **currentStep* - integer representing the currently active step
* **fraction** - float representing the progress of the current step. This will represent the marker position, ``0`` meaning no progress and ``1`` complete.