# Welcome to the ink.js wiki!

To use ink, add this script to your HTML:

     <script src="https://coolprofessor.github.io/ink.js/ink.min.js" > </script>

<br>

To add a character, create an object with its properties.

    Banana = {
    	type: "image",
		source: "banana.jpg",
 		width: 25,
 		x: 0,
 		y:0,
    };
[character properties](https://github.com/coolprofessor/ink.js/wiki/Character-properties)

<br>
 
Next, add it's name to the layer list to tell the computer to render it.

    layerList = [ Banana ];

> layerList tells in what order characters overlap. If an object is not listed here, it will be ignored and can be used normally.

<br>

Finally, to add functionality, use the forever function to repeat the code indefinitely.


	function forever(){
		Banana.x = mouse.x;
		Banana.y = mouse.y;
	}

<br>
