add_executable(sfml_game main.cpp)
target_link_libraries(sfml_game PRIVATE ImGui-SFML::ImGui-SFML)
target_compile_features(sfml_game PRIVATE cxx_std_23)
