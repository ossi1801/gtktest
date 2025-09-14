cmake_minimum_required(VERSION 3.10)

project(gtkHelloWorld)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON) # this makes cmake create
                                      # compile_commands.json in the build dir
                                      # and then use either a .clangd file or
                                      # symlink to point clangd to it.

add_executable(gtkHelloWorld hello-world-gtk.c)

find_package(PkgConfig REQUIRED)
pkg_check_modules(GTK REQUIRED IMPORTED_TARGET gtk4>=4.14)
target_link_libraries(gtkHelloWorld PRIVATE PkgConfig::GTK)

# file(GLOB_RECURSE sources "${CMAKE_SOURCE_DIR}/src/*.c"
# "${CMAKE_SOURCE_DIR}/src/*.cpp" ) Add precompiler definitions like that:
# add_definitions(-DSOME_DEFINITION) add_executable(my_app ${sources})
