cmake_minimum_required(VERSION 4.1.1)

project(
  sfml_game
  LANGUAGES CXX
  VERSION 0.1.0)

set(CMAKE_POLICY_VERSION_MINIMUM 4.1.1)
set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

add_subdirectory(dependencies)
add_subdirectory(src)
