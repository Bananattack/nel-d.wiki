[[Home]] - [[Compiler Usage]]

Usage: `./nel [... arg]`<br>
where args can can be one of the following:

* `input_filename` -
  The name of the nel source file to compile.
* `-o output_filename` -
  The name of the .nes rom file to generate.
  (defaults to `input_filename` + '.nes').
* `-h` or `--help` -
  A usage message, similar to the descriptions on this page.

For example, to compile "test.nel", you could simply run `./nel test.nel`

If the file successfully compiles, this will output a file named test.nes.