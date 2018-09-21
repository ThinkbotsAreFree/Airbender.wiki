&nbsp;

### Setup

Airbender is a stack-oriented programming language. It has a program stack, that we call "yang", and a data stack, that we call "yin".

Let's play a bit with simple manipulations.

Open the environment in another window, and place windows side-by-side, to read this documentation and use the environment at the same time.

Once done, in the terminal, type `1 2 3 print` and press Enter. The interpreter prints `3`.

&nbsp;

### Step by step playback

What happened?

When you pressed Enter, the elements `1`, `2`, `3` and `print` were pushed on Airbender's program stack, the "yang". The program stack is where the currently executing program is stored.

`1` was the first element to get out of yang. Since it's a value, it got pushed on the data stack, the "yin". Then came `2` and `3`, which were also values. They got pushed on yin too.

Then came `print`, which is a built-in word. The effect of `print` is to pop the top-most element from the data stack, and print it on the terminal. Since `3` was the top-most element of yin, it got printed.

&nbsp;

### Yin is persistent

Type `print` again, and press Enter. The interpreter prints `2`.

This is because the data stack is not erased after each command you type. Instead, it remembers its content, and keeps it available for you to continue working on it.

After popping `3` to print it, the next element `2`, which were under `3`, became the top-most element of yin. Hence when you typed `print`, `2` got printed.

&nbsp;

### Showing yin

You can see the content of yin by typing `yin print`. The interpreter prints `yin(1)`, which is the current state of the data stack. It contains only `1`.

The `yin` word pushes a representation of the data stack on the data stack.