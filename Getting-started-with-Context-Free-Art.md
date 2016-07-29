## Getting Context Free Art

Start by [downloading the free software for your operating system](http://www.contextfreeart.org/mediawiki/index.php/Download_page).

## Important parts of the Context Free Art window
The first time you open Context Free Art, you will be greeted by this welcome screen:
![Welcome screen](https://github.com/elib/context-free/raw/feature/wikiResources/wiki-resources/welcome_screen.png)
The main window is split into three parts. The right side is the viewing area, where the resulting images are rendered. On the left there is a text editor for you to input the drawing instructions, and a smaller text area below where the program reports progress, errors, and other feedback.

Up top is the toolbar, which has a big "Render" button. Pressing this button runs the instructions in the coding area, erasing the old image and creating a new one.

## Your first image

Open a new window (**CTRL+N**, or **⌘N**).
![Blank screen](https://github.com/elib/context-free/raw/feature/wikiResources/wiki-resources/blank_screen.png)
Let's write some code in the editor on the left:
```CFDG
startshape HELLO

shape HELLO {
	SQUARE[x -2]
	CIRCLE[]
	TRIANGLE[x +2]
}
```
After pressing the Render button, the code should generate something like this:
![hello world!](https://github.com/elib/context-free/raw/feature/wikiResources/wiki-resources/1-hello.png)

A square, a circle, and a triangle appear on screen. These happen to be the shapes we defined in the code above, so let's see how they are drawn.

`SQUARE[x -2]` is a rule that tells Context Free to draw a unit square, two units left of the center (the origin). `TRIANGLE[x +2]` tells Context Free to draw a unit triangle, two units to the right of the center. And `CIRCLE[]` is a unit circle, drawn at the origin. These three directives are _rules_, or more specifically, _primitive shape_ rules. But not only that - our `shape HELLO { ... }` is also a rule.

### A note about rule-based programming

Context-Free is all about *rules*. We define rules that tell the program how to go about the drawing process. A rule can be either be *immediately drawable* (a shape or a fill), or it can call *other rules*. Any rule can be invoked at any time by any other rule - and this is why we call such languages *context-free*.

Writing for context-free languages is essentially writing a list of rules.

### Startshape

The very first line of our code is a special directive called `startshape`. This tells the interpreter which rule to start with, out of the list of rules we wrote.

### Shapes

As mentioned above, only immediately drawable rules are actually drawn to the screen. These rules are `SQUARE`, `CIRCLE`, `TRIANGLE`, and `FILL`. (See also: [[Primitive Shapes]].)

### Shape adjustments