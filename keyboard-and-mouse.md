The keyboard and mouse are set up in objects, so you can easily access their info.

ex: &nbsp; &nbsp; `coords.x = mouse.x + 50;`

<br>

Here is a list of the mouse and keyboard properties:

--- mouse ---

- mouse x and y (number)

	- This is the position of the mouse relative to the window.

- mouse.moved (function variable)

	- This is executed when the mouse is moved.

- mouse.down and mouse.up (function variable)

	- This is executed when the mouse button is pressed or lifted.

- mouse.pressed (boolean)

	- This variable identifies whether the mouse is currently being pressed.


- mouse.cursor (css) (string)

	- Use this to change the CSS value of the cursor.

--- keyboard ---

- key.pressed (function variable)

	- This is executed on key press.

- key.name (string)

	- This is the name of the key that is being pressed.