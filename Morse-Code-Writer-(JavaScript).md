The Morse Code Writer has 4 main methods that make it work; 

    buildStrings(Telegraph obj)
    mouseDown(Telegraph obj)
    mouseUp(Telegraph obj)
    output(Telegraph obj, "Morse Symbol", "Latin Letter");

There is a 5th one but it just gets the time which is still very important.

The buildStrings needs to be put into motion by something normally a <body onload="some_function()">. But on call it once per object.  The buildStrings will call its self after at intervals of the _dit (160 milsec).
buildString's task is to check if enough time has pasted between each of the Morse Code symbols being created to determine if the user is typing out the same letter or new letter.
If not enough time has passed has passed for a new letter then the buildString will end.
if enough time has passed form the button not being pressed buildString looks over the mosreCodeBuffer and sees if there are any matches to the dictionary.  If there are it calls output function with the corresponding letter and clears the buffer for the next letter.  If the letter doesn't match the anything in the dictionary.  builder clears the buffer and places a question mark in the output function.