# Welcome to the Javascript-methods-split-and-join- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript-Repositories">project!</a></sub>

[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-different-use-of-OR-/wiki)|
[NEXT PROJECT  :arrow_forward: ](https://github.com/Incrementis/Javascript-RegExp-methods-match-and-test-/wiki)
***

In Javascript the methods [join](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/join) and [split](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/split) usability should be generally found in strings.

An example follows:

```javascript

var myString = "Hello;World!;How;are;you?";

/*
    Method split() splits the string into an array.
    The semicolon is used as argument to identify the individual array elements.
*/
var myStringArray = myString.split(";");


// Output: ["Hello", "World!", "How", "are", "you?"]
console.log(myStringArray);


/*
    Method join() joins the array elements into a string.
    the whitespace is used as argument to separate the individual array elements.
*/
var myNewString = myStringArray.join(" ");


//Outputs: "Hello World! How are you?"
console.log(myNewString);

```


## Content

The user interaction part should look like the content as seen below by starting "**index.html**" in a web browser.

![ERROR: No image found!](https://github.com/Incrementis/Javascript-methods-split-and-join-/blob/master/wiki_images/Figure1.png)

* There should be three pictures with three formulars (Distance, Speed and Acceleration)
* 🅱️ utton "_SHOW_" would use methods _**split**_ and _**join**_ when pressed
* The area "_Formular elements_" should show the seperated formular elements after "_SHOW_" is pressed
* 🅱️ utton "HIDE" should hide the formular elements in area "_Formular elements_"

The following parameters were used to draw the graphics (Distance, Speed and Acceleration):
![ERROR: No image found!](https://github.com/Incrementis/Javascript-methods-split-and-join-/blob/master/wiki_images/Figure2.png)

To use the project just download the files and execute "**index.html**". Note that all files(folder "**wiki_images**" excluded) should be placed in the same folder so that the functionality of the code is guaranteed.