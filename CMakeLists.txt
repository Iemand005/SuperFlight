cmake_minimum_required(VERSION 3.15)
cmake_policy(SET CMP0091 NEW)
project(SuperFlight)

include("${CMAKE_CURRENT_SOURCE_DIR}/../FenixEngine/cmake/FenixGame.cmake")

add_compile_definitions(AUDIO_CLIENT_PROPERTIES_ENUM_DEFINED)

set(FE_EXCLUDE_JOLT OFF CACHE BOOL "Disable JOLT" FORCE)
option(SUPERFLIGHT_USE_VULKAN "Use Vulkan for SuperFlight rendering" ON)
if(EMSCRIPTEN)
  set(SUPERFLIGHT_USE_VULKAN OFF CACHE BOOL "Use Vulkan for SuperFlight rendering" FORCE)
endif()

fenix_find_engine()
fenix_collect_imgui_sources(IMGUI_SOURCE_FILES)

fenix_add_game_target(SuperFlight
  ANDROID_MAIN
  WIN32_EXE
  SOURCES main.cpp
  IMGUI_SOURCES ${IMGUI_SOURCE_FILES}
)
set(SUPERFLIGHT_TARGET SuperFlight)

fenix_configure_game_target(${SUPERFLIGHT_TARGET}
  PCH
  PIPEWIRE_X11
  VULKAN_DEFINE
)

if(SUPERFLIGHT_USE_VULKAN AND (ANDROID OR EMSCRIPTEN OR FE_EXCLUDE_VULKAN))
  message(FATAL_ERROR "SUPERFLIGHT_USE_VULKAN requires the desktop Vulkan backend.")
endif()
if(SUPERFLIGHT_USE_VULKAN)
  target_compile_definitions(${SUPERFLIGHT_TARGET} PRIVATE SUPERFLIGHT_USE_VULKAN)
endif()

if(MSVC)
  target_compile_options(${SUPERFLIGHT_TARGET} PRIVATE /EHsc)
  add_compile_options(/RTC1)
endif()

# Resources / shaders (SuperFlight-specific layout)
if(NOT ANDROID)
  set(RESOURCE_SRC_DIR ${CMAKE_CURRENT_SOURCE_DIR}/resources)
  set(RESOURCE_OUT_DIR ${CMAKE_CURRENT_BINARY_DIR}/resources)

  add_custom_target(CopyResources_SuperFlight ALL
    COMMAND ${CMAKE_COMMAND} -E copy_directory ${RESOURCE_SRC_DIR} ${RESOURCE_OUT_DIR}
    COMMENT "Copying SuperFlight resources to ${RESOURCE_OUT_DIR}"
  )
  add_dependencies(${SUPERFLIGHT_TARGET} CopyResources_SuperFlight)

  if(SUPERFLIGHT_USE_VULKAN)
    if(Vulkan_GLSLC_EXECUTABLE AND EXISTS "${Vulkan_GLSLC_EXECUTABLE}")
      set(GLSLC "${Vulkan_GLSLC_EXECUTABLE}")
    else()
      if(GLSLC AND NOT EXISTS "${GLSLC}")
        unset(GLSLC CACHE)
      endif()
      find_program(GLSLC glslc HINTS $ENV{VULKAN_SDK}/Bin $ENV{VULKAN_SDK}/bin)
    endif()

    if(NOT GLSLC)
      message(FATAL_ERROR "SUPERFLIGHT_USE_VULKAN requires glslc. Set VULKAN_SDK or install the Vulkan SDK.")
    endif()

    set(SHADER_SRC_DIR ${RESOURCE_SRC_DIR}/shaders)
    set(SHADER_OUT_DIR ${RESOURCE_OUT_DIR}/shaders)
    file(MAKE_DIRECTORY ${SHADER_OUT_DIR})
    set(SHADER_SOURCES
      ${SHADER_SRC_DIR}/VertexShader_vk.glsl
      ${SHADER_SRC_DIR}/FragmentShader_vk.glsl
      ${SHADER_SRC_DIR}/VertexShader_vk_foxcraft.glsl
      ${SHADER_SRC_DIR}/FragmentShader_vk_array.glsl
    )
    foreach(SHADER ${SHADER_SOURCES})
      get_filename_component(SHADER_NAME ${SHADER} NAME_WE)
      if(${SHADER_NAME} MATCHES ".*Fragment.*")
        set(SHADER_STAGE frag)
      else()
        set(SHADER_STAGE vert)
      endif()
      set(SPIRV_OUTPUT ${SHADER_OUT_DIR}/${SHADER_NAME}.spv)
      add_custom_command(
        OUTPUT ${SPIRV_OUTPUT}
        COMMAND ${GLSLC} -fshader-stage=${SHADER_STAGE} --target-env=vulkan1.0 -DFE_VULKAN ${SHADER} -o ${SPIRV_OUTPUT}
        DEPENDS ${SHADER}
        COMMENT "Compiling ${SHADER_NAME} -> ${SHADER_NAME}.spv"
        VERBATIM
      )
      list(APPEND SPIRV_OUTPUTS ${SPIRV_OUTPUT})
    endforeach()
    add_custom_target(SPIRV_ShadersSuperFlight ALL DEPENDS ${SPIRV_OUTPUTS})
    add_dependencies(SPIRV_ShadersSuperFlight CopyResources_SuperFlight)
    add_dependencies(${SUPERFLIGHT_TARGET} SPIRV_ShadersSuperFlight)
  endif()

  add_custom_command(TARGET ${SUPERFLIGHT_TARGET} POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_directory ${RESOURCE_OUT_DIR} $<TARGET_FILE_DIR:${SUPERFLIGHT_TARGET}>/resources
    COMMENT "Copying SuperFlight resources next to the executable"
  )
  set(ASSETS_SRC_DIR ${CMAKE_CURRENT_SOURCE_DIR}/../Assets)
  if(EXISTS ${ASSETS_SRC_DIR})
    add_custom_command(TARGET ${SUPERFLIGHT_TARGET} POST_BUILD
      COMMAND ${CMAKE_COMMAND} -E copy_directory ${ASSETS_SRC_DIR} $<TARGET_FILE_DIR:${SUPERFLIGHT_TARGET}>/Assets
      COMMENT "Copying shared Assets next to the executable"
    )
  endif()
endif()
