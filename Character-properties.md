**type**
- This specifies the type of character. If the type is an image, add a "source" property including the URL.

- Input: "image", "html"

- Example: `type: "image"`

<br>

**contents**
- This is the html code for the character.

- Input: string, number

- Example: `contents: "<p>hi</p>"`

<br>

**position**
- This specifies the position relative to the top left corner of the window.

- Input: number, none

- Example: `x:0, y: 23`

 <br>

**width/height**
- This specifies the width/height of the character (in pixels).

- Input: number, none

- Example: `width: 60, height: 23`

 <br>

**selectable**
- This property determines if the character is selectable or not. 

- Input: Boolean

- Example: `selectable: false`

<br>

**onclick, onmouseover**
- These functions will be declared when the mouse clicks or moves on the character.

- Input: function

- Example: `onclick: function(){}` `onmouseover: function(){}`

<br>

**visible**
- This changes the visibility of the character.

- Input: Boolean

- Example: `visible: false`

<br>

**color**
- This changes the color of the character (CSS)

- Input: string holding CSS color

- Example: `color: "blue"`

<br>

**background-color**
- This changes the background  color of the character (CSS)

- Input: string holding CSS color

- Example: `background: "blue"`

<br>

**Rotation**

- This changes the rotation of the character.

- Input: number

- Example: `rotate: 26`