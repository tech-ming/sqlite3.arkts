# SQLCipher 4.5.7 for HarmonyOS
# 基于 SQLite 3.46.0 + SQLCipher 加密支持
# 参考: https://github.com/simolus3/sqlite-native-libraries

cmake_minimum_required(VERSION 3.14)
project(
    sqlcipher_native_library
    VERSION 4
    LANGUAGES C
)

# ============================================================
# 步骤 1: 下载 SQLCipher 预编译源码（替换标准 SQLite）
# ============================================================
include(FetchContent)

FetchContent_Declare(
  sqlcipher
  URL https://storage.googleapis.com/simon-public-euw3/assets/sqlcipher/v4_5_7.c
  URL_HASH SHA512=11bb454d761b994f7e44f35dabd3fc8ac3b40499d6fdc29d58a38fb9b4dcdd6eb14ff3978ceb7c6f3bd5eee4a5abeec5f0453b944268f9aaf942b0366df1e73d
  DOWNLOAD_NO_EXTRACT TRUE
)
FetchContent_MakeAvailable(sqlcipher)

# ============================================================
# 步骤 2: 配置 OpenSSL（HarmonyOS 需要预先交叉编译）
# ============================================================
set(OPENSSL_ROOT_DIR "${CMAKE_CURRENT_SOURCE_DIR}/openssl")
set(OPENSSL_INCLUDE_DIR "${OPENSSL_ROOT_DIR}/include")

# 根据架构选择正确的 libcrypto.a
if(OHOS_ARCH STREQUAL "arm64-v8a")
    set(OPENSSL_CRYPTO_LIBRARY "${OPENSSL_ROOT_DIR}/lib/arm64-v8a/libcrypto.a")
elseif(OHOS_ARCH STREQUAL "x86_64")
    set(OPENSSL_CRYPTO_LIBRARY "${OPENSSL_ROOT_DIR}/lib/x86_64/libcrypto.a")
else()
    message(FATAL_ERROR "不支持的架构: ${OHOS_ARCH}")
endif()

# 验证 OpenSSL 文件是否存在
if(NOT EXISTS "${OPENSSL_INCLUDE_DIR}")
    message(FATAL_ERROR "OpenSSL 头文件未找到: ${OPENSSL_INCLUDE_DIR}\n请先运行 build_openssl.sh 编译 OpenSSL")
endif()

if(NOT EXISTS "${OPENSSL_CRYPTO_LIBRARY}")
    message(FATAL_ERROR "OpenSSL 静态库未找到: ${OPENSSL_CRYPTO_LIBRARY}\n请先运行 build_openssl.sh 编译 OpenSSL")
endif()

message(STATUS "使用 OpenSSL: ${OPENSSL_CRYPTO_LIBRARY}")

# ============================================================
# 步骤 3: 创建 SQLCipher 动态库
# ============================================================
set(CMAKE_C_FLAGS "-O3")

add_library(sqlcipher SHARED "${sqlcipher_SOURCE_DIR}/v4_5_7.c")

target_include_directories(sqlcipher PRIVATE
    ${sqlcipher_SOURCE_DIR}
    ${OPENSSL_INCLUDE_DIR}
)

# ============================================================
# 步骤 4: 添加 SQLCipher 编译定义
# ============================================================
target_compile_definitions(sqlcipher PUBLIC
    # ========== SQLCipher 核心开关 ==========
    SQLITE_HAS_CODEC                    # 启用加密支持（必需！）

    # ========== 基础配置（与标准 SQLite 一致）==========
    SQLITE_DQS=0                        # 禁用双引号字符串
    SQLITE_THREADSAFE=1                 # 线程安全模式
    SQLITE_DEFAULT_MEMSTATUS=0          # 禁用内存统计
    SQLITE_TEMP_STORE=2                 # 使用内存临时存储
    SQLITE_MAX_EXPR_DEPTH=0             # 无表达式深度限制
    SQLITE_STRICT_SUBTYPE=1             # 严格子类型检查

    # ========== 性能优化（移除不必要功能）==========
    SQLITE_OMIT_AUTHORIZATION           # 移除授权回调
    SQLITE_OMIT_DECLTYPE                # 移除 decltype
    SQLITE_OMIT_DEPRECATED              # 移除废弃 API
    SQLITE_OMIT_PROGRESS_CALLBACK       # 移除进度回调
    SQLITE_OMIT_SHARED_CACHE            # 移除共享缓存
    SQLITE_OMIT_TCL_VARIABLE            # 移除 TCL 变量
    SQLITE_OMIT_TRACE                   # 移除追踪功能
    SQLITE_USE_ALLOCA                   # 使用 alloca
    SQLITE_UNTESTABLE                   # 移除测试代码

    # ========== 系统兼容性 ==========
    SQLITE_HAVE_ISNAN                   # isnan 函数可用
    SQLITE_HAVE_LOCALTIME_R             # localtime_r 可用
    SQLITE_HAVE_LOCALTIME_S             # localtime_s 可用
    SQLITE_HAVE_MALLOC_USABLE_SIZE      # malloc_usable_size 可用
    SQLITE_HAVE_STRCHRNUL               # strchrnul 可用

    # ========== 功能模块（保持与标准 SQLite 一致）==========
    SQLITE_ENABLE_DBSTAT_VTAB           # 数据库统计虚拟表
    SQLITE_ENABLE_FTS5                  # 全文搜索
    SQLITE_ENABLE_JSON1                 # JSON 支持
    SQLITE_ENABLE_RTREE                 # 空间索引
)

# ============================================================
# 步骤 5: 链接 OpenSSL 加密库
# ============================================================
target_link_libraries(sqlcipher PRIVATE
    ${OPENSSL_CRYPTO_LIBRARY}
)

# ============================================================
# 步骤 6: 设置输出库名称
# ============================================================
# 选项 A: 输出为 libsqlcipher.so（需要在 module.json5 中配置）
set_target_properties(sqlcipher PROPERTIES
    OUTPUT_NAME "sqlcipher"
)

# 选项 B: 输出为 libsqlite3.so（与标准版保持兼容，推荐）
# 如果使用此选项，取消下面的注释：
# set_target_properties(sqlcipher PROPERTIES
#     OUTPUT_NAME "sqlite3"
# )

# ============================================================
# 编译信息输出
# ============================================================
message(STATUS "==================== SQLCipher 编译配置 ====================")
message(STATUS "项目名称: ${PROJECT_NAME}")
message(STATUS "SQLCipher 源码: ${sqlcipher_SOURCE_DIR}/v4_5_7.c")
message(STATUS "OpenSSL 包含目录: ${OPENSSL_INCLUDE_DIR}")
message(STATUS "OpenSSL 静态库: ${OPENSSL_CRYPTO_LIBRARY}")
message(STATUS "目标架构: ${OHOS_ARCH}")
message(STATUS "C 编译标志: ${CMAKE_C_FLAGS}")
message(STATUS "输出库名称: libsqlcipher.so")
message(STATUS "===========================================================")
