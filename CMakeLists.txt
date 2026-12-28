# Killzone: Liberation static recompilation - build.  -> T-2.9, D4
#
# Before configuring, produce the generated C (never committed, it is derived from the game):
#   python tools/kzl/extract.py <your ISO>
#   python tools/kzl/gen.py
#
# Windows: configure with the "clang-cl" preset (CMakePresets.json). The generated code uses GNU C
# (__builtin_clz, statement expressions), which MSVC cl rejects, so clang-cl is required (F-045).
cmake_minimum_required(VERSION 3.25)
project(KZLRecomp LANGUAGES C CXX)
if(APPLE)
  enable_language(OBJCXX)
  enable_language(ASM)
endif()

set(KZL_GEN_DIR "${CMAKE_SOURCE_DIR}/build/kzl/gen" CACHE PATH "Directory written by tools/kzl/gen.py")
set(PSP_RECOMP_DIR "${CMAKE_SOURCE_DIR}/external/psp-recomp" CACHE PATH "sal063 fork (submodule)")

option(KZL_ENABLE_D3D12 "Build the SDL3/D3D12 renderer" OFF)
if(APPLE)
  set(_KZL_VULKAN_DEFAULT ON)
else()
  set(_KZL_VULKAN_DEFAULT OFF)
endif()
option(KZL_ENABLE_VULKAN
       "Build the SDL3/Vulkan renderer"
       ${_KZL_VULKAN_DEFAULT})
option(KZL_FETCH_SDL3
       "Download the pinned SDL3 development package when it is not installed"
       ON)
option(KZL_RUNTIME_ONLY "Compile the redistributable runtime without generated game code" OFF)
option(KZL_ENABLE_INSTRUCTION_TRACE "Keep per-instruction trace hooks in generated game code" OFF)
if(NOT EXISTS "${PSP_RECOMP_DIR}/src/rt/recomp.h")
  message(FATAL_ERROR "PSP_RECOMP_DIR is not a psp-recomp checkout")
endif()
if(KZL_ENABLE_D3D12 AND NOT WIN32)
  message(FATAL_ERROR "The D3D12 renderer requires Windows")
endif()
if(NOT WIN32 AND NOT KZL_ENABLE_VULKAN)
  message(FATAL_ERROR
    "Non-Windows builds require KZL_ENABLE_VULKAN=ON for the SDL3 presenter")
endif()
if(KZL_ENABLE_D3D12 OR KZL_ENABLE_VULKAN)
  if(NOT EXISTS "${PSP_RECOMP_DIR}/src/rt/texture_scaler.cpp" OR
     NOT EXISTS "${PSP_RECOMP_DIR}/third_party/xbrz/xbrz.cpp")
    message(FATAL_ERROR
      "Hardware rendering requires psp-recomp commit 138c2b8 or newer")
  endif()
  find_package(SDL3 CONFIG QUIET COMPONENTS SDL3-shared)
  if(NOT SDL3_FOUND)
    if(NOT KZL_FETCH_SDL3 OR NOT WIN32)
      message(FATAL_ERROR
        "SDL3 was not found. Set SDL3_DIR (Homebrew: brew install sdl3).")
    endif()
    include(FetchContent)
    FetchContent_Declare(kzl_sdl3
      URL
        "https://github.com/libsdl-org/SDL/releases/download/release-3.2.20/SDL3-devel-3.2.20-VC.zip"
      URL_HASH
        "SHA256=33968846724F8B68D58AD0B42274E00E845FB4B35C0AC88CEDBE023A755116D4"
      DOWNLOAD_EXTRACT_TIMESTAMP TRUE)
    FetchContent_GetProperties(kzl_sdl3)
    if(NOT kzl_sdl3_POPULATED)
      if(POLICY CMP0169)
        cmake_policy(PUSH)
        cmake_policy(SET CMP0169 OLD)
      endif()
      FetchContent_Populate(kzl_sdl3)
      if(POLICY CMP0169)
        cmake_policy(POP)
      endif()
    endif()
    find_path(KZL_SDL3_CONFIG_DIR SDL3Config.cmake
      PATHS
        "${kzl_sdl3_SOURCE_DIR}/cmake"
        "${kzl_sdl3_SOURCE_DIR}/SDL3-3.2.20/cmake"
      NO_DEFAULT_PATH)
    if(NOT KZL_SDL3_CONFIG_DIR)
      message(FATAL_ERROR
        "The pinned SDL3 package did not contain SDL3Config.cmake")
    endif()
    set(SDL3_DIR "${KZL_SDL3_CONFIG_DIR}" CACHE PATH
        "Directory containing SDL3Config.cmake" FORCE)
    find_package(SDL3 CONFIG REQUIRED COMPONENTS SDL3-shared)
  endif()
endif()
if(KZL_ENABLE_D3D12)
  find_package(SDL3 CONFIG REQUIRED COMPONENTS SDL3-shared)
  find_package(Python3 REQUIRED COMPONENTS Interpreter)
  set(KZL_DXC_EXECUTABLE "" CACHE FILEPATH "Optional explicit path to dxc.exe")
  set(_KZL_DXC_ARGS)
  if(KZL_DXC_EXECUTABLE)
    list(APPEND _KZL_DXC_ARGS --dxc "${KZL_DXC_EXECUTABLE}")
  endif()
  add_custom_target(kzl_d3d12_shaders
    COMMAND "${Python3_EXECUTABLE}"
            "${PSP_RECOMP_DIR}/tools/compile_d3d12_shaders.py" ${_KZL_DXC_ARGS}
    VERBATIM)
  add_custom_target(kzl_d3d12_shaders_check
    COMMAND "${Python3_EXECUTABLE}"
            "${PSP_RECOMP_DIR}/tools/compile_d3d12_shaders.py" ${_KZL_DXC_ARGS} --check
    VERBATIM)
endif()
if(KZL_ENABLE_VULKAN)
  if(WIN32 AND NOT DEFINED Vulkan_ROOT AND "$ENV{VULKAN_SDK}" STREQUAL "")
    file(GLOB KZL_VULKAN_SDKS LIST_DIRECTORIES TRUE "C:/VulkanSDK/*")
    list(SORT KZL_VULKAN_SDKS COMPARE NATURAL ORDER DESCENDING)
    foreach(KZL_VULKAN_SDK IN LISTS KZL_VULKAN_SDKS)
      if(EXISTS "${KZL_VULKAN_SDK}/Include/vulkan/vulkan.h")
        set(Vulkan_ROOT "${KZL_VULKAN_SDK}")
        message(STATUS "Using Vulkan SDK ${Vulkan_ROOT}")
        break()
      endif()
    endforeach()
  endif()
  find_package(Vulkan REQUIRED)
  set(_KZL_GLSLANG_ARGS)
  if(Vulkan_GLSLANG_VALIDATOR_EXECUTABLE)
    list(APPEND _KZL_GLSLANG_ARGS
      --glslang "${Vulkan_GLSLANG_VALIDATOR_EXECUTABLE}")
  endif()
  add_custom_target(kzl_vulkan_shaders
    COMMAND "${Python3_EXECUTABLE}"
            "${PSP_RECOMP_DIR}/tools/compile_vulkan_shaders.py"
            ${_KZL_GLSLANG_ARGS}
    VERBATIM)
  add_custom_target(kzl_vulkan_shaders_check
    COMMAND "${Python3_EXECUTABLE}"
            "${PSP_RECOMP_DIR}/tools/compile_vulkan_shaders.py"
            ${_KZL_GLSLANG_ARGS} --check
    VERBATIM)
endif()

if(NOT KZL_RUNTIME_ONLY AND CMAKE_C_COMPILER_ID STREQUAL "MSVC")
  message(FATAL_ERROR "MSVC cl cannot compile the generated GNU C; configure with clang-cl (preset 'clang-cl').")
endif()
if(CMAKE_C_SIMULATE_ID STREQUAL "MSVC")
  get_filename_component(KZL_CLANG_BIN_DIR "${CMAKE_C_COMPILER}" DIRECTORY)
  set(KZL_LLVM_LIB "${KZL_CLANG_BIN_DIR}/llvm-lib.exe")
  if(NOT EXISTS "${KZL_LLVM_LIB}")
    message(FATAL_ERROR "clang-cl requires llvm-lib.exe next to the compiler: ${KZL_LLVM_LIB}")
  endif()
  set(CMAKE_AR "${KZL_LLVM_LIB}")
endif()

if(CMAKE_C_SIMULATE_ID STREQUAL "MSVC")  # clang-cl
  set(KZL_FP_FLAGS /fp:precise /clang:-ffp-contract=off /clang:-fno-strict-aliasing)
else()
  set(KZL_FP_FLAGS -ffp-contract=off -fno-strict-aliasing)
endif()

if(NOT KZL_RUNTIME_ONLY)
  file(GLOB KZL_HOT_GEN_SRCS CONFIGURE_DEPENDS
       "${KZL_GEN_DIR}/kzl_recomp_hot_[0-9][0-9][0-9].c")
  file(GLOB KZL_COLD_GEN_SRCS CONFIGURE_DEPENDS
       "${KZL_GEN_DIR}/kzl_recomp_cold_[0-9][0-9][0-9].c")
  file(GLOB KZL_LEGACY_GEN_SRCS CONFIGURE_DEPENDS
       "${KZL_GEN_DIR}/kzl_recomp_[0-9][0-9][0-9].c")
  set(KZL_REGISTER_SRC "${KZL_GEN_DIR}/kzl_recomp_register.c")
  if(KZL_HOT_GEN_SRCS OR KZL_COLD_GEN_SRCS)
    if(KZL_LEGACY_GEN_SRCS)
      message(FATAL_ERROR "Mixed legacy and hot/cold generated files in ${KZL_GEN_DIR}; rerun tools/kzl/gen.py")
    endif()
    set(KZL_GEN_SRCS ${KZL_HOT_GEN_SRCS} ${KZL_COLD_GEN_SRCS} "${KZL_REGISTER_SRC}")
    set(_KZL_OPTIMIZED_SPLIT ON)
  else()
    set(KZL_GEN_SRCS ${KZL_LEGACY_GEN_SRCS} "${KZL_REGISTER_SRC}")
    set(_KZL_OPTIMIZED_SPLIT OFF)
  endif()
  if(NOT EXISTS "${KZL_REGISTER_SRC}")
    set(KZL_GEN_SRCS)
  endif()
  if(NOT KZL_GEN_SRCS)
    message(FATAL_ERROR "No generated code in ${KZL_GEN_DIR}. Run tools/kzl/extract.py <ISO> and tools/kzl/gen.py first.")
  endif()
  list(LENGTH KZL_GEN_SRCS _n)
  message(STATUS "KZL generated translation units: ${_n}")

  # Recompiled game code. Float behaviour must match the PSP: no FMA contraction, no fast-math (F-013).
  add_library(kzl_game STATIC ${KZL_GEN_SRCS})
  target_include_directories(kzl_game PRIVATE "${PSP_RECOMP_DIR}/src/rt" "${KZL_GEN_DIR}")
  target_compile_definitions(kzl_game PRIVATE
    "SR_ENABLE_INSTRUCTION_TRACE=$<BOOL:${KZL_ENABLE_INSTRUCTION_TRACE}>")
  if(_KZL_OPTIMIZED_SPLIT)
    if(CMAKE_C_SIMULATE_ID STREQUAL "MSVC")
      set(_KZL_HOT_OPT /O2)
      set(_KZL_COLD_OPT /O1)
    else()
      set(_KZL_HOT_OPT -O2)
      set(_KZL_COLD_OPT -O1)
    endif()
    set_source_files_properties(${KZL_HOT_GEN_SRCS}
      PROPERTIES COMPILE_OPTIONS "$<$<CONFIG:Release>:${_KZL_HOT_OPT}>")
    set_source_files_properties(${KZL_COLD_GEN_SRCS} "${KZL_REGISTER_SRC}"
      PROPERTIES COMPILE_OPTIONS "$<$<CONFIG:Release>:${_KZL_COLD_OPT}>")
    list(LENGTH KZL_HOT_GEN_SRCS _hot_n)
    list(LENGTH KZL_COLD_GEN_SRCS _cold_n)
    message(STATUS "KZL generated optimization: ${_hot_n} hot TUs at O2, ${_cold_n} cold TUs at O1")
  endif()
  if(CMAKE_C_SIMULATE_ID STREQUAL "MSVC")
    target_compile_options(kzl_game PRIVATE /W3 ${KZL_FP_FLAGS})
  else()
    target_compile_options(kzl_game PRIVATE -Wall -Wno-unused-label ${KZL_FP_FLAGS})
  endif()
endif()

# sal063 runtime (HLE kernel, scheduler, ISO, media, GDI window, software GE) plus its
# bring-up driver. SDL3/D3D12 is optional; SDL3/Vulkan remains outside the root build.  -> T-3.1, T-4.2
set(RT "${PSP_RECOMP_DIR}/src/rt")
set(KZL_PLATFORM_SRCS ${RT}/platform.c)
if(APPLE)
  list(APPEND KZL_PLATFORM_SRCS ${RT}/fiber_arm64.S)
endif()
set(AT3 "${PSP_RECOMP_DIR}/third_party/at3_standalone")
set(KZL_AT3_SRCS
  ${AT3}/atrac.cpp
  ${AT3}/atrac3.cpp
  ${AT3}/atrac3plus.cpp
  ${AT3}/atrac3plusdec.cpp
  ${AT3}/atrac3plusdsp.cpp
  ${AT3}/get_bits.cpp
  ${AT3}/compat.cpp
  ${AT3}/fft.cpp
  ${AT3}/mem.cpp
  ${RT}/atrac_decode.cpp)
add_library(kzl_at3 STATIC ${KZL_AT3_SRCS})
target_include_directories(kzl_at3 PRIVATE "${AT3}" "${RT}")
target_compile_features(kzl_at3 PRIVATE cxx_std_17)
if(MSVC)
  target_compile_options(kzl_at3 PRIVATE /W3 /fp:precise)
  if(CMAKE_CXX_COMPILER_ID MATCHES "Clang")
    target_compile_options(kzl_at3 PRIVATE /clang:-ffp-contract=off)
  endif()
else()
  target_compile_options(kzl_at3 PRIVATE -Wall -Wextra -ffp-contract=off)
endif()

set(SAVEDATA_CRYPTO "${PSP_RECOMP_DIR}/third_party/ppsspp_savedata")
set(KZL_SAVEDATA_CRYPTO_SRCS
  ${SAVEDATA_CRYPTO}/AES.c
  ${SAVEDATA_CRYPTO}/SHA1.c
  ${SAVEDATA_CRYPTO}/bn.c
  ${SAVEDATA_CRYPTO}/ec.c
  ${SAVEDATA_CRYPTO}/kirk_engine.c
  ${SAVEDATA_CRYPTO}/chnnlsv.cpp
  ${RT}/savedata_crypto.cpp)
add_library(kzl_savedata_crypto STATIC ${KZL_SAVEDATA_CRYPTO_SRCS})
target_include_directories(kzl_savedata_crypto PRIVATE
  "${SAVEDATA_CRYPTO}" "${RT}")
target_compile_features(kzl_savedata_crypto PRIVATE cxx_std_17)
if(MSVC)
  target_compile_options(kzl_savedata_crypto PRIVATE /W1)
  if(CMAKE_C_COMPILER_ID MATCHES "Clang")
    target_compile_options(kzl_savedata_crypto PRIVATE
      /clang:-Wno-unused-const-variable
      /clang:-Wno-unused-parameter)
  endif()
else()
  target_compile_options(kzl_savedata_crypto PRIVATE
    -Wall -Wextra
    -Wno-unused-parameter
    -Wno-unused-const-variable)
endif()

set(KZL_RUNTIME_SRCS
  ${RT}/recomp.c ${RT}/dispatch_table.c ${RT}/fpu_mode.c ${RT}/fps_counter.c
  ${KZL_PLATFORM_SRCS} ${RT}/perf_stats.c ${RT}/display_state.c
  ${RT}/host_lifecycle.c ${RT}/log_file.c
  ${RT}/interp_runtime.cpp
  ${PSP_RECOMP_DIR}/src/ref/interp.cpp
  ${RT}/module.c ${RT}/vfpu_interp.c ${RT}/vfpu_asin.c ${RT}/hle.c
  ${RT}/memstick_state.c ${RT}/net.c ${RT}/kmem.c ${RT}/intr.c
  ${RT}/gelist.c ${RT}/callback.c ${RT}/sched.c
  ${RT}/iso.c ${RT}/mpeg.c ${RT}/pgf.c
  ${RT}/settings_path.c ${RT}/graphics_config.c ${RT}/graphics_auto.c
  ${RT}/input_config.c ${RT}/input_script.c ${RT}/kzl_twinstick.c
  ${RT}/startup_check.c
  ${RT}/audio_mixer.c ${RT}/sas_reverb.c ${RT}/savedata.c
  ${RT}/ge.c)
if(WIN32)
  list(APPEND KZL_RUNTIME_SRCS
    ${RT}/gui.c
    ${RT}/graphics_settings.c
    ${RT}/input_settings.c
    ${RT}/audio_xaudio2.cpp
    ${RT}/h264_mf.c
    ${RT}/h264_psmf.c
    ${RT}/osk_win.c)
else()
  list(APPEND KZL_RUNTIME_SRCS
    ${RT}/gui_sdl.c
    ${RT}/audio_sdl.c)
  if(APPLE)
    set(KZL_MACOS_UI_SRCS
      ${RT}/macos_app.mm
      ${RT}/settings_macos.mm
      ${RT}/osk_macos.mm)
    set_source_files_properties(
      ${KZL_MACOS_UI_SRCS}
      PROPERTIES COMPILE_OPTIONS "-fobjc-arc")
    list(APPEND KZL_RUNTIME_SRCS
      ${KZL_MACOS_UI_SRCS}
      ${RT}/h264_vt.c
      ${RT}/h264_psmf.c)
  else()
    list(APPEND KZL_RUNTIME_SRCS
      ${RT}/settings_portable.c
      ${RT}/osk_posix.c
      ${RT}/h264_stub.c)
  endif()
endif()
if(KZL_ENABLE_D3D12)
  list(APPEND KZL_RUNTIME_SRCS
    ${RT}/gpu_d3d12/device.cpp
    ${RT}/gpu_d3d12/framebuffer.cpp
    ${RT}/gpu_d3d12/framebuffer_key.cpp
    ${RT}/gpu_d3d12/pipeline.cpp
    ${RT}/gpu_d3d12/pipeline_key.cpp
    ${RT}/gpu_d3d12/present.cpp
    ${RT}/gpu_d3d12/present_layout.cpp
    ${RT}/gpu_d3d12/shader_state.cpp
    ${RT}/gpu_d3d12/smaa.cpp
    ${RT}/gpu_d3d12/texture.cpp
    ${RT}/gpu_d3d12/texture_key.cpp
    ${RT}/gpu_d3d12/vertex.cpp)
endif()
if(KZL_ENABLE_VULKAN)
  list(APPEND KZL_RUNTIME_SRCS
    ${RT}/gpu_sdl3vk/sdl3vk.c
    ${RT}/gpu_sdl3vk/ge_gpu.c
    ${RT}/gpu_sdl3vk/pipeline_cache_vk.c
    ${RT}/gpu_sdl3vk/present_layout.c
    ${RT}/gpu_sdl3vk/smaa_vk.c
    ${RT}/gpu_sdl3vk/shader_state.c)
endif()
if(KZL_ENABLE_D3D12 OR KZL_ENABLE_VULKAN)
  list(APPEND KZL_RUNTIME_SRCS
    ${RT}/texture_scaler.cpp
    ${PSP_RECOMP_DIR}/third_party/xbrz/xbrz.cpp)
endif()

if(KZL_RUNTIME_ONLY)
  add_library(kzl_runtime_compile STATIC ${KZL_RUNTIME_SRCS})
  add_dependencies(kzl_runtime_compile kzl_at3 kzl_savedata_crypto)
  target_link_libraries(kzl_runtime_compile PRIVATE kzl_savedata_crypto)
  if(APPLE)
    target_link_libraries(kzl_runtime_compile PRIVATE
      "-framework VideoToolbox" "-framework CoreMedia"
      "-framework CoreVideo" "-framework CoreFoundation"
      "-framework AppKit")
  endif()
  target_include_directories(kzl_runtime_compile PRIVATE "${RT}")
  target_compile_definitions(kzl_runtime_compile PRIVATE
    _CRT_SECURE_NO_WARNINGS
    SR_APPLICATION_DATA_NAME="KZLRecomp"
    SR_ENABLE_KZL_TWIN_STICK=1
    SR_ISO_PICKER_TITLE="Choose Killzone: Liberation v1.20")
  if(KZL_ENABLE_D3D12)
    target_compile_definitions(kzl_runtime_compile PRIVATE SR_D3D12)
    target_link_libraries(kzl_runtime_compile PRIVATE d3d12 dxgi SDL3::SDL3)
  endif()
  if(KZL_ENABLE_VULKAN)
    target_compile_definitions(
      kzl_runtime_compile PRIVATE SR_SDL3VK SR_SDL3VK_SMAA)
    target_link_libraries(kzl_runtime_compile PRIVATE Vulkan::Vulkan SDL3::SDL3)
  endif()
  target_compile_features(kzl_runtime_compile PRIVATE cxx_std_17)
  if(MSVC)
    target_compile_options(kzl_runtime_compile PRIVATE /W3 ${KZL_FP_FLAGS})
  else()
    target_compile_options(kzl_runtime_compile PRIVATE -Wall -Wextra ${KZL_FP_FLAGS})
  endif()
  return()
endif()

function(kzl_configure_runtime_target target)
  target_include_directories(${target} PRIVATE "${RT}")
  target_compile_definitions(${target} PRIVATE
    _CRT_SECURE_NO_WARNINGS
    SR_GAME_TITLE="Killzone: Liberation"
    SR_APPLICATION_DATA_NAME="KZLRecomp"
    SR_ENABLE_KZL_TWIN_STICK=1
    SR_ISO_PICKER_TITLE="Choose Killzone: Liberation v1.20")
  target_compile_features(${target} PRIVATE cxx_std_17)
  target_compile_options(${target} PRIVATE ${KZL_FP_FLAGS})
  target_link_libraries(${target} PRIVATE
    kzl_game kzl_at3 kzl_savedata_crypto)
  if(WIN32)
    target_link_libraries(${target} PRIVATE
      mfplat mfuuid gdi32 user32 dinput8 dxguid ole32 winmm xaudio2 bcrypt)
  endif()
  if(APPLE)
    target_link_libraries(${target} PRIVATE
      "-framework VideoToolbox" "-framework CoreMedia"
      "-framework CoreVideo" "-framework CoreFoundation"
      "-framework AppKit")
  endif()
  if(KZL_ENABLE_D3D12)
    target_compile_definitions(${target} PRIVATE SR_D3D12)
    target_link_libraries(${target} PRIVATE d3d12 dxgi)
  endif()
  if(KZL_ENABLE_VULKAN)
    target_compile_definitions(
      ${target} PRIVATE SR_SDL3VK SR_SDL3VK_SMAA)
    target_link_libraries(${target} PRIVATE Vulkan::Vulkan)
  endif()
  if(KZL_ENABLE_D3D12 OR KZL_ENABLE_VULKAN)
    target_link_libraries(${target} PRIVATE SDL3::SDL3)
    add_custom_command(TARGET ${target} POST_BUILD
      COMMAND ${CMAKE_COMMAND} -E copy_if_different
              $<TARGET_FILE:SDL3::SDL3-shared> $<TARGET_FILE_DIR:${target}>)
  endif()
endfunction()

add_executable(kzl_driver ${RT}/driver.c ${KZL_RUNTIME_SRCS})
kzl_configure_runtime_target(kzl_driver)
target_compile_definitions(kzl_driver PRIVATE
  SR_EXPECTED_ISO_SIZE=568498176
  SR_EXPECTED_ISO_SHA1="5bc4fc8cd8d72c9c2e7c1c03a4325a29bed6e69a"
  SR_CONFIG_BOOT_IMAGE="kzl_image.bin"
  SR_CONFIG_BOOT_BASE=0x08804000u
  SR_CONFIG_BOOT_ENTRY=0x08804000u
  SR_BOOT_UID_GAP_ENTRY=0x08804000u
  SR_BOOT_UID_GAP_COUNT=1
  SR_INITIAL_GE_LIST_ID=41)
set_target_properties(kzl_driver PROPERTIES OUTPUT_NAME kzl)
add_custom_command(TARGET kzl_driver POST_BUILD
  COMMAND ${CMAKE_COMMAND} -E copy_directory
          "${PSP_RECOMP_DIR}/assets"
          "$<TARGET_FILE_DIR:kzl_driver>/assets"
  COMMAND ${CMAKE_COMMAND} -E copy_directory
          "${PSP_RECOMP_DIR}/font"
          "$<TARGET_FILE_DIR:kzl_driver>/font"
  COMMAND ${CMAKE_COMMAND} -E copy_if_different
          "${KZL_GEN_DIR}/kzl_image.bin"
          "$<TARGET_FILE_DIR:kzl_driver>/kzl_image.bin")

if(APPLE)
  find_package(Python3 REQUIRED COMPONENTS Interpreter)
  set(KZL_APP_VERSION "0.1.0" CACHE STRING
      "Marketing version for the local macOS app")
  set(KZL_APP_BUILD_VERSION "1" CACHE STRING
      "Build version for the local macOS app")
  if(CMAKE_OSX_DEPLOYMENT_TARGET)
    set(KZL_APP_MINIMUM_MACOS "${CMAKE_OSX_DEPLOYMENT_TARGET}")
  else()
    set(KZL_APP_MINIMUM_MACOS "12.0")
  endif()
  set(KZL_APP_BUNDLE
      "${CMAKE_BINARY_DIR}/Killzone Liberation.app"
      CACHE PATH "Output path for the local macOS app")
  configure_file(
    "${CMAKE_SOURCE_DIR}/cmake/macos/Info.plist.in"
    "${CMAKE_BINARY_DIR}/kzl-app-Info.plist"
    @ONLY)
  set(KZL_APP_ICONSET
      "${CMAKE_BINARY_DIR}/KillzoneLiberation.iconset")
  set(KZL_APP_ICON
      "${CMAKE_BINARY_DIR}/KillzoneLiberation.icns")
  add_custom_command(
    OUTPUT "${KZL_APP_ICON}"
    COMMAND ${CMAKE_COMMAND} -E rm -rf "${KZL_APP_ICONSET}"
    COMMAND "${Python3_EXECUTABLE}"
      "${CMAKE_SOURCE_DIR}/tools/macos/generate_icon.py"
      --output-dir "${KZL_APP_ICONSET}"
    COMMAND iconutil -c icns
      "${KZL_APP_ICONSET}" -o "${KZL_APP_ICON}"
    DEPENDS "${CMAKE_SOURCE_DIR}/tools/macos/generate_icon.py"
    VERBATIM)
  add_custom_target(kzl_app_icon DEPENDS "${KZL_APP_ICON}")

  find_library(KZL_MOLTENVK_DYLIB
    NAMES MoltenVK
    HINTS /opt/homebrew/lib /usr/local/lib
    REQUIRED)
  find_file(KZL_SDL3_LICENSE
    NAMES LICENSE.txt
    HINTS
      /opt/homebrew/opt/sdl3/share/licenses/SDL3
      /usr/local/opt/sdl3/share/licenses/SDL3
    REQUIRED)
  find_file(KZL_VULKAN_LOADER_LICENSE
    NAMES LICENSE.txt
    HINTS
      /opt/homebrew/opt/vulkan-loader
      /usr/local/opt/vulkan-loader
    REQUIRED)
  find_file(KZL_MOLTENVK_LICENSE
    NAMES LICENSE
    HINTS
      /opt/homebrew/opt/molten-vk
      /usr/local/opt/molten-vk
    REQUIRED)

  add_custom_target(kzl_app
    DEPENDS kzl_driver kzl_app_icon
    COMMAND ${CMAKE_COMMAND}
      "-DAPP_BUNDLE=${KZL_APP_BUNDLE}"
      "-DEXECUTABLE=$<TARGET_FILE:kzl_driver>"
      "-DINFO_PLIST=${CMAKE_BINARY_DIR}/kzl-app-Info.plist"
      "-DGAME_IMAGE=${KZL_GEN_DIR}/kzl_image.bin"
      "-DASSETS_DIR=${PSP_RECOMP_DIR}/assets"
      "-DFONT_DIR=${PSP_RECOMP_DIR}/font"
      "-DSDL_LIBRARY=$<TARGET_FILE:SDL3::SDL3-shared>"
      "-DVULKAN_LIBRARY=$<TARGET_FILE:Vulkan::Vulkan>"
      "-DMOLTENVK_LIBRARY=${KZL_MOLTENVK_DYLIB}"
      "-DSDL_LICENSE=${KZL_SDL3_LICENSE}"
      "-DVULKAN_LICENSE=${KZL_VULKAN_LOADER_LICENSE}"
      "-DMOLTENVK_LICENSE=${KZL_MOLTENVK_LICENSE}"
      "-DICD_FILE=${CMAKE_SOURCE_DIR}/cmake/macos/MoltenVK_icd.json"
      "-DICON_FILE=${KZL_APP_ICON}"
      -P "${CMAKE_SOURCE_DIR}/cmake/macos/package_app.cmake"
    USES_TERMINAL
    VERBATIM)
endif()

include(CTest)
if(BUILD_TESTING)
  add_executable(kzl_psmf_tests EXCLUDE_FROM_ALL
    ${PSP_RECOMP_DIR}/tools/tests/h264_psmf_test.c ${RT}/h264_psmf.c)
  target_include_directories(kzl_psmf_tests PRIVATE "${RT}")
  add_test(NAME kzl_psmf_demux COMMAND kzl_psmf_tests)
  if(APPLE)
    add_executable(kzl_videotoolbox_tests EXCLUDE_FROM_ALL
      ${PSP_RECOMP_DIR}/tools/tests/h264_vt_test.c
      ${RT}/h264_vt.c ${RT}/h264_psmf.c)
    target_link_libraries(kzl_videotoolbox_tests PRIVATE
      "-framework VideoToolbox" "-framework CoreMedia"
      "-framework CoreVideo" "-framework CoreFoundation")
    add_test(NAME kzl_videotoolbox COMMAND kzl_videotoolbox_tests)
  endif()
  add_executable(kzl_startup_tests EXCLUDE_FROM_ALL
    ${PSP_RECOMP_DIR}/tools/tests/startup_check_test.c
    ${RT}/startup_check.c
    ${RT}/settings_path.c
    ${KZL_PLATFORM_SRCS}
    ${SAVEDATA_CRYPTO}/SHA1.c)
  target_include_directories(kzl_startup_tests PRIVATE "${RT}")
  target_compile_definitions(kzl_startup_tests PRIVATE
    _CRT_SECURE_NO_WARNINGS
    SR_GAME_TITLE="Killzone: Liberation"
    SR_APPLICATION_DATA_NAME="KZLRecomp"
    SR_EXPECTED_ISO_SIZE=3
    SR_EXPECTED_ISO_SHA1="a9993e364706816aba3e25717850c26c9cd0d89d")
  target_compile_options(kzl_startup_tests PRIVATE ${KZL_FP_FLAGS})
  add_test(NAME kzl_startup_check COMMAND kzl_startup_tests)

  add_executable(kzl_settings_path_tests EXCLUDE_FROM_ALL
    ${PSP_RECOMP_DIR}/tools/tests/settings_path_test.c
    ${RT}/settings_path.c
    ${KZL_PLATFORM_SRCS})
  target_include_directories(
    kzl_settings_path_tests PRIVATE
    "${RT}" "${PSP_RECOMP_DIR}/tools/tests")
  target_compile_definitions(kzl_settings_path_tests PRIVATE
    _CRT_SECURE_NO_WARNINGS
    SR_APPLICATION_DATA_NAME="KZLRecomp")
  target_compile_options(kzl_settings_path_tests PRIVATE ${KZL_FP_FLAGS})
  add_test(NAME kzl_settings_path COMMAND kzl_settings_path_tests)

  add_executable(kzl_audio_mixer_tests EXCLUDE_FROM_ALL
    ${PSP_RECOMP_DIR}/tools/tests/audio_mixer_test.c
    ${RT}/audio_mixer.c)
  target_include_directories(kzl_audio_mixer_tests PRIVATE "${RT}")
  target_compile_options(kzl_audio_mixer_tests PRIVATE ${KZL_FP_FLAGS})
  add_test(NAME kzl_audio_mixer COMMAND kzl_audio_mixer_tests)

  if(NOT WIN32)
    add_executable(kzl_audio_sdl_lifecycle_tests EXCLUDE_FROM_ALL
      ${PSP_RECOMP_DIR}/tools/tests/audio_sdl_lifecycle_test.c
      ${RT}/audio_sdl.c
      ${RT}/audio_mixer.c)
    target_include_directories(
      kzl_audio_sdl_lifecycle_tests PRIVATE "${RT}")
    target_compile_options(
      kzl_audio_sdl_lifecycle_tests PRIVATE ${KZL_FP_FLAGS})
    target_link_libraries(
      kzl_audio_sdl_lifecycle_tests PRIVATE SDL3::SDL3)
    add_test(
      NAME kzl_audio_sdl_lifecycle
      COMMAND kzl_audio_sdl_lifecycle_tests)
  endif()

  add_executable(kzl_input_tests EXCLUDE_FROM_ALL
    ${PSP_RECOMP_DIR}/tools/tests/input_config_test.c
    ${RT}/input_config.c
    ${RT}/settings_path.c
    ${KZL_PLATFORM_SRCS})
  target_include_directories(kzl_input_tests PRIVATE "${RT}")
  target_compile_definitions(kzl_input_tests PRIVATE
    _CRT_SECURE_NO_WARNINGS
    SR_ENABLE_KZL_TWIN_STICK=1)
  target_compile_options(kzl_input_tests PRIVATE ${KZL_FP_FLAGS})
  add_test(NAME kzl_input_config COMMAND kzl_input_tests)

  add_executable(kzl_input_script_tests EXCLUDE_FROM_ALL
    ${PSP_RECOMP_DIR}/tools/tests/input_script_test.c
    ${RT}/input_script.c)
  target_include_directories(kzl_input_script_tests PRIVATE
    "${RT}" "${PSP_RECOMP_DIR}/tools/tests")
  target_compile_definitions(
    kzl_input_script_tests PRIVATE _CRT_SECURE_NO_WARNINGS)
  target_compile_options(
    kzl_input_script_tests PRIVATE ${KZL_FP_FLAGS})
  add_test(NAME kzl_input_script COMMAND kzl_input_script_tests)

  add_executable(kzl_twinstick_tests EXCLUDE_FROM_ALL
    ${PSP_RECOMP_DIR}/tools/tests/kzl_twinstick_test.c
    ${RT}/kzl_twinstick.c)
  target_include_directories(kzl_twinstick_tests PRIVATE "${RT}")
  target_compile_definitions(
    kzl_twinstick_tests PRIVATE _CRT_SECURE_NO_WARNINGS)
  target_compile_options(kzl_twinstick_tests PRIVATE ${KZL_FP_FLAGS})
  add_test(NAME kzl_twinstick COMMAND kzl_twinstick_tests)

  add_executable(kzl_graphics_config_tests EXCLUDE_FROM_ALL
    ${PSP_RECOMP_DIR}/tools/tests/graphics_config_test.c
    ${RT}/graphics_config.c
    ${RT}/graphics_auto.c
    ${RT}/settings_path.c
    ${KZL_PLATFORM_SRCS})
  target_include_directories(kzl_graphics_config_tests PRIVATE "${RT}")
  target_compile_definitions(
    kzl_graphics_config_tests PRIVATE _CRT_SECURE_NO_WARNINGS)
  target_compile_options(
    kzl_graphics_config_tests PRIVATE ${KZL_FP_FLAGS})
  add_test(NAME kzl_graphics_config COMMAND kzl_graphics_config_tests)

  if(KZL_ENABLE_VULKAN)
    add_executable(kzl_vulkan_shader_state_tests EXCLUDE_FROM_ALL
      ${PSP_RECOMP_DIR}/tools/tests/vulkan_shader_state_test.c
      ${RT}/gpu_sdl3vk/present_layout.c
      ${RT}/gpu_sdl3vk/shader_state.c)
    target_include_directories(kzl_vulkan_shader_state_tests PRIVATE "${RT}")
    target_compile_options(kzl_vulkan_shader_state_tests PRIVATE ${KZL_FP_FLAGS})
    add_test(NAME kzl_vulkan_shader_state COMMAND kzl_vulkan_shader_state_tests)
  endif()

  if(KZL_ENABLE_D3D12 OR KZL_ENABLE_VULKAN)
    add_executable(kzl_texture_scaler_tests EXCLUDE_FROM_ALL
      ${PSP_RECOMP_DIR}/tools/tests/texture_scaler_test.cpp
      ${RT}/texture_scaler.cpp
      ${PSP_RECOMP_DIR}/third_party/xbrz/xbrz.cpp)
    target_include_directories(kzl_texture_scaler_tests PRIVATE "${RT}")
    target_compile_features(kzl_texture_scaler_tests PRIVATE cxx_std_17)
    target_compile_options(
      kzl_texture_scaler_tests PRIVATE ${KZL_FP_FLAGS})
    add_test(NAME kzl_texture_scaler COMMAND kzl_texture_scaler_tests)
  endif()

  add_executable(kzl_dispatch_tests EXCLUDE_FROM_ALL
    ${PSP_RECOMP_DIR}/tools/tests/dispatch_table_test.c
    ${RT}/dispatch_table.c)
  target_include_directories(kzl_dispatch_tests PRIVATE "${RT}")
  target_compile_options(kzl_dispatch_tests PRIVATE ${KZL_FP_FLAGS})
  add_test(NAME kzl_dispatch_table COMMAND kzl_dispatch_tests)

  add_executable(kzl_fpu_mode_tests EXCLUDE_FROM_ALL
    ${PSP_RECOMP_DIR}/tools/tests/fpu_mode_test.c
    ${RT}/fpu_mode.c)
  target_include_directories(kzl_fpu_mode_tests PRIVATE "${RT}")
  target_compile_options(kzl_fpu_mode_tests PRIVATE ${KZL_FP_FLAGS})
  add_test(NAME kzl_fpu_mode COMMAND kzl_fpu_mode_tests)

  add_executable(kzl_savedata_crypto_tests EXCLUDE_FROM_ALL
    ${PSP_RECOMP_DIR}/tools/tests/savedata_crypto_test.cpp)
  target_include_directories(kzl_savedata_crypto_tests PRIVATE "${RT}")
  target_compile_features(kzl_savedata_crypto_tests PRIVATE cxx_std_17)
  target_compile_options(kzl_savedata_crypto_tests PRIVATE ${KZL_FP_FLAGS})
  target_link_libraries(kzl_savedata_crypto_tests PRIVATE kzl_savedata_crypto)
  add_test(NAME kzl_savedata_crypto COMMAND kzl_savedata_crypto_tests)

  add_executable(kzl_interp_tests EXCLUDE_FROM_ALL
    ${PSP_RECOMP_DIR}/tools/tests/interp_fallback_test.cpp
    ${RT}/recomp.c
    ${RT}/dispatch_table.c
    ${RT}/fpu_mode.c
    ${RT}/vfpu_interp.c
    ${RT}/vfpu_asin.c
    ${RT}/settings_path.c
    ${KZL_PLATFORM_SRCS}
    ${RT}/perf_stats.c
    ${RT}/interp_runtime.cpp
    ${PSP_RECOMP_DIR}/src/ref/interp.cpp)
  target_include_directories(kzl_interp_tests PRIVATE
    "${RT}" "${PSP_RECOMP_DIR}/src/ref")
  target_compile_definitions(kzl_interp_tests PRIVATE _CRT_SECURE_NO_WARNINGS)
  target_compile_features(kzl_interp_tests PRIVATE cxx_std_17)
  target_compile_options(kzl_interp_tests PRIVATE ${KZL_FP_FLAGS})
  add_test(NAME kzl_interpreter_fallback COMMAND kzl_interp_tests)

  if(NOT WIN32)
    set(KZL_FIBER_TEST_SRCS
      ${PSP_RECOMP_DIR}/tools/tests/fiber_test.c
      ${KZL_PLATFORM_SRCS})
    if(APPLE)
      list(APPEND KZL_FIBER_TEST_SRCS
        ${PSP_RECOMP_DIR}/tools/tests/fiber_arm64_test.S)
    endif()
    add_executable(kzl_fiber_tests EXCLUDE_FROM_ALL
      ${KZL_FIBER_TEST_SRCS})
    target_include_directories(kzl_fiber_tests PRIVATE "${RT}")
    target_compile_options(kzl_fiber_tests PRIVATE ${KZL_FP_FLAGS})
    add_test(NAME kzl_fiber_context COMMAND kzl_fiber_tests)
  endif()

  add_executable(kzl_host_lifecycle_tests EXCLUDE_FROM_ALL
    ${PSP_RECOMP_DIR}/tools/tests/host_lifecycle_test.c
    ${RT}/host_lifecycle.c)
  target_include_directories(
    kzl_host_lifecycle_tests PRIVATE "${RT}")
  target_compile_options(
    kzl_host_lifecycle_tests PRIVATE ${KZL_FP_FLAGS})
  add_test(
    NAME kzl_host_lifecycle
    COMMAND kzl_host_lifecycle_tests)

  add_executable(kzl_hle_tests EXCLUDE_FROM_ALL tools/tests/hle_smoke.c ${KZL_RUNTIME_SRCS})
  kzl_configure_runtime_target(kzl_hle_tests)
  target_include_directories(
    kzl_hle_tests PRIVATE "${PSP_RECOMP_DIR}/tools/tests")
  add_test(NAME kzl_hle_smoke COMMAND kzl_hle_tests)
  if(KZL_ENABLE_D3D12)
    add_executable(kzl_d3d12_vertex_tests EXCLUDE_FROM_ALL
      ${PSP_RECOMP_DIR}/tools/tests/d3d12_vertex_test.cpp
      ${RT}/gpu_d3d12/framebuffer_key.cpp
      ${RT}/gpu_d3d12/pipeline_key.cpp
      ${RT}/gpu_d3d12/present_layout.cpp
      ${RT}/gpu_d3d12/shader_state.cpp
      ${RT}/gpu_d3d12/texture_key.cpp
      ${RT}/gpu_d3d12/vertex.cpp)
    target_include_directories(kzl_d3d12_vertex_tests PRIVATE "${RT}")
    target_compile_definitions(kzl_d3d12_vertex_tests PRIVATE
      _CRT_SECURE_NO_WARNINGS
      SR_D3D12)
    target_compile_features(kzl_d3d12_vertex_tests PRIVATE cxx_std_17)
    target_compile_options(kzl_d3d12_vertex_tests PRIVATE ${KZL_FP_FLAGS})
    target_link_libraries(kzl_d3d12_vertex_tests PRIVATE d3d12)
    add_test(NAME kzl_d3d12_vertex COMMAND kzl_d3d12_vertex_tests)
  endif()
endif()
