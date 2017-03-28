## Methodicalness

This is a good lesson to introduce the concept of being methodical. In the first code along for flow control, do it in the following steps:
1.  Add a `console.log('something')` to the `greeter.js` file. 
1.  Run the code from the console using `node greeter.js`. Emphasize that you now know that you can properly run the file. If future code doesn't run, you now know that it's not because you can't run the file.
1.  Delete the console.log and add the first line of code. `const ask = require('../lib/ask.js`). But type the file extension wrong.
1.  Check that it works. It throws an error, because you have the wrong file name. Emphasize that checking your code as soon as you type helps you know what when wrong and where. Don't write more code before checking what you've got.
1.  Add the next line of code `let name...`. Run the code. Talk about what you expect to happen when this code runs.
1.  Add the first if statement. Run the code. Ask what will happen if you enter 50? What will happen if you enter 90? Check both cases.
1.  Continue in this manner, checking after each new expression, and emphasize that this makes debugging much much easier, because anytime there's a mistake, we know exactly what caused it.

Use cold calling on people to tell you what code to write. 