set(SFML_VERSION 3.0.1)
set(IMGUI_VERSION 1.92.2b)
set(IMGUI_SFML_VERSION 3.0)

include(FetchContent)

# SFML
FetchContent_Declare(
  sfml URL "https://github.com/SFML/SFML/archive/${SFML_VERSION}.zip")
add_subdirectory(sfml)

# Dear ImGui
FetchContent_Declare(
  imgui URL "https://github.com/ocornut/imgui/archive/v${IMGUI_VERSION}.zip")

FetchContent_MakeAvailable(imgui)

# ImGui-SFML
FetchContent_Declare(
  imgui-sfml
  URL "https://github.com/SFML/imgui-sfml/archive/v${IMGUI_SFML_VERSION}.zip")

add_subdirectory(imgui-sfml)
