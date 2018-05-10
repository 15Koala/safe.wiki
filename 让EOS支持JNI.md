<h2 id="overview">概述</h2>

EOS支持C、C++开发以及Http协议调用，然而http协议需要依赖EOS基础组件服务才能够正常使用，而一些深度开发，比如自定义钱包、涉及底层调用时http并不能满足所有需求，这就无法满足日益增长的开发者的需求，大数据行业的程序员熟悉java、Python等语言，他们急迫的希望使用EOS这样强有力的区块链开源代码。另外本文档仅作为抛砖引玉，介绍了将EOS接口封装到JNI的关键技术，更多的JNI接口，读者可以自行封装。

<h2 id="cmake">JNI支持前提</h2>

前提是已经正常编译了EOS工程，并且未删除build目录中生成的文件

<h2 id="cmake">修改CMake配置</h2>

JNI支持的基础在于需要将EOS依赖编译成动态库才可以调用，静态库难以支持JNI。不幸的是，EOS编译出来的库均为静态库，首先我们需要找到一个可以调用全部依赖的模块，那就是cleos，它可以对链的API做各种操作：

在EOS工程里创建一个动态库的CMake目录，利用cleos代码即可，复制一份，命名为eosjni。

```
cd eos/programs
cp -rf cleos eosjni
```

接下来修改eosjni里面的CMakeList.txt，将原先的cleos改为eosjni即可，将main.cpp改名为EosJni.cpp，再将programs下的CMakeList.txt增加eosjni的编译选项

```
cd eosjni; vim CMakeList.txt
mv main.cpp EosJni.cpp
```

修改后文件内容如下：

```
#add_executable( cleos main.cpp httpc.cpp help_text.cpp localize.hpp config.hpp CLI11.hpp)
ADD_LIBRARY(eosjni SHARED EosJni.cpp httpc.cpp help_text.cpp localize.hpp config.hpp CLI11.hpp)
#ADD_LIBRARY(eosjni SHARED main2.cpp )
if( UNIX AND NOT APPLE )
  set(rt_library rt )
endif()

find_package( Gperftools QUIET )
if( GPERFTOOLS_FOUND )
    message( STATUS "Found gperftools; compiling with TCMalloc")
    list( APPEND PLATFORM_SPECIFIC_LIBS tcmalloc )
endif()

if(EXISTS ${CMAKE_CURRENT_SOURCE_DIR}/../../.git)
  find_package(Git)
  if(GIT_FOUND)
    execute_process(
      COMMAND ${GIT_EXECUTABLE} rev-parse --short=8 HEAD
      WORKING_DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}/../.."
      OUTPUT_VARIABLE "cleos_BUILD_VERSION"
      ERROR_QUIET
      OUTPUT_STRIP_TRAILING_WHITESPACE)
    message(STATUS "Git commit revision: ${cleos_BUILD_VERSION}")
  else()
    set(cleos_BUILD_VERSION 0)
  endif()
else()
  set(cleos_BUILD_VERSION 0)
endif()

find_package(Intl REQUIRED)

set(LOCALEDIR ${CMAKE_INSTALL_PREFIX}/share/locale)
set(LOCALEDOMAIN eosjni)
configure_file(config.hpp.in config.hpp ESCAPE_QUOTES)

target_include_directories(eosjni PUBLIC ${Intl_INCLUDE_DIRS} ${CMAKE_CURRENT_BINARY_DIR})

target_link_libraries( eosjni
                       PRIVATE appbase chain_api_plugin producer_plugin chain_plugin http_plugin eosio_chain fc ${CMAKE_DL_LIBS} ${PLATFORM_SPECIFIC_LIBS} ${Intl_LIBRARIES} )

install( TARGETS
   eosjni

   RUNTIME DESTINATION ${CMAKE_INSTALL_FULL_BINDIR}
   LIBRARY DESTINATION ${CMAKE_INSTALL_FULL_LIBDIR}
   ARCHIVE DESTINATION ${CMAKE_INSTALL_FULL_LIBDIR}
)
```

eos/program下的CMakeList.txt增加eosjni的编译选项：

```
add_subdirectory( nodeos )
add_subdirectory( cleos )
add_subdirectory( keosd )
add_subdirectory( eosio-launcher )
add_subdirectory( eosio-applesedemo )
add_subdirectory( eosio-abigen )
add_subdirectory( eosjni )
```

eos下的CMakeList.txt 增加-fPIC选项

```
if( APPLE )
        # Apple Specific Options Here
        message( STATUS "Configuring Eos on OS X" )
        # 这里修改
        set( CMAKE_CXX_FLAGS "${CMAKE_C_FLAGS} -fPIC -Wall -Wno-deprecated-declarations" )
    else( APPLE )
        # Linux Specific Options Here
        message( STATUS "Configuring Eos on Linux" )
        # 这里修改
        set( CMAKE_CXX_FLAGS "${CMAKE_C_FLAGS} -fPIC -Wall" )
        if ( FULL_STATIC_BUILD )
          set( CMAKE_EXE_LINKER_FLAGS "${CMAKE_EXE_LINKER_FLAGS} -static-libstdc++ -static-libgcc")
        endif ( FULL_STATIC_BUILD )

        if( "${CMAKE_CXX_COMPILER_ID}" STREQUAL "Clang" )
            if( CMAKE_CXX_COMPILER_VERSION VERSION_EQUAL 4.0.0 OR CMAKE_CXX_COMPILER_VERSION VERSION_GREATER 4.0.0 )
                set( CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} -Wno-invalid-partial-specialization" )
            endif()
        endif()
    endif( APPLE )
```

至此，运行eos下的eos_build.sh，生成eosjni的build文件，此时会报错提示，jni需要动态库。

```
cd eos
./eos_build.sh
```

基础依赖库也需要重新编译，其中包含boost，openssl  spk256 需要增加-fPIC选项。另外gmp库不太容易增加-fPIC，可以这样做先生成eosjni的cmakebuild 文件，然后修改依赖，吧libgmp.a修改成libgmp.so

```
vim ~/eos/build/programs/eosjni/CMakeFiles/eosjni.dir/build.make
vim ~/eos/build/programs/eosjni/CMakeFiles/eosjni.dir/link.txt
```

其他的基础依赖库，如boost，openssl  spk256也可以在上面的build.make和link.txt修改，将依赖方式改成动态库即可，下面是gmp的例子：
**注意gmp的依赖方式，其他库类同**

```
build.make修改依赖方式
...
programs/eosjni/libeosjni.so: /usr/lib/x86_64-linux-gnu/libbz2.so
programs/eosjni/libeosjni.so: /usr/local/lib/libsecp256k1.a
programs/eosjni/libeosjni.so: /usr/lib/x86_64-linux-gnu/libgmp.so
programs/eosjni/libeosjni.so: programs/eosjni/CMakeFiles/eosjni.dir/link.txt
...

link.txt修改依赖方式
...
/usr/lib/x86_64-linux-gnu/libbz2.so -ldl -lrt /usr/local/lib/libsecp256k1.a -lgmp
...

```

<h2 id="cmake">编译</h2>

本次编译即可成功。

```
cd eos
./eos_build.sh
```
<h2 id="cmake">JNI编写与运行</h2>

以生成KeyPair为例，在eosjni目录下的EosJni.cpp中编写函数，下面是核心代码：
```
JNIEXPORT jstring JNICALL Java_com_safe_sdk_jni_EosJni_createKey(JNIEnv *env, jobject obj) {
        auto pk    = private_key_type::generate();
        string privs = string(pk);
        string pubs  = string(pk.get_public_key());
        string result = privs + "\n" + pubs;
        jstring rtstr = env->NewStringUTF(result.c_str());
        return rtstr;
}
```

上面函数对应的java代码如下：

```
ackage com.safe.sdk.jni;

public class EosJni {
	
	public static native String createKey();

        static {
          System.loadLibrary("eosjni");
        }

    public static void main(String args[]) {
    	
        System.out.println(EosJni.createKey());
       
    }
}
```

编译java文件后运行方式需要使用参数-Djava.library.path指定类库路径，类库文件为eosjni.so

```
java -Djava.library.path=~/eos/build/programs/eosjni/ -jar EosJni.jar
```
执行成功。