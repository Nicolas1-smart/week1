# Our coding style

1. Use names that say what the value is, not short letters.
   Example: `word` in all three files, not `w` or `x`.

2. Indent the code inside a block in the same way everywhere.
   Example: in `hello.c` the lines inside `main()` and the `for` loop are indented with four spaces.

3. Add a short comment only where the code is not easy to understand.
   Example: `# [::-1] reverses the string` above `print(word[::-1])` in `hello.py`.

4. Give each program one clear job and keep it small.
   Example: each hello file only prints a greeting and the reversed word, nothing else.

5. Follow the punctuation rules of the language you are writing.
   Example: statements end with `;` in `hello.js` and `hello.c`, but not in `hello.py`.

6. Do not leave old or commented-out code lying around.
   Example: once the reverse works, delete any earlier version instead of keeping it as a comment.

7. Keep the same behaviour across different versions of the program.
   Example: all three files print `Hello!` and then `erutcurtsarfni`, so the output matches.

8. Every project has a README that explains how to run it.
   Example: the README lists `python hello.py`, `node hello.js` and `gcc hello.c -o hello`.
