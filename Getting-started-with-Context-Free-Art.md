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

Let's take a closer look at what we have.

### Rules
### Shapes
### Shape adjustments