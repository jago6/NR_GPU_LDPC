# CMakeLists.txt
# @author: Chance Tarver
# @date: Nov 21, 2019

cmake_minimum_required(VERSION 3.8)
project(5GNR_LDPC CUDA CXX)

# 设置 C++ 标准
set(CMAKE_CXX_STANDARD 14)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# 设置 CUDA 标准
set(CMAKE_CUDA_STANDARD 14)
set(CMAKE_CUDA_STANDARD_REQUIRED ON)

# --- 添加 CUDA 架构设置 ---
# 针对你的 NVIDIA A10 GPU（Compute Capability 8.0）
# 如果只针对当前机器，可以只保留 80
set(CMAKE_CUDA_ARCHITECTURES "80" CACHE STRING "CUDA architectures to build for")

# 如果你想支持多代 GPU（比如 7.0、7.5、8.0），可以这样写：
# set(CMAKE_CUDA_ARCHITECTURES "70;75;80" CACHE STRING "CUDA architectures to build")

# 处理 CMP0104 策略（可选，CMake ≥3.18 默认 NEW）
if(POLICY CMP0104)
    cmake_policy(SET CMP0104 NEW)
endif()

# 查找 CUDA 包
find_package(CUDA REQUIRED)
message(STATUS "Found CUDA ${CUDA_VERSION_STRING} at ${CUDA_TOOLKIT_ROOT_DIR}")
include_directories("${CUDA_INCLUDE_DIRS}")

# 添加项目头文件路径
include_directories(${CMAKE_SOURCE_DIR}/lib/)

# 源文件列表
set(SRC_FILES
    "src/main.cpp" 
    "src/host_helpers.cpp" 
    "src/cuda_gpu_wrapper/gpu_setup.cu" 
    "src/nr_ldpc.cpp"
    "src/encoding_tools.cpp"
    "src/setup_exp.cu"
    "src/gpu_decoder_top.cu"
    "src/ldpc_kernels.cu"
)

# 创建可执行文件
add_executable(5GNR_LDPC_Testbench ${SRC_FILES})