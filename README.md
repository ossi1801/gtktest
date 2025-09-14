# Install 
[GTK](https://www.gtk.org/docs/installations/)

# Build
``` cd build ```
``` cmake .. ```
``` make ```

### Or Build without cmake (your IDE/LSP might not work properly without compile_commands.json created by cmake)
``` gcc $(pkg-config --cflags gtk4) -o hello-world-gtk hello-world-gtk.c $(pkg-config --libs gtk4) ```




# Run
``` ./gtkHelloWorld ```


# Read 
[Gtk Hello World](https://www.gtk.org/docs/getting-started/hello-world/)
[CMake](https://cmake.org/cmake/help/latest/guide/tutorial/index.html)
[Clangd](https://clangd.llvm.org/config#compileflags)
[LSP (VIM)](https://gist.github.com/Strus/042a92a00070a943053006bf46912ae9)
