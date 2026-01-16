cmake_minimum_required(VERSION 3.10)
project(STM32RendererApplication C)

add_executable(${PROJECT_NAME} Application.c)
#target_link_libraries(${PROJECT_NAME} PRIVATE)
target_include_directories(${PROJECT_NAME} PRIVATE ${CMAKE_CURRENT_LIST_DIR})
