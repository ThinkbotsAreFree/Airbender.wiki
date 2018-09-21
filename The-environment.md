
&nbsp;

The Airbender environment is divided in 3 zones:
* The top-left zone is the editor,
* The bottom-left zone is the terminal,
* The right-side zone is the Etherpad.

&nbsp;

![The environment](https://github.com/ThinkbotsAreFree/Airbender/blob/master/img/environment-zones.png)

&nbsp;

### The editor

The editor is a simple enhanced textarea. There is no syntax highlighting, and no line numbers.

Unlike regular textareas, it handles tabs nicely, which means you can indent your code using the Tab key as usual.

If your browser supports it, you can drag and drop a file directly in the editor to load its content automatically.

&nbsp;

### The terminal

The terminal is really old-school. There is no code completion, and no history on up/down arrows. You can't even move the cursor back and forth with the left/right arrows.

At first, you'll find these limitations really annoying. Please understand that the philosophy behind Airbender implies that you write code all in one stream, without error, without hesitation, like a calligrapher.

&nbsp;

### The Etherpad

Etherpad is a web-based collaborative real-time editor, allowing authors to simultaneously edit a text document, and see all of the participants' edits in real-time, with the ability to display each author's text in their own color. There is also a chat box in the sidebar to allow meta communication.

All users online at the same time share the very same Etherpad. It is an interaction tool.

The Etherpad will be visible if two conditions are met:
* You must be connected to the internet,
* Your screen must be wider than 1024px.

&nbsp;

### The Airbender button

Between the editor and the terminal, there is a single button, labelled "Airbender".

By default, clicking it will execute the code contained in the editor (this behavior, though, is overridable).

&nbsp;

***

Next, [First steps](https://github.com/ThinkbotsAreFree/Airbender/wiki/First-steps).