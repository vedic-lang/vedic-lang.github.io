---
sort: 2
---
## 🤔 How To Use

If installation steps are done Congratulations on installing **vedic**!

to verify that it works type `vedic -v` in your terminal, after you have verified that it works, Now it is time to understand more about it.

If you want a quick and concise tutorial on how to use the vedic tool simply run `vedic --help` and it will give you a short description of each option, here this will go into more detail.

```bash
Vedic v3.1.2

Vedic is a programming language that is designed to be easy to learn and use.

Developed by: Pt. Prashant Tripathi

Usage: vedic [--option] [path/to/script.ved]

Options:
-h, --help      Show this vedic cli help message
-v, --version   Print version number
-r, --repl      Run the vedic repl
install [name]  Install an indexed library, or restore project dependencies
format <path>   Format a Vedic source file or every Vedic file in a directory

Examples:
➤ to run a vedic script
	vedic script.ved

➤ to start the vedic repl
	vedic -r

➤ to format a source file or directory recursively
	vedic format script.ved
	vedic format ./examples
```

### Using the REPL

Run `vedic -r` to try Vedic one line at a time. Variables and functions you define stay available on the following lines, and a runtime error only reports the problem, so you can keep going. Type `#exit` or `#निर्गम` (or send end of input) to leave. The REPL needs Vedic 3.1.2 or newer; older versions crash on the first line.

```bash
$ vedic -r
> मान क = ५;
> वद(क + १);
६
> #exit
Exiting the REPL...
```

Now that you understand this, go to the directory you wish to have your program in create a `.ved` file (alternatively you can use `.veda` or `.vedic`) and start on [Hello World!](./hello-world.md)
