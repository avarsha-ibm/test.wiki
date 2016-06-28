```
diff --git a/3rdparty/leveldb-1.4.patch b/3rdparty/leveldb-1.4.patch
index ad8c19b..7e3b03a 100644
--- a/3rdparty/leveldb-1.4.patch
+++ b/3rdparty/leveldb.1.4.patch
@@ -28,3 +28,121 @@ index b71bf02..864e5fb 100755
  fi
  
  PLATFORM_CCFLAGS="$PLATFORM_CCFLAGS $COMMON_FLAGS"
+diff --git a/port/build_detect_platform b/port/build_detect_platform
+--- a/port/atomic_pointer.h  2016-03-08 13:44:18.301665963 +0000
++++ b/port/atomic_pointer.h  2016-03-08 13:44:41.051665963 +0000
+@@ -36,6 +36,8 @@
+ #define ARCH_CPU_X86_FAMILY 1
+ #elif defined(__ARMEL__)
+ #define ARCH_CPU_ARM_FAMILY 1
++#elif defined(__s390x__) || defined(__s390__)
++#define ARCH_CPU_S390_FAMILY 1
+ #endif
+
+ namespace leveldb {
+@@ -83,6 +85,14 @@
+ }
+ #define LEVELDB_HAVE_MEMORY_BARRIER
+
++// S390
++#elif defined(ARCH_CPU_S390_FAMILY)
++
++inline void MemoryBarrier() {
++  asm volatile("bcr 15,0" : : : "memory");
++}
++#define LEVELDB_HAVE_MEMORY_BARRIER
++
+ #endif
+
+ // AtomicPointer built using platform-specific MemoryBarrier()
+@@ -137,6 +147,7 @@
+ #undef LEVELDB_HAVE_MEMORY_BARRIER
+ #undef ARCH_CPU_X86_FAMILY
+ #undef ARCH_CPU_ARM_FAMILY
++#undef ARCH_CPU_S390_FAMILY
+
+ }  // namespace port
+ }  // namespace leveldb
+diff --git a/port/port_posix.h b/port/port_posix.h
+index 485ad10..6a81431 100644
+--- a/port/port_posix.h
++++ b/port/port_posix.h
+@@ -7,14 +7,19 @@
+ #ifndef STORAGE_LEVELDB_PORT_PORT_POSIX_H_
+ #define STORAGE_LEVELDB_PORT_PORT_POSIX_H_
+ 
++#undef PLATFORM_IS_LITTLE_ENDIAN
+ #if defined(OS_MACOSX)
+   #include <machine/endian.h>
++  #if defined(__DARWIN_LITTLE_ENDIAN) && defined(__DARWIN_BYTE_ORDER)
++    #define PLATFORM_IS_LITTLE_ENDIAN \
++        (__DARWIN_BYTE_ORDER == __DARWIN_LITTLE_ENDIAN)
++  #endif
+ #elif defined(OS_SOLARIS)
+   #include <sys/isa_defs.h>
+   #ifdef _LITTLE_ENDIAN
+-    #define LITTLE_ENDIAN
++    #define PLATFORM_IS_LITTLE_ENDIAN true
+   #else
+-    #define BIG_ENDIAN
++    #define PLATFORM_IS_LITTLE_ENDIAN false
+   #endif
+ #elif defined(OS_FREEBSD) || defined(OS_OPENBSD) || defined(OS_NETBSD) ||\
+       defined(OS_DRAGONFLYBSD)
+@@ -31,10 +36,8 @@
+ #include <string>
+ #include "port/atomic_pointer.h"
+ 
+-#ifdef LITTLE_ENDIAN
+-#define IS_LITTLE_ENDIAN true
+-#else
+-#define IS_LITTLE_ENDIAN (__BYTE_ORDER == __LITTLE_ENDIAN)
++#ifndef PLATFORM_IS_LITTLE_ENDIAN
++  #define PLATFORM_IS_LITTLE_ENDIAN (__BYTE_ORDER == __LITTLE_ENDIAN)
+ #endif
+ 
+ #if defined(OS_MACOSX) || defined(OS_SOLARIS) || defined(OS_FREEBSD) ||\
+@@ -54,7 +57,8 @@
+ namespace leveldb {
+ namespace port {
+ 
+-static const bool kLittleEndian = IS_LITTLE_ENDIAN;
++static const bool kLittleEndian = PLATFORM_IS_LITTLE_ENDIAN;
++#undef PLATFORM_IS_LITTLE_ENDIAN
+ 
+ class CondVar;
+ 
+diff --git a/util/coding_test.cc b/util/coding_test.cc
+index 4cc856c..2c52b17 100644
+--- a/util/coding_test.cc
++++ b/util/coding_test.cc
+@@ -51,6 +51,29 @@ TEST(Coding, Fixed64) {
+   }
+ }
+ 
++// Test that encoding routines generate little-endian encodings
++TEST(Coding, EncodingOutput) {
++  std::string dst;
++  PutFixed32(&dst, 0x04030201);
++  ASSERT_EQ(4, dst.size());
++  ASSERT_EQ(0x01, static_cast<int>(dst[0]));
++  ASSERT_EQ(0x02, static_cast<int>(dst[1]));
++  ASSERT_EQ(0x03, static_cast<int>(dst[2]));
++  ASSERT_EQ(0x04, static_cast<int>(dst[3]));
++
++  dst.clear();
++  PutFixed64(&dst, 0x0807060504030201ull);
++  ASSERT_EQ(8, dst.size());
++  ASSERT_EQ(0x01, static_cast<int>(dst[0]));
++  ASSERT_EQ(0x02, static_cast<int>(dst[1]));
++  ASSERT_EQ(0x03, static_cast<int>(dst[2]));
++  ASSERT_EQ(0x04, static_cast<int>(dst[3]));
++  ASSERT_EQ(0x05, static_cast<int>(dst[4]));
++  ASSERT_EQ(0x06, static_cast<int>(dst[5]));
++  ASSERT_EQ(0x07, static_cast<int>(dst[6]));
++  ASSERT_EQ(0x08, static_cast<int>(dst[7]));
++}
++
+ TEST(Coding, Varint32) {
+   std::string s;
+   for (uint32_t i = 0; i < (32 * 32); i++) {
diff --git a/3rdparty/libprocess/3rdparty/glog-0.3.3.patch b/3rdparty/libprocess/3rdparty/glog-0.3.3.patch
index 76b8c0f..44fa518 100644
--- a/3rdparty/libprocess/3rdparty/glog-0.3.3.patch
+++ b/3rdparty/libprocess/3rdparty/glog-0.3.3.patch
@@ -138,3 +138,33 @@ index 0daf308..1136e0d 100644
      return false;
    }
    const char *p = char_class;
+diff --git a/m4/pc_from_ucontext.m4 b/m4/pc_from_ucontext.m4
+index daffddb..5386234 100644
+--- a/m4/pc_from_ucontext.m4
++++ b/m4/pc_from_ucontext.m4
+@@ -20,6 +20,7 @@ AC_DEFUN([AC_PC_FROM_UCONTEXT],
+    pc_fields="$pc_fields uc_mcontext.uc_regs->gregs[[PT_NIP]]" # Linux (ppc)
+    pc_fields="$pc_fields uc_mcontext.gregs[[R15]]"     # Linux (arm old [untested])
+    pc_fields="$pc_fields uc_mcontext.arm_pc"           # Linux (arm new [untested])
++   pc_fields="$pc_fields uc_mcontext.psw.addr"         # Linux (s390x)
+    pc_fields="$pc_fields uc_mcontext.mc_eip"           # FreeBSD (i386)
+    pc_fields="$pc_fields uc_mcontext.mc_rip"           # FreeBSD (x86_64 [untested])
+    pc_fields="$pc_fields uc_mcontext.__gregs[[_REG_EIP]]"  # NetBSD (i386)
+diff --git a/src/signalhandler_unittest.sh b/src/signalhandler_unittest.sh
+index 265cd45..4be7f9e 100755
+--- a/src/signalhandler_unittest.sh
++++ b/src/signalhandler_unittest.sh
+@@ -74,7 +74,12 @@ fi
+
+ # Test for a case the program kills itself by SIGSEGV.
+ GOOGLE_LOG_DIR=. $BINARY segv 2> signalhandler.out1
+-for pattern in SIGSEGV 0xdead main "Aborted at [0-9]"; do
++if [ x`uname -p` = x"s390x" ]; then
++       DEAD=0xd000     #s390x only returns page address in segv signal handler
++else
++       DEAD=0xdead
++fi
++for pattern in SIGSEGV $DEAD main "Aborted at [0-9]"; do
+   if ! grep --quiet "$pattern" signalhandler.out1; then
+     die "'$pattern' should appear in the output"
+   fi
diff --git a/3rdparty/libprocess/3rdparty/protobuf-2.5.0.patch b/3rdparty/libprocess/3rdparty/protobuf-2.5.0.patch
new file mode 100644
index 0000000..171695f
--- /dev/null
+++ b/3rdparty/libprocess/3rdparty/protobuf-2.5.0.patch
@@ -0,0 +1,209 @@
+From d099ec11fc8c2eb97df2bf2fbb6996066eefca46 Mon Sep 17 00:00:00 2001
+From: Stanislav Ochotnicky <sochotnicky@redhat.com>
+Date: Thu, 2 May 2013 10:43:47 +0200
+Subject: [PATCH] Add generic GCC support for atomic operations
+
+This is useful for architectures where no specialized code has been
+written.
+---
+ src/google/protobuf/stubs/atomicops.h              |   2 +-
+ .../stubs/atomicops_internals_generic_gcc.h        | 139 +++++++++++++++++++++
+ src/google/protobuf/stubs/platform_macros.h        |  14 ++-
+ 3 files changed, 153 insertions(+), 2 deletions(-)
+ create mode 100644 src/google/protobuf/stubs/atomicops_internals_generic_gcc.h
+
+diff --git a/src/google/protobuf/stubs/atomicops.h b/src/google/protobuf/stubs/atomicops.h
+index b8581fa..883b125 100644
+--- a/src/google/protobuf/stubs/atomicops.h
++++ b/src/google/protobuf/stubs/atomicops.h
+@@ -185,7 +185,7 @@ GOOGLE_PROTOBUF_ATOMICOPS_ERROR
+ #elif defined(__pnacl__)
+ #include <google/protobuf/stubs/atomicops_internals_pnacl.h>
+ #else
+-GOOGLE_PROTOBUF_ATOMICOPS_ERROR
++#include <google/protobuf/stubs/atomicops_internals_generic_gcc.h>
+ #endif
+ 
+ // Unknown.
+diff --git a/src/google/protobuf/stubs/atomicops_internals_generic_gcc.h b/src/google/protobuf/stubs/atomicops_internals_generic_gcc.h
+new file mode 100644
+index 0000000..3fc2a9b
+--- /dev/null
++++ b/src/google/protobuf/stubs/atomicops_internals_generic_gcc.h
+@@ -0,0 +1,139 @@
++// Protocol Buffers - Google's data interchange format
++// Copyright 2013 Red Hat Inc.  All rights reserved.
++// http://code.google.com/p/protobuf/
++//
++// Redistribution and use in source and binary forms, with or without
++// modification, are permitted provided that the following conditions are
++// met:
++//
++//     * Redistributions of source code must retain the above copyright
++// notice, this list of conditions and the following disclaimer.
++//     * Redistributions in binary form must reproduce the above
++// copyright notice, this list of conditions and the following disclaimer
++// in the documentation and/or other materials provided with the
++// distribution.
++//     * Neither the name of Red Hat Inc. nor the names of its
++// contributors may be used to endorse or promote products derived from
++// this software without specific prior written permission.
++//
++// THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS
++// "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT
++// LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR
++// A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT
++// OWNER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL,
++// SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT
++// LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE,
++// DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY
++// THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT
++// (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
++// OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
++
++// This file is an internal atomic implementation, use atomicops.h instead.
++
++#ifndef GOOGLE_PROTOBUF_ATOMICOPS_INTERNALS_GENERIC_GCC_H_
++#define GOOGLE_PROTOBUF_ATOMICOPS_INTERNALS_GENERIC_GCC_H_
++
++namespace google {
++namespace protobuf {
++namespace internal {
++
++inline Atomic32 NoBarrier_CompareAndSwap(volatile Atomic32* ptr,
++                                         Atomic32 old_value,
++                                         Atomic32 new_value) {
++  __atomic_compare_exchange_n(ptr, &old_value, new_value, true,
++                              __ATOMIC_RELAXED, __ATOMIC_RELAXED);
++  return old_value;
++}
++
++inline Atomic32 NoBarrier_AtomicExchange(volatile Atomic32* ptr,
++                                         Atomic32 new_value) {
++  return __atomic_exchange_n(ptr, new_value, __ATOMIC_RELAXED);
++}
++
++inline Atomic32 NoBarrier_AtomicIncrement(volatile Atomic32* ptr,
++                                          Atomic32 increment) {
++  return __atomic_add_fetch(ptr, increment, __ATOMIC_RELAXED);
++}
++
++inline Atomic32 Barrier_AtomicIncrement(volatile Atomic32* ptr,
++                                        Atomic32 increment) {
++  return __atomic_add_fetch(ptr, increment, __ATOMIC_SEQ_CST);
++}
++
++inline Atomic32 Acquire_CompareAndSwap(volatile Atomic32* ptr,
++                                       Atomic32 old_value,
++                                       Atomic32 new_value) {
++  __atomic_compare_exchange(ptr, &old_value, &new_value, true,
++                            __ATOMIC_ACQUIRE, __ATOMIC_ACQUIRE);
++  return old_value;
++}
++
++inline Atomic32 Release_CompareAndSwap(volatile Atomic32* ptr,
++                                       Atomic32 old_value,
++                                       Atomic32 new_value) {
++  __atomic_compare_exchange_n(ptr, &old_value, new_value, true,
++                            __ATOMIC_RELEASE, __ATOMIC_ACQUIRE);
++  return old_value;
++}
++
++inline void NoBarrier_Store(volatile Atomic32* ptr, Atomic32 value) {
++  __atomic_store_n(ptr, value, __ATOMIC_RELAXED);
++}
++
++inline void MemoryBarrier() {
++  __sync_synchronize();
++}
++
++inline void Acquire_Store(volatile Atomic32* ptr, Atomic32 value) {
++  __atomic_store_n(ptr, value, __ATOMIC_ACQUIRE);
++}
++
++inline void Release_Store(volatile Atomic32* ptr, Atomic32 value) {
++  __atomic_store_n(ptr, value, __ATOMIC_RELEASE);
++}
++
++inline Atomic32 NoBarrier_Load(volatile const Atomic32* ptr) {
++  return __atomic_load_n(ptr, __ATOMIC_RELAXED);
++}
++
++inline Atomic32 Acquire_Load(volatile const Atomic32* ptr) {
++  return __atomic_load_n(ptr, __ATOMIC_ACQUIRE);
++}
++
++inline Atomic32 Release_Load(volatile const Atomic32* ptr) {
++  return __atomic_load_n(ptr, __ATOMIC_RELEASE);
++}
++
++#ifdef __LP64__
++
++inline void Release_Store(volatile Atomic64* ptr, Atomic64 value) {
++  __atomic_store_n(ptr, value, __ATOMIC_RELEASE);
++}
++
++inline Atomic64 Acquire_Load(volatile const Atomic64* ptr) {
++  return __atomic_load_n(ptr, __ATOMIC_ACQUIRE);
++}
++
++inline Atomic64 Acquire_CompareAndSwap(volatile Atomic64* ptr,
++                                       Atomic64 old_value,
++                                       Atomic64 new_value) {
++  __atomic_compare_exchange_n(ptr, &old_value, new_value, true,
++                              __ATOMIC_ACQUIRE, __ATOMIC_ACQUIRE);
++  return old_value;
++}
++
++inline Atomic64 NoBarrier_CompareAndSwap(volatile Atomic64* ptr,
++                                         Atomic64 old_value,
++                                         Atomic64 new_value) {
++  __atomic_compare_exchange_n(ptr, &old_value, new_value, true,
++                            __ATOMIC_RELAXED, __ATOMIC_RELAXED);
++  return old_value;
++}
++
++#endif // defined(__LP64__)
++
++}  // namespace internal
++}  // namespace protobuf
++}  // namespace google
++
++#endif  // GOOGLE_PROTOBUF_ATOMICOPS_INTERNALS_GENERIC_GCC_H_
+diff --git a/src/google/protobuf/stubs/platform_macros.h b/src/google/protobuf/stubs/platform_macros.h
+index b1df60e..db691d8 100644
+--- a/src/google/protobuf/stubs/platform_macros.h
++++ b/src/google/protobuf/stubs/platform_macros.h
+@@ -43,6 +43,9 @@
+ #elif defined(_M_IX86) || defined(__i386__)
+ #define GOOGLE_PROTOBUF_ARCH_IA32 1
+ #define GOOGLE_PROTOBUF_ARCH_32_BIT 1
++#elif defined(__aarch64__)
++#define GOOGLE_PROTOBUF_ARCH_AARCH64 1
++#define GOOGLE_PROTOBUF_ARCH_64_BIT 1
+ #elif defined(__QNX__)
+ #define GOOGLE_PROTOBUF_ARCH_ARM_QNX 1
+ #define GOOGLE_PROTOBUF_ARCH_32_BIT 1
+@@ -54,9 +57,18 @@
+ #define GOOGLE_PROTOBUF_ARCH_32_BIT 1
+ #elif defined(__pnacl__)
+ #define GOOGLE_PROTOBUF_ARCH_32_BIT 1
+-#elif defined(__ppc__)
++#elif defined(__ppc64__) || defined(__PPC64__)
++#define GOOGLE_PROTOBUF_ARCH_PPC64 1
++#define GOOGLE_PROTOBUF_ARCH_64_BIT 1
++#elif defined(__ppc__) || defined(__PPC__)
+ #define GOOGLE_PROTOBUF_ARCH_PPC 1
+ #define GOOGLE_PROTOBUF_ARCH_32_BIT 1
++#elif defined(__s390x__)
++#define GOOGLE_PROTOBUF_ARCH_64_BIT 1
++#define GOOGLE_PROTOBUF_ARCH_S390X 1
++#elif defined(__s390__)
++#define GOOGLE_PROTOBUF_ARCH_32_BIT 1
++#define GOOGLE_PROTOBUF_ARCH_S390 1
+ #else
+ #error Host architecture was not detected as supported by protobuf
+ #endif
+-- 
+1.8.1.4
+
diff --git a/3rdparty/libprocess/3rdparty/ry-http-parser-1c3624a.patch b/3rdparty/libprocess/3rdparty/ry-http-parser-1c3624a.patch
new file mode 100644
index 0000000..1436ef0
--- /dev/null
+++ b/3rdparty/libprocess/3rdparty/ry-http-parser-1c3624a.patch
@@ -0,0 +1,46 @@
+diff --git a/http_parser.c b/http_parser.c
+index 9c5640f..5834e65 100644
+--- a/http_parser.c
++++ b/http_parser.c
+@@ -324,6 +324,7 @@ size_t http_parser_execute (http_parser *parser,
+   char c, ch;
+   const char *p = data, *pe;
+   int64_t to_read;
++  int8_t length;
+ 
+   enum state state = (enum state) parser->state;
+   enum header_states header_state = (enum header_states) parser->header_state;
+@@ -1460,9 +1461,9 @@ size_t http_parser_execute (http_parser *parser,
+       {
+         assert(parser->flags & F_CHUNKED);
+ 
+-        c = unhex[(unsigned char)ch];
+-        if (c == -1) goto error;
+-        parser->content_length = c;
++        length = unhex[(unsigned char)ch];
++        if (length == -1) goto error;
++        parser->content_length = length;
+         state = s_chunk_size;
+         break;
+       }
+@@ -1476,9 +1477,9 @@ size_t http_parser_execute (http_parser *parser,
+           break;
+         }
+ 
+-        c = unhex[(unsigned char)ch];
++        length = unhex[(unsigned char)ch];
+ 
+-        if (c == -1) {
++        if (length == -1) {
+           if (ch == ';' || ch == ' ') {
+             state = s_chunk_parameters;
+             break;
+@@ -1487,7 +1488,7 @@ size_t http_parser_execute (http_parser *parser,
+         }
+ 
+         parser->content_length *= 16;
+-        parser->content_length += c;
++        parser->content_length += length;
+         break;
+       }
+
diff --git a/3rdparty/zookeeper-3.4.5.patch b/3rdparty/zookeeper-3.4.5.patch
index 3ca180d..e1a3ff8 100644
--- a/3rdparty/zookeeper-3.4.5.patch
+++ b/3rdparty/zookeeper-3.4.5.patch
@@ -104,3 +104,20 @@ index 8916674..69bea16 100644
      buf.append((char*)&tmp64,sizeof(sessionId));
      tmp=htonl(passwd_len);
      buf.append((char*)&tmp,sizeof(tmp));
+diff --git a/src/c/src/mt_adaptor.c b/src/c/src/mt_adaptor.c
+index 974063f..5fb2c48 100644
+--- a/src/c/src/mt_adaptor.c
++++ b/src/c/src/mt_adaptor.c
+@@ -484,11 +484,7 @@ int32_t fetch_and_add(volatile int32_t* operand, int incr)
+ {
+ #ifndef WIN32
+     int32_t result;
+-    asm __volatile__(
+-         "lock xaddl %0,%1\n"
+-         : "=r"(result), "=m"(*(int *)operand)
+-         : "0"(incr)
+-         : "memory");
++   result = __sync_fetch_and_add(operand, incr);
+    return result;
+ #else
+     volatile int32_t result;
diff --git a/src/linux/fs.cpp b/src/linux/fs.cpp
index 27dc3e4..27cab69 100644
--- a/src/linux/fs.cpp
+++ b/src/linux/fs.cpp
@@ -35,6 +35,8 @@
 #include <stout/os/read.hpp>
 #include <stout/os/stat.hpp>
 
+#include <linux/unistd.h>
+
 #include "linux/fs.hpp"
 
 using std::string;
```