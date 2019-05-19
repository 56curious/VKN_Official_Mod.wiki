There are various functions that are in the pack that can be used for mission makers. Below are some details and their useage. The Camera setup, EMP and Monsoon functions have been used with permission given by Alias (Original author). These have then been adapated further to fit our needs.

## Camera Creator
The camera creator can allow mission makers to setup a camera with given paramters. The effect can be stackable, meaning you can call the function multiple times to make a multiple scenes in a single intro script. The syntax is as follows:

      0: STRING - Name of object where camera is created.
      1: STRING - Name of the object where the camera will move to.
      2: STRING - Name of the target object the camera will face.
      3: NUMBER - Time in seconds in which the camera will be around.
      4: NUMBER - Accepted values: 0.01 to 2, FOV (field of view) value for initial position.
      5: NUMBER - Accepted values: 0.01 to 2, FOV (field of view) value for final position.
      6: BOOLEAN - If camera will be attached to a moving object. (True = Yes, False = No).
      7: DISTANCE - relative position to the attached object on x coordinate
      8: DISTANCE - relative position to the attached object on y coordinate
      9: DISTANCE - relative position to the attached object on z coordinate
      10: BOOLEAN - If camera shot is last shot of scene. (True = Yes, False = No).
