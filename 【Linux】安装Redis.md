## 1. 下载
Redis是一个开源的使用ANSI C语言编写、支持网络、可基于内存亦可持久化的日志型、Key-Value数据库，
并提供多种语言的API。它支持丰富的数据类型，和高速的内存读写。正在逐步取代memcached的地位。

Redis并不正式支持Windows。微软开放技术小组开发和维护了一个Windows版本。 
- Linux版（官网）下载：[http://redis.io/download](http://redis.io/download)
- Windows版下载：[https://github.com/ServiceStack/redis-windows](https://github.com/ServiceStack/redis-windows)

Linux版，可以通过在官网直接下载tar.gz的安装包，也可以通过wget的方式下载：
```bash
[root@wusc001 install]# wget http://download.redis.io/releases/redis-5.0.6.tar.gz
--2019-11-15 17:07:06--  http://download.redis.io/releases/redis-5.0.6.tar.gz
Resolving download.redis.io (download.redis.io)... 109.74.203.151
Connecting to download.redis.io (download.redis.io)|109.74.203.151|:80... connected.
HTTP request sent, awaiting response... 200 OK
Length: 1979873 (1.9M) [application/x-gzip]
Saving to: ‘redis-5.0.6.tar.gz’

100%[=====================================================================================================================================================>] 1,979,873   1.24MB/s   in 1.5s   

2019-11-15 17:07:09 (1.24 MB/s) - ‘redis-5.0.6.tar.gz’ saved [1979873/1979873]
```

## 2. 安装
```bash
[root@wusc001 install]# tar zxvf redis-5.0.6.tar.gz -C ../redis
redis-5.0.6/
redis-5.0.6/.gitignore
redis-5.0.6/00-RELEASENOTES
redis-5.0.6/BUGS
redis-5.0.6/CONTRIBUTING
redis-5.0.6/COPYING
redis-5.0.6/INSTALL
redis-5.0.6/MANIFESTO
redis-5.0.6/Makefile
redis-5.0.6/README.md
redis-5.0.6/deps/
redis-5.0.6/deps/Makefile
redis-5.0.6/deps/README.md
redis-5.0.6/deps/hiredis/
redis-5.0.6/deps/hiredis/.gitignore
redis-5.0.6/deps/hiredis/.travis.yml
redis-5.0.6/deps/hiredis/CHANGELOG.md
redis-5.0.6/deps/hiredis/COPYING
redis-5.0.6/deps/hiredis/Makefile
redis-5.0.6/deps/hiredis/README.md
redis-5.0.6/deps/hiredis/adapters/
redis-5.0.6/deps/hiredis/adapters/ae.h
redis-5.0.6/deps/hiredis/adapters/glib.h
redis-5.0.6/deps/hiredis/adapters/ivykis.h
redis-5.0.6/deps/hiredis/adapters/libev.h
redis-5.0.6/deps/hiredis/adapters/libevent.h
redis-5.0.6/deps/hiredis/adapters/libuv.h
redis-5.0.6/deps/hiredis/adapters/macosx.h
redis-5.0.6/deps/hiredis/adapters/qt.h
redis-5.0.6/deps/hiredis/appveyor.yml
redis-5.0.6/deps/hiredis/async.c
redis-5.0.6/deps/hiredis/async.h
redis-5.0.6/deps/hiredis/dict.c
redis-5.0.6/deps/hiredis/dict.h
redis-5.0.6/deps/hiredis/examples/
redis-5.0.6/deps/hiredis/examples/example-ae.c
redis-5.0.6/deps/hiredis/examples/example-glib.c
redis-5.0.6/deps/hiredis/examples/example-ivykis.c
redis-5.0.6/deps/hiredis/examples/example-libev.c
redis-5.0.6/deps/hiredis/examples/example-libevent.c
redis-5.0.6/deps/hiredis/examples/example-libuv.c
redis-5.0.6/deps/hiredis/examples/example-macosx.c
redis-5.0.6/deps/hiredis/examples/example-qt.cpp
redis-5.0.6/deps/hiredis/examples/example-qt.h
redis-5.0.6/deps/hiredis/examples/example.c
redis-5.0.6/deps/hiredis/fmacros.h
redis-5.0.6/deps/hiredis/hiredis.c
redis-5.0.6/deps/hiredis/hiredis.h
redis-5.0.6/deps/hiredis/net.c
redis-5.0.6/deps/hiredis/net.h
redis-5.0.6/deps/hiredis/read.c
redis-5.0.6/deps/hiredis/read.h
redis-5.0.6/deps/hiredis/sds.c
redis-5.0.6/deps/hiredis/sds.h
redis-5.0.6/deps/hiredis/sdsalloc.h
redis-5.0.6/deps/hiredis/test.c
redis-5.0.6/deps/hiredis/win32.h
redis-5.0.6/deps/jemalloc/
redis-5.0.6/deps/jemalloc/.appveyor.yml
redis-5.0.6/deps/jemalloc/.autom4te.cfg
redis-5.0.6/deps/jemalloc/.gitattributes
redis-5.0.6/deps/jemalloc/.gitignore
redis-5.0.6/deps/jemalloc/.travis.yml
redis-5.0.6/deps/jemalloc/COPYING
redis-5.0.6/deps/jemalloc/ChangeLog
redis-5.0.6/deps/jemalloc/INSTALL.md
redis-5.0.6/deps/jemalloc/Makefile.in
redis-5.0.6/deps/jemalloc/README
redis-5.0.6/deps/jemalloc/TUNING.md
redis-5.0.6/deps/jemalloc/VERSION
redis-5.0.6/deps/jemalloc/autogen.sh
redis-5.0.6/deps/jemalloc/bin/
redis-5.0.6/deps/jemalloc/bin/jemalloc-config.in
redis-5.0.6/deps/jemalloc/bin/jemalloc.sh.in
redis-5.0.6/deps/jemalloc/bin/jeprof.in
redis-5.0.6/deps/jemalloc/build-aux/
redis-5.0.6/deps/jemalloc/build-aux/config.guess
redis-5.0.6/deps/jemalloc/build-aux/config.sub
redis-5.0.6/deps/jemalloc/build-aux/install-sh
redis-5.0.6/deps/jemalloc/config.stamp.in
redis-5.0.6/deps/jemalloc/configure
redis-5.0.6/deps/jemalloc/configure.ac
redis-5.0.6/deps/jemalloc/doc/
redis-5.0.6/deps/jemalloc/doc/html.xsl.in
redis-5.0.6/deps/jemalloc/doc/jemalloc.xml.in
redis-5.0.6/deps/jemalloc/doc/manpages.xsl.in
redis-5.0.6/deps/jemalloc/doc/stylesheet.xsl
redis-5.0.6/deps/jemalloc/include/
redis-5.0.6/deps/jemalloc/include/jemalloc/
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/arena_externs.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/arena_inlines_a.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/arena_inlines_b.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/arena_stats.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/arena_structs_a.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/arena_structs_b.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/arena_types.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/assert.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/atomic.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/atomic_c11.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/atomic_gcc_atomic.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/atomic_gcc_sync.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/atomic_msvc.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/background_thread_externs.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/background_thread_inlines.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/background_thread_structs.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/base_externs.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/base_inlines.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/base_structs.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/base_types.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/bin.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/bin_stats.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/bit_util.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/bitmap.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/cache_bin.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/ckh.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/ctl.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/div.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/emitter.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/extent_dss.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/extent_externs.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/extent_inlines.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/extent_mmap.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/extent_structs.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/extent_types.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/hash.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/hooks.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/jemalloc_internal_decls.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/jemalloc_internal_defs.h.in
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/jemalloc_internal_externs.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/jemalloc_internal_includes.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/jemalloc_internal_inlines_a.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/jemalloc_internal_inlines_b.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/jemalloc_internal_inlines_c.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/jemalloc_internal_macros.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/jemalloc_internal_types.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/jemalloc_preamble.h.in
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/large_externs.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/log.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/malloc_io.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/mutex.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/mutex_pool.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/mutex_prof.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/nstime.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/pages.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/ph.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/private_namespace.sh
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/private_symbols.sh
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/prng.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/prof_externs.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/prof_inlines_a.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/prof_inlines_b.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/prof_structs.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/prof_types.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/public_namespace.sh
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/public_unnamespace.sh
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/ql.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/qr.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/rb.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/rtree.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/rtree_tsd.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/size_classes.sh
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/smoothstep.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/smoothstep.sh
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/spin.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/stats.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/sz.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/tcache_externs.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/tcache_inlines.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/tcache_structs.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/tcache_types.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/ticker.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/tsd.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/tsd_generic.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/tsd_malloc_thread_cleanup.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/tsd_tls.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/tsd_types.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/tsd_win.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/util.h
redis-5.0.6/deps/jemalloc/include/jemalloc/internal/witness.h
redis-5.0.6/deps/jemalloc/include/jemalloc/jemalloc.sh
redis-5.0.6/deps/jemalloc/include/jemalloc/jemalloc_defs.h.in
redis-5.0.6/deps/jemalloc/include/jemalloc/jemalloc_macros.h.in
redis-5.0.6/deps/jemalloc/include/jemalloc/jemalloc_mangle.sh
redis-5.0.6/deps/jemalloc/include/jemalloc/jemalloc_protos.h.in
redis-5.0.6/deps/jemalloc/include/jemalloc/jemalloc_rename.sh
redis-5.0.6/deps/jemalloc/include/jemalloc/jemalloc_typedefs.h.in
redis-5.0.6/deps/jemalloc/include/msvc_compat/
redis-5.0.6/deps/jemalloc/include/msvc_compat/C99/
redis-5.0.6/deps/jemalloc/include/msvc_compat/C99/stdbool.h
redis-5.0.6/deps/jemalloc/include/msvc_compat/C99/stdint.h
redis-5.0.6/deps/jemalloc/include/msvc_compat/strings.h
redis-5.0.6/deps/jemalloc/include/msvc_compat/windows_extra.h
redis-5.0.6/deps/jemalloc/jemalloc.pc.in
redis-5.0.6/deps/jemalloc/m4/
redis-5.0.6/deps/jemalloc/m4/ax_cxx_compile_stdcxx.m4
redis-5.0.6/deps/jemalloc/msvc/
redis-5.0.6/deps/jemalloc/msvc/ReadMe.txt
redis-5.0.6/deps/jemalloc/msvc/jemalloc_vc2015.sln
redis-5.0.6/deps/jemalloc/msvc/jemalloc_vc2017.sln
redis-5.0.6/deps/jemalloc/msvc/projects/
redis-5.0.6/deps/jemalloc/msvc/projects/vc2015/
redis-5.0.6/deps/jemalloc/msvc/projects/vc2015/jemalloc/
redis-5.0.6/deps/jemalloc/msvc/projects/vc2015/jemalloc/jemalloc.vcxproj
redis-5.0.6/deps/jemalloc/msvc/projects/vc2015/jemalloc/jemalloc.vcxproj.filters
redis-5.0.6/deps/jemalloc/msvc/projects/vc2015/test_threads/
redis-5.0.6/deps/jemalloc/msvc/projects/vc2015/test_threads/test_threads.vcxproj
redis-5.0.6/deps/jemalloc/msvc/projects/vc2015/test_threads/test_threads.vcxproj.filters
redis-5.0.6/deps/jemalloc/msvc/projects/vc2017/
redis-5.0.6/deps/jemalloc/msvc/projects/vc2017/jemalloc/
redis-5.0.6/deps/jemalloc/msvc/projects/vc2017/jemalloc/jemalloc.vcxproj
redis-5.0.6/deps/jemalloc/msvc/projects/vc2017/jemalloc/jemalloc.vcxproj.filters
redis-5.0.6/deps/jemalloc/msvc/projects/vc2017/test_threads/
redis-5.0.6/deps/jemalloc/msvc/projects/vc2017/test_threads/test_threads.vcxproj
redis-5.0.6/deps/jemalloc/msvc/projects/vc2017/test_threads/test_threads.vcxproj.filters
redis-5.0.6/deps/jemalloc/msvc/test_threads/
redis-5.0.6/deps/jemalloc/msvc/test_threads/test_threads.cpp
redis-5.0.6/deps/jemalloc/msvc/test_threads/test_threads.h
redis-5.0.6/deps/jemalloc/msvc/test_threads/test_threads_main.cpp
redis-5.0.6/deps/jemalloc/run_tests.sh
redis-5.0.6/deps/jemalloc/scripts/
redis-5.0.6/deps/jemalloc/scripts/gen_run_tests.py
redis-5.0.6/deps/jemalloc/scripts/gen_travis.py
redis-5.0.6/deps/jemalloc/src/
redis-5.0.6/deps/jemalloc/src/arena.c
redis-5.0.6/deps/jemalloc/src/background_thread.c
redis-5.0.6/deps/jemalloc/src/base.c
redis-5.0.6/deps/jemalloc/src/bin.c
redis-5.0.6/deps/jemalloc/src/bitmap.c
redis-5.0.6/deps/jemalloc/src/ckh.c
redis-5.0.6/deps/jemalloc/src/ctl.c
redis-5.0.6/deps/jemalloc/src/div.c
redis-5.0.6/deps/jemalloc/src/extent.c
redis-5.0.6/deps/jemalloc/src/extent_dss.c
redis-5.0.6/deps/jemalloc/src/extent_mmap.c
redis-5.0.6/deps/jemalloc/src/hash.c
redis-5.0.6/deps/jemalloc/src/hooks.c
redis-5.0.6/deps/jemalloc/src/jemalloc.c
redis-5.0.6/deps/jemalloc/src/jemalloc_cpp.cpp
redis-5.0.6/deps/jemalloc/src/large.c
redis-5.0.6/deps/jemalloc/src/log.c
redis-5.0.6/deps/jemalloc/src/malloc_io.c
redis-5.0.6/deps/jemalloc/src/mutex.c
redis-5.0.6/deps/jemalloc/src/mutex_pool.c
redis-5.0.6/deps/jemalloc/src/nstime.c
redis-5.0.6/deps/jemalloc/src/pages.c
redis-5.0.6/deps/jemalloc/src/prng.c
redis-5.0.6/deps/jemalloc/src/prof.c
redis-5.0.6/deps/jemalloc/src/rtree.c
redis-5.0.6/deps/jemalloc/src/stats.c
redis-5.0.6/deps/jemalloc/src/sz.c
redis-5.0.6/deps/jemalloc/src/tcache.c
redis-5.0.6/deps/jemalloc/src/ticker.c
redis-5.0.6/deps/jemalloc/src/tsd.c
redis-5.0.6/deps/jemalloc/src/witness.c
redis-5.0.6/deps/jemalloc/src/zone.c
redis-5.0.6/deps/jemalloc/test/
redis-5.0.6/deps/jemalloc/test/include/
redis-5.0.6/deps/jemalloc/test/include/test/
redis-5.0.6/deps/jemalloc/test/include/test/SFMT-alti.h
redis-5.0.6/deps/jemalloc/test/include/test/SFMT-params.h
redis-5.0.6/deps/jemalloc/test/include/test/SFMT-params11213.h
redis-5.0.6/deps/jemalloc/test/include/test/SFMT-params1279.h
redis-5.0.6/deps/jemalloc/test/include/test/SFMT-params132049.h
redis-5.0.6/deps/jemalloc/test/include/test/SFMT-params19937.h
redis-5.0.6/deps/jemalloc/test/include/test/SFMT-params216091.h
redis-5.0.6/deps/jemalloc/test/include/test/SFMT-params2281.h
redis-5.0.6/deps/jemalloc/test/include/test/SFMT-params4253.h
redis-5.0.6/deps/jemalloc/test/include/test/SFMT-params44497.h
redis-5.0.6/deps/jemalloc/test/include/test/SFMT-params607.h
redis-5.0.6/deps/jemalloc/test/include/test/SFMT-params86243.h
redis-5.0.6/deps/jemalloc/test/include/test/SFMT-sse2.h
redis-5.0.6/deps/jemalloc/test/include/test/SFMT.h
redis-5.0.6/deps/jemalloc/test/include/test/btalloc.h
redis-5.0.6/deps/jemalloc/test/include/test/extent_hooks.h
redis-5.0.6/deps/jemalloc/test/include/test/jemalloc_test.h.in
redis-5.0.6/deps/jemalloc/test/include/test/jemalloc_test_defs.h.in
redis-5.0.6/deps/jemalloc/test/include/test/math.h
redis-5.0.6/deps/jemalloc/test/include/test/mq.h
redis-5.0.6/deps/jemalloc/test/include/test/mtx.h
redis-5.0.6/deps/jemalloc/test/include/test/test.h
redis-5.0.6/deps/jemalloc/test/include/test/thd.h
redis-5.0.6/deps/jemalloc/test/include/test/timer.h
redis-5.0.6/deps/jemalloc/test/integration/
redis-5.0.6/deps/jemalloc/test/integration/MALLOCX_ARENA.c
redis-5.0.6/deps/jemalloc/test/integration/aligned_alloc.c
redis-5.0.6/deps/jemalloc/test/integration/allocated.c
redis-5.0.6/deps/jemalloc/test/integration/cpp/
redis-5.0.6/deps/jemalloc/test/integration/cpp/basic.cpp
redis-5.0.6/deps/jemalloc/test/integration/extent.c
redis-5.0.6/deps/jemalloc/test/integration/extent.sh
redis-5.0.6/deps/jemalloc/test/integration/mallocx.c
redis-5.0.6/deps/jemalloc/test/integration/mallocx.sh
redis-5.0.6/deps/jemalloc/test/integration/overflow.c
redis-5.0.6/deps/jemalloc/test/integration/posix_memalign.c
redis-5.0.6/deps/jemalloc/test/integration/rallocx.c
redis-5.0.6/deps/jemalloc/test/integration/sdallocx.c
redis-5.0.6/deps/jemalloc/test/integration/thread_arena.c
redis-5.0.6/deps/jemalloc/test/integration/thread_tcache_enabled.c
redis-5.0.6/deps/jemalloc/test/integration/xallocx.c
redis-5.0.6/deps/jemalloc/test/integration/xallocx.sh
redis-5.0.6/deps/jemalloc/test/src/
redis-5.0.6/deps/jemalloc/test/src/SFMT.c
redis-5.0.6/deps/jemalloc/test/src/btalloc.c
redis-5.0.6/deps/jemalloc/test/src/btalloc_0.c
redis-5.0.6/deps/jemalloc/test/src/btalloc_1.c
redis-5.0.6/deps/jemalloc/test/src/math.c
redis-5.0.6/deps/jemalloc/test/src/mq.c
redis-5.0.6/deps/jemalloc/test/src/mtx.c
redis-5.0.6/deps/jemalloc/test/src/test.c
redis-5.0.6/deps/jemalloc/test/src/thd.c
redis-5.0.6/deps/jemalloc/test/src/timer.c
redis-5.0.6/deps/jemalloc/test/stress/
redis-5.0.6/deps/jemalloc/test/stress/microbench.c
redis-5.0.6/deps/jemalloc/test/test.sh.in
redis-5.0.6/deps/jemalloc/test/unit/
redis-5.0.6/deps/jemalloc/test/unit/SFMT.c
redis-5.0.6/deps/jemalloc/test/unit/a0.c
redis-5.0.6/deps/jemalloc/test/unit/arena_reset.c
redis-5.0.6/deps/jemalloc/test/unit/arena_reset_prof.c
redis-5.0.6/deps/jemalloc/test/unit/arena_reset_prof.sh
redis-5.0.6/deps/jemalloc/test/unit/atomic.c
redis-5.0.6/deps/jemalloc/test/unit/background_thread.c
redis-5.0.6/deps/jemalloc/test/unit/background_thread_enable.c
redis-5.0.6/deps/jemalloc/test/unit/base.c
redis-5.0.6/deps/jemalloc/test/unit/bit_util.c
redis-5.0.6/deps/jemalloc/test/unit/bitmap.c
redis-5.0.6/deps/jemalloc/test/unit/ckh.c
redis-5.0.6/deps/jemalloc/test/unit/decay.c
redis-5.0.6/deps/jemalloc/test/unit/decay.sh
redis-5.0.6/deps/jemalloc/test/unit/div.c
redis-5.0.6/deps/jemalloc/test/unit/emitter.c
redis-5.0.6/deps/jemalloc/test/unit/extent_quantize.c
redis-5.0.6/deps/jemalloc/test/unit/fork.c
redis-5.0.6/deps/jemalloc/test/unit/hash.c
redis-5.0.6/deps/jemalloc/test/unit/hooks.c
redis-5.0.6/deps/jemalloc/test/unit/junk.c
redis-5.0.6/deps/jemalloc/test/unit/junk.sh
redis-5.0.6/deps/jemalloc/test/unit/junk_alloc.c
redis-5.0.6/deps/jemalloc/test/unit/junk_alloc.sh
redis-5.0.6/deps/jemalloc/test/unit/junk_free.c
redis-5.0.6/deps/jemalloc/test/unit/junk_free.sh
redis-5.0.6/deps/jemalloc/test/unit/log.c
redis-5.0.6/deps/jemalloc/test/unit/mallctl.c
redis-5.0.6/deps/jemalloc/test/unit/malloc_io.c
redis-5.0.6/deps/jemalloc/test/unit/math.c
redis-5.0.6/deps/jemalloc/test/unit/mq.c
redis-5.0.6/deps/jemalloc/test/unit/mtx.c
redis-5.0.6/deps/jemalloc/test/unit/nstime.c
redis-5.0.6/deps/jemalloc/test/unit/pack.c
redis-5.0.6/deps/jemalloc/test/unit/pack.sh
redis-5.0.6/deps/jemalloc/test/unit/pages.c
redis-5.0.6/deps/jemalloc/test/unit/ph.c
redis-5.0.6/deps/jemalloc/test/unit/prng.c
redis-5.0.6/deps/jemalloc/test/unit/prof_accum.c
redis-5.0.6/deps/jemalloc/test/unit/prof_accum.sh
redis-5.0.6/deps/jemalloc/test/unit/prof_active.c
redis-5.0.6/deps/jemalloc/test/unit/prof_active.sh
redis-5.0.6/deps/jemalloc/test/unit/prof_gdump.c
redis-5.0.6/deps/jemalloc/test/unit/prof_gdump.sh
redis-5.0.6/deps/jemalloc/test/unit/prof_idump.c
redis-5.0.6/deps/jemalloc/test/unit/prof_idump.sh
redis-5.0.6/deps/jemalloc/test/unit/prof_reset.c
redis-5.0.6/deps/jemalloc/test/unit/prof_reset.sh
redis-5.0.6/deps/jemalloc/test/unit/prof_tctx.c
redis-5.0.6/deps/jemalloc/test/unit/prof_tctx.sh
redis-5.0.6/deps/jemalloc/test/unit/prof_thread_name.c
redis-5.0.6/deps/jemalloc/test/unit/prof_thread_name.sh
redis-5.0.6/deps/jemalloc/test/unit/ql.c
redis-5.0.6/deps/jemalloc/test/unit/qr.c
redis-5.0.6/deps/jemalloc/test/unit/rb.c
redis-5.0.6/deps/jemalloc/test/unit/retained.c
redis-5.0.6/deps/jemalloc/test/unit/rtree.c
redis-5.0.6/deps/jemalloc/test/unit/size_classes.c
redis-5.0.6/deps/jemalloc/test/unit/slab.c
redis-5.0.6/deps/jemalloc/test/unit/smoothstep.c
redis-5.0.6/deps/jemalloc/test/unit/spin.c
redis-5.0.6/deps/jemalloc/test/unit/stats.c
redis-5.0.6/deps/jemalloc/test/unit/stats_print.c
redis-5.0.6/deps/jemalloc/test/unit/ticker.c
redis-5.0.6/deps/jemalloc/test/unit/tsd.c
redis-5.0.6/deps/jemalloc/test/unit/witness.c
redis-5.0.6/deps/jemalloc/test/unit/zero.c
redis-5.0.6/deps/jemalloc/test/unit/zero.sh
redis-5.0.6/deps/linenoise/
redis-5.0.6/deps/linenoise/.gitignore
redis-5.0.6/deps/linenoise/Makefile
redis-5.0.6/deps/linenoise/README.markdown
redis-5.0.6/deps/linenoise/example.c
redis-5.0.6/deps/linenoise/linenoise.c
redis-5.0.6/deps/linenoise/linenoise.h
redis-5.0.6/deps/lua/
redis-5.0.6/deps/lua/COPYRIGHT
redis-5.0.6/deps/lua/HISTORY
redis-5.0.6/deps/lua/INSTALL
redis-5.0.6/deps/lua/Makefile
redis-5.0.6/deps/lua/README
redis-5.0.6/deps/lua/doc/
redis-5.0.6/deps/lua/doc/contents.html
redis-5.0.6/deps/lua/doc/cover.png
redis-5.0.6/deps/lua/doc/logo.gif
redis-5.0.6/deps/lua/doc/lua.1
redis-5.0.6/deps/lua/doc/lua.css
redis-5.0.6/deps/lua/doc/lua.html
redis-5.0.6/deps/lua/doc/luac.1
redis-5.0.6/deps/lua/doc/luac.html
redis-5.0.6/deps/lua/doc/manual.css
redis-5.0.6/deps/lua/doc/manual.html
redis-5.0.6/deps/lua/doc/readme.html
redis-5.0.6/deps/lua/etc/
redis-5.0.6/deps/lua/etc/Makefile
redis-5.0.6/deps/lua/etc/README
redis-5.0.6/deps/lua/etc/all.c
redis-5.0.6/deps/lua/etc/lua.hpp
redis-5.0.6/deps/lua/etc/lua.ico
redis-5.0.6/deps/lua/etc/lua.pc
redis-5.0.6/deps/lua/etc/luavs.bat
redis-5.0.6/deps/lua/etc/min.c
redis-5.0.6/deps/lua/etc/noparser.c
redis-5.0.6/deps/lua/etc/strict.lua
redis-5.0.6/deps/lua/src/
redis-5.0.6/deps/lua/src/Makefile
redis-5.0.6/deps/lua/src/fpconv.c
redis-5.0.6/deps/lua/src/fpconv.h
redis-5.0.6/deps/lua/src/lapi.c
redis-5.0.6/deps/lua/src/lapi.h
redis-5.0.6/deps/lua/src/lauxlib.c
redis-5.0.6/deps/lua/src/lauxlib.h
redis-5.0.6/deps/lua/src/lbaselib.c
redis-5.0.6/deps/lua/src/lcode.c
redis-5.0.6/deps/lua/src/lcode.h
redis-5.0.6/deps/lua/src/ldblib.c
redis-5.0.6/deps/lua/src/ldebug.c
redis-5.0.6/deps/lua/src/ldebug.h
redis-5.0.6/deps/lua/src/ldo.c
redis-5.0.6/deps/lua/src/ldo.h
redis-5.0.6/deps/lua/src/ldump.c
redis-5.0.6/deps/lua/src/lfunc.c
redis-5.0.6/deps/lua/src/lfunc.h
redis-5.0.6/deps/lua/src/lgc.c
redis-5.0.6/deps/lua/src/lgc.h
redis-5.0.6/deps/lua/src/linit.c
redis-5.0.6/deps/lua/src/liolib.c
redis-5.0.6/deps/lua/src/llex.c
redis-5.0.6/deps/lua/src/llex.h
redis-5.0.6/deps/lua/src/llimits.h
redis-5.0.6/deps/lua/src/lmathlib.c
redis-5.0.6/deps/lua/src/lmem.c
redis-5.0.6/deps/lua/src/lmem.h
redis-5.0.6/deps/lua/src/loadlib.c
redis-5.0.6/deps/lua/src/lobject.c
redis-5.0.6/deps/lua/src/lobject.h
redis-5.0.6/deps/lua/src/lopcodes.c
redis-5.0.6/deps/lua/src/lopcodes.h
redis-5.0.6/deps/lua/src/loslib.c
redis-5.0.6/deps/lua/src/lparser.c
redis-5.0.6/deps/lua/src/lparser.h
redis-5.0.6/deps/lua/src/lstate.c
redis-5.0.6/deps/lua/src/lstate.h
redis-5.0.6/deps/lua/src/lstring.c
redis-5.0.6/deps/lua/src/lstring.h
redis-5.0.6/deps/lua/src/lstrlib.c
redis-5.0.6/deps/lua/src/ltable.c
redis-5.0.6/deps/lua/src/ltable.h
redis-5.0.6/deps/lua/src/ltablib.c
redis-5.0.6/deps/lua/src/ltm.c
redis-5.0.6/deps/lua/src/ltm.h
redis-5.0.6/deps/lua/src/lua.c
redis-5.0.6/deps/lua/src/lua.h
redis-5.0.6/deps/lua/src/lua_bit.c
redis-5.0.6/deps/lua/src/lua_cjson.c
redis-5.0.6/deps/lua/src/lua_cmsgpack.c
redis-5.0.6/deps/lua/src/lua_struct.c
redis-5.0.6/deps/lua/src/luac.c
redis-5.0.6/deps/lua/src/luaconf.h
redis-5.0.6/deps/lua/src/lualib.h
redis-5.0.6/deps/lua/src/lundump.c
redis-5.0.6/deps/lua/src/lundump.h
redis-5.0.6/deps/lua/src/lvm.c
redis-5.0.6/deps/lua/src/lvm.h
redis-5.0.6/deps/lua/src/lzio.c
redis-5.0.6/deps/lua/src/lzio.h
redis-5.0.6/deps/lua/src/print.c
redis-5.0.6/deps/lua/src/strbuf.c
redis-5.0.6/deps/lua/src/strbuf.h
redis-5.0.6/deps/lua/test/
redis-5.0.6/deps/lua/test/README
redis-5.0.6/deps/lua/test/bisect.lua
redis-5.0.6/deps/lua/test/cf.lua
redis-5.0.6/deps/lua/test/echo.lua
redis-5.0.6/deps/lua/test/env.lua
redis-5.0.6/deps/lua/test/factorial.lua
redis-5.0.6/deps/lua/test/fib.lua
redis-5.0.6/deps/lua/test/fibfor.lua
redis-5.0.6/deps/lua/test/globals.lua
redis-5.0.6/deps/lua/test/hello.lua
redis-5.0.6/deps/lua/test/life.lua
redis-5.0.6/deps/lua/test/luac.lua
redis-5.0.6/deps/lua/test/printf.lua
redis-5.0.6/deps/lua/test/readonly.lua
redis-5.0.6/deps/lua/test/sieve.lua
redis-5.0.6/deps/lua/test/sort.lua
redis-5.0.6/deps/lua/test/table.lua
redis-5.0.6/deps/lua/test/trace-calls.lua
redis-5.0.6/deps/lua/test/trace-globals.lua
redis-5.0.6/deps/lua/test/xd.lua
redis-5.0.6/deps/update-jemalloc.sh
redis-5.0.6/redis.conf
redis-5.0.6/runtest
redis-5.0.6/runtest-cluster
redis-5.0.6/runtest-moduleapi
redis-5.0.6/runtest-sentinel
redis-5.0.6/sentinel.conf
redis-5.0.6/src/
redis-5.0.6/src/.gitignore
redis-5.0.6/src/Makefile
redis-5.0.6/src/adlist.c
redis-5.0.6/src/adlist.h
redis-5.0.6/src/ae.c
redis-5.0.6/src/ae.h
redis-5.0.6/src/ae_epoll.c
redis-5.0.6/src/ae_evport.c
redis-5.0.6/src/ae_kqueue.c
redis-5.0.6/src/ae_select.c
redis-5.0.6/src/anet.c
redis-5.0.6/src/anet.h
redis-5.0.6/src/aof.c
redis-5.0.6/src/asciilogo.h
redis-5.0.6/src/atomicvar.h
redis-5.0.6/src/bio.c
redis-5.0.6/src/bio.h
redis-5.0.6/src/bitops.c
redis-5.0.6/src/blocked.c
redis-5.0.6/src/childinfo.c
redis-5.0.6/src/cluster.c
redis-5.0.6/src/cluster.h
redis-5.0.6/src/config.c
redis-5.0.6/src/config.h
redis-5.0.6/src/crc16.c
redis-5.0.6/src/crc64.c
redis-5.0.6/src/crc64.h
redis-5.0.6/src/db.c
redis-5.0.6/src/debug.c
redis-5.0.6/src/debugmacro.h
redis-5.0.6/src/defrag.c
redis-5.0.6/src/dict.c
redis-5.0.6/src/dict.h
redis-5.0.6/src/endianconv.c
redis-5.0.6/src/endianconv.h
redis-5.0.6/src/evict.c
redis-5.0.6/src/expire.c
redis-5.0.6/src/fmacros.h
redis-5.0.6/src/geo.c
redis-5.0.6/src/geo.h
redis-5.0.6/src/geohash.c
redis-5.0.6/src/geohash.h
redis-5.0.6/src/geohash_helper.c
redis-5.0.6/src/geohash_helper.h
redis-5.0.6/src/help.h
redis-5.0.6/src/hyperloglog.c
redis-5.0.6/src/intset.c
redis-5.0.6/src/intset.h
redis-5.0.6/src/latency.c
redis-5.0.6/src/latency.h
redis-5.0.6/src/lazyfree.c
redis-5.0.6/src/listpack.c
redis-5.0.6/src/listpack.h
redis-5.0.6/src/listpack_malloc.h
redis-5.0.6/src/localtime.c
redis-5.0.6/src/lolwut.c
redis-5.0.6/src/lolwut5.c
redis-5.0.6/src/lzf.h
redis-5.0.6/src/lzfP.h
redis-5.0.6/src/lzf_c.c
redis-5.0.6/src/lzf_d.c
redis-5.0.6/src/memtest.c
redis-5.0.6/src/mkreleasehdr.sh
redis-5.0.6/src/module.c
redis-5.0.6/src/modules/
redis-5.0.6/src/modules/.gitignore
redis-5.0.6/src/modules/Makefile
redis-5.0.6/src/modules/gendoc.rb
redis-5.0.6/src/modules/helloblock.c
redis-5.0.6/src/modules/hellocluster.c
redis-5.0.6/src/modules/hellodict.c
redis-5.0.6/src/modules/hellotimer.c
redis-5.0.6/src/modules/hellotype.c
redis-5.0.6/src/modules/helloworld.c
redis-5.0.6/src/modules/testmodule.c
redis-5.0.6/src/multi.c
redis-5.0.6/src/networking.c
redis-5.0.6/src/notify.c
redis-5.0.6/src/object.c
redis-5.0.6/src/pqsort.c
redis-5.0.6/src/pqsort.h
redis-5.0.6/src/pubsub.c
redis-5.0.6/src/quicklist.c
redis-5.0.6/src/quicklist.h
redis-5.0.6/src/rand.c
redis-5.0.6/src/rand.h
redis-5.0.6/src/rax.c
redis-5.0.6/src/rax.h
redis-5.0.6/src/rax_malloc.h
redis-5.0.6/src/rdb.c
redis-5.0.6/src/rdb.h
redis-5.0.6/src/redis-benchmark.c
redis-5.0.6/src/redis-check-aof.c
redis-5.0.6/src/redis-check-rdb.c
redis-5.0.6/src/redis-cli.c
redis-5.0.6/src/redis-trib.rb
redis-5.0.6/src/redisassert.h
redis-5.0.6/src/redismodule.h
redis-5.0.6/src/release.c
redis-5.0.6/src/replication.c
redis-5.0.6/src/rio.c
redis-5.0.6/src/rio.h
redis-5.0.6/src/scripting.c
redis-5.0.6/src/sds.c
redis-5.0.6/src/sds.h
redis-5.0.6/src/sdsalloc.h
redis-5.0.6/src/sentinel.c
redis-5.0.6/src/server.c
redis-5.0.6/src/server.h
redis-5.0.6/src/setproctitle.c
redis-5.0.6/src/sha1.c
redis-5.0.6/src/sha1.h
redis-5.0.6/src/siphash.c
redis-5.0.6/src/slowlog.c
redis-5.0.6/src/slowlog.h
redis-5.0.6/src/solarisfixes.h
redis-5.0.6/src/sort.c
redis-5.0.6/src/sparkline.c
redis-5.0.6/src/sparkline.h
redis-5.0.6/src/stream.h
redis-5.0.6/src/syncio.c
redis-5.0.6/src/t_hash.c
redis-5.0.6/src/t_list.c
redis-5.0.6/src/t_set.c
redis-5.0.6/src/t_stream.c
redis-5.0.6/src/t_string.c
redis-5.0.6/src/t_zset.c
redis-5.0.6/src/testhelp.h
redis-5.0.6/src/util.c
redis-5.0.6/src/util.h
redis-5.0.6/src/valgrind.sup
redis-5.0.6/src/version.h
redis-5.0.6/src/ziplist.c
redis-5.0.6/src/ziplist.h
redis-5.0.6/src/zipmap.c
redis-5.0.6/src/zipmap.h
redis-5.0.6/src/zmalloc.c
redis-5.0.6/src/zmalloc.h
redis-5.0.6/tests/
redis-5.0.6/tests/assets/
redis-5.0.6/tests/assets/default.conf
redis-5.0.6/tests/assets/encodings.rdb
redis-5.0.6/tests/assets/hash-zipmap.rdb
redis-5.0.6/tests/cluster/
redis-5.0.6/tests/cluster/cluster.tcl
redis-5.0.6/tests/cluster/run.tcl
redis-5.0.6/tests/cluster/tests/
redis-5.0.6/tests/cluster/tests/00-base.tcl
redis-5.0.6/tests/cluster/tests/01-faildet.tcl
redis-5.0.6/tests/cluster/tests/02-failover.tcl
redis-5.0.6/tests/cluster/tests/03-failover-loop.tcl
redis-5.0.6/tests/cluster/tests/04-resharding.tcl
redis-5.0.6/tests/cluster/tests/05-slave-selection.tcl
redis-5.0.6/tests/cluster/tests/06-slave-stop-cond.tcl
redis-5.0.6/tests/cluster/tests/07-replica-migration.tcl
redis-5.0.6/tests/cluster/tests/08-update-msg.tcl
redis-5.0.6/tests/cluster/tests/09-pubsub.tcl
redis-5.0.6/tests/cluster/tests/10-manual-failover.tcl
redis-5.0.6/tests/cluster/tests/11-manual-takeover.tcl
redis-5.0.6/tests/cluster/tests/12-replica-migration-2.tcl
redis-5.0.6/tests/cluster/tests/13-no-failover-option.tcl
redis-5.0.6/tests/cluster/tests/helpers/
redis-5.0.6/tests/cluster/tests/helpers/onlydots.tcl
redis-5.0.6/tests/cluster/tests/includes/
redis-5.0.6/tests/cluster/tests/includes/init-tests.tcl
redis-5.0.6/tests/cluster/tmp/
redis-5.0.6/tests/cluster/tmp/.gitignore
redis-5.0.6/tests/helpers/
redis-5.0.6/tests/helpers/bg_block_op.tcl
redis-5.0.6/tests/helpers/bg_complex_data.tcl
redis-5.0.6/tests/helpers/gen_write_load.tcl
redis-5.0.6/tests/instances.tcl
redis-5.0.6/tests/integration/
redis-5.0.6/tests/integration/aof-race.tcl
redis-5.0.6/tests/integration/aof.tcl
redis-5.0.6/tests/integration/block-repl.tcl
redis-5.0.6/tests/integration/convert-zipmap-hash-on-load.tcl
redis-5.0.6/tests/integration/logging.tcl
redis-5.0.6/tests/integration/psync2-reg.tcl
redis-5.0.6/tests/integration/psync2.tcl
redis-5.0.6/tests/integration/rdb.tcl
redis-5.0.6/tests/integration/redis-cli.tcl
redis-5.0.6/tests/integration/replication-2.tcl
redis-5.0.6/tests/integration/replication-3.tcl
redis-5.0.6/tests/integration/replication-4.tcl
redis-5.0.6/tests/integration/replication-psync.tcl
redis-5.0.6/tests/integration/replication.tcl
redis-5.0.6/tests/modules/
redis-5.0.6/tests/modules/Makefile
redis-5.0.6/tests/modules/commandfilter.c
redis-5.0.6/tests/modules/testrdb.c
redis-5.0.6/tests/sentinel/
redis-5.0.6/tests/sentinel/run.tcl
redis-5.0.6/tests/sentinel/tests/
redis-5.0.6/tests/sentinel/tests/00-base.tcl
redis-5.0.6/tests/sentinel/tests/01-conf-update.tcl
redis-5.0.6/tests/sentinel/tests/02-slaves-reconf.tcl
redis-5.0.6/tests/sentinel/tests/03-runtime-reconf.tcl
redis-5.0.6/tests/sentinel/tests/04-slave-selection.tcl
redis-5.0.6/tests/sentinel/tests/05-manual.tcl
redis-5.0.6/tests/sentinel/tests/06-ckquorum.tcl
redis-5.0.6/tests/sentinel/tests/07-down-conditions.tcl
redis-5.0.6/tests/sentinel/tests/includes/
redis-5.0.6/tests/sentinel/tests/includes/init-tests.tcl
redis-5.0.6/tests/sentinel/tmp/
redis-5.0.6/tests/sentinel/tmp/.gitignore
redis-5.0.6/tests/support/
redis-5.0.6/tests/support/cluster.tcl
redis-5.0.6/tests/support/redis.tcl
redis-5.0.6/tests/support/server.tcl
redis-5.0.6/tests/support/test.tcl
redis-5.0.6/tests/support/tmpfile.tcl
redis-5.0.6/tests/support/util.tcl
redis-5.0.6/tests/test_helper.tcl
redis-5.0.6/tests/tmp/
redis-5.0.6/tests/tmp/.gitignore
redis-5.0.6/tests/unit/
redis-5.0.6/tests/unit/aofrw.tcl
redis-5.0.6/tests/unit/auth.tcl
redis-5.0.6/tests/unit/bitfield.tcl
redis-5.0.6/tests/unit/bitops.tcl
redis-5.0.6/tests/unit/dump.tcl
redis-5.0.6/tests/unit/expire.tcl
redis-5.0.6/tests/unit/geo.tcl
redis-5.0.6/tests/unit/hyperloglog.tcl
redis-5.0.6/tests/unit/introspection-2.tcl
redis-5.0.6/tests/unit/introspection.tcl
redis-5.0.6/tests/unit/keyspace.tcl
redis-5.0.6/tests/unit/latency-monitor.tcl
redis-5.0.6/tests/unit/lazyfree.tcl
redis-5.0.6/tests/unit/limits.tcl
redis-5.0.6/tests/unit/maxmemory.tcl
redis-5.0.6/tests/unit/memefficiency.tcl
redis-5.0.6/tests/unit/moduleapi/
redis-5.0.6/tests/unit/moduleapi/commandfilter.tcl
redis-5.0.6/tests/unit/moduleapi/testrdb.tcl
redis-5.0.6/tests/unit/multi.tcl
redis-5.0.6/tests/unit/obuf-limits.tcl
redis-5.0.6/tests/unit/other.tcl
redis-5.0.6/tests/unit/pendingquerybuf.tcl
redis-5.0.6/tests/unit/printver.tcl
redis-5.0.6/tests/unit/protocol.tcl
redis-5.0.6/tests/unit/pubsub.tcl
redis-5.0.6/tests/unit/quit.tcl
redis-5.0.6/tests/unit/scan.tcl
redis-5.0.6/tests/unit/scripting.tcl
redis-5.0.6/tests/unit/slowlog.tcl
redis-5.0.6/tests/unit/sort.tcl
redis-5.0.6/tests/unit/type/
redis-5.0.6/tests/unit/type/hash.tcl
redis-5.0.6/tests/unit/type/incr.tcl
redis-5.0.6/tests/unit/type/list-2.tcl
redis-5.0.6/tests/unit/type/list-3.tcl
redis-5.0.6/tests/unit/type/list-common.tcl
redis-5.0.6/tests/unit/type/list.tcl
redis-5.0.6/tests/unit/type/set.tcl
redis-5.0.6/tests/unit/type/stream-cgroups.tcl
redis-5.0.6/tests/unit/type/stream.tcl
redis-5.0.6/tests/unit/type/string.tcl
redis-5.0.6/tests/unit/type/zset.tcl
redis-5.0.6/tests/unit/wait.tcl
redis-5.0.6/utils/
redis-5.0.6/utils/build-static-symbols.tcl
redis-5.0.6/utils/cluster_fail_time.tcl
redis-5.0.6/utils/corrupt_rdb.c
redis-5.0.6/utils/create-cluster/
redis-5.0.6/utils/create-cluster/.gitignore
redis-5.0.6/utils/create-cluster/README
redis-5.0.6/utils/create-cluster/create-cluster
redis-5.0.6/utils/generate-command-help.rb
redis-5.0.6/utils/graphs/
redis-5.0.6/utils/graphs/commits-over-time/
redis-5.0.6/utils/graphs/commits-over-time/README.md
redis-5.0.6/utils/graphs/commits-over-time/genhtml.tcl
redis-5.0.6/utils/hashtable/
redis-5.0.6/utils/hashtable/README
redis-5.0.6/utils/hashtable/rehashing.c
redis-5.0.6/utils/hyperloglog/
redis-5.0.6/utils/hyperloglog/.gitignore
redis-5.0.6/utils/hyperloglog/hll-err.rb
redis-5.0.6/utils/hyperloglog/hll-gnuplot-graph.rb
redis-5.0.6/utils/install_server.sh
redis-5.0.6/utils/lru/
redis-5.0.6/utils/lru/README
redis-5.0.6/utils/lru/lfu-simulation.c
redis-5.0.6/utils/lru/test-lru.rb
redis-5.0.6/utils/redis-copy.rb
redis-5.0.6/utils/redis-sha1.rb
redis-5.0.6/utils/redis_init_script
redis-5.0.6/utils/redis_init_script.tpl
redis-5.0.6/utils/releasetools/
redis-5.0.6/utils/releasetools/01_create_tarball.sh
redis-5.0.6/utils/releasetools/02_upload_tarball.sh
redis-5.0.6/utils/releasetools/03_test_release.sh
redis-5.0.6/utils/releasetools/04_release_hash.sh
redis-5.0.6/utils/releasetools/changelog.tcl
redis-5.0.6/utils/speed-regression.tcl
redis-5.0.6/utils/whatisdoing.sh
[root@wusc001 install]# cd ../redis/redis-5.0.6/            # 解压后多了一层文件夹redis-5.0.6，去掉它
[root@wusc001 redis-5.0.6]# mv * ../
[root@wusc001 redis-5.0.6]# cd ..
[root@wusc001 redis]# rm -rf redis-5.0.6
[root@wusc001 redis]# ll                                    # 解压后的文件目录结构
total 272
-rw-rw-r--  1 root root 110643 Sep 25 18:40 00-RELEASENOTES
-rw-rw-r--  1 root root     53 Sep 25 18:40 BUGS
-rw-rw-r--  1 root root   2381 Sep 25 18:40 CONTRIBUTING
-rw-rw-r--  1 root root   1487 Sep 25 18:40 COPYING
drwxrwxr-x  6 root root   4096 Sep 25 18:40 deps
-rw-rw-r--  1 root root     11 Sep 25 18:40 INSTALL
-rw-rw-r--  1 root root    151 Sep 25 18:40 Makefile
-rw-rw-r--  1 root root   6888 Sep 25 18:40 MANIFESTO
-rw-rw-r--  1 root root  20555 Sep 25 18:40 README.md
-rw-rw-r--  1 root root  61797 Sep 25 18:40 redis.conf
-rwxrwxr-x  1 root root    275 Sep 25 18:40 runtest
-rwxrwxr-x  1 root root    280 Sep 25 18:40 runtest-cluster
-rwxrwxr-x  1 root root    373 Sep 25 18:40 runtest-moduleapi
-rwxrwxr-x  1 root root    281 Sep 25 18:40 runtest-sentinel
-rw-rw-r--  1 root root   9710 Sep 25 18:40 sentinel.conf
drwxrwxr-x  3 root root   4096 Sep 25 18:40 src
drwxrwxr-x 11 root root   4096 Sep 25 18:40 tests
drwxrwxr-x  8 root root   4096 Sep 25 18:40 utils
```

## 3. 编译
接下来就是编译了，通过make命令，如果编译的时候报gcc命令找不到的话，可以通过下面的命令安装gcc命令，gcc是c的编译命令
```bash
[root@wusc001 redis]# yum install gcc-c++
Loaded plugins: fastestmirror
Loading mirror speeds from cached hostfile
Package gcc-c++-4.8.5-39.el7.x86_64 already installed and latest version
Nothing to do
```

下面就通过make来编译，make是自动编译，会根据Makefile中描述的内容来进行编译。
```bash
[root@wusc001 redis]# make
cd src && make all
make[1]: Entering directory `/alidata/redis/src'
    CC Makefile.dep
make[1]: Leaving directory `/alidata/redis/src'
make[1]: Entering directory `/alidata/redis/src'
rm -rf redis-server redis-sentinel redis-cli redis-benchmark redis-check-rdb redis-check-aof *.o *.gcda *.gcno *.gcov redis.info lcov-html Makefile.dep dict-benchmark
(cd ../deps && make distclean)
make[2]: Entering directory `/alidata/redis/deps'
(cd hiredis && make clean) > /dev/null || true
(cd linenoise && make clean) > /dev/null || true
(cd lua && make clean) > /dev/null || true
(cd jemalloc && [ -f Makefile ] && make distclean) > /dev/null || true
(rm -f .make-*)
make[2]: Leaving directory `/alidata/redis/deps'
(rm -f .make-*)
echo STD=-std=c99 -pedantic -DREDIS_STATIC='' >> .make-settings
echo WARN=-Wall -W -Wno-missing-field-initializers >> .make-settings
echo OPT=-O2 >> .make-settings
echo MALLOC=jemalloc >> .make-settings
echo CFLAGS= >> .make-settings
echo LDFLAGS= >> .make-settings
echo REDIS_CFLAGS= >> .make-settings
echo REDIS_LDFLAGS= >> .make-settings
echo PREV_FINAL_CFLAGS=-std=c99 -pedantic -DREDIS_STATIC='' -Wall -W -Wno-missing-field-initializers -O2 -g -ggdb   -I../deps/hiredis -I../deps/linenoise -I../deps/lua/src -DUSE_JEMALLOC -I../deps/jemalloc/include >> .make-settings
echo PREV_FINAL_LDFLAGS=  -g -ggdb -rdynamic >> .make-settings
(cd ../deps && make hiredis linenoise lua jemalloc)
make[2]: Entering directory `/alidata/redis/deps'
(cd hiredis && make clean) > /dev/null || true
(cd linenoise && make clean) > /dev/null || true
(cd lua && make clean) > /dev/null || true
(cd jemalloc && [ -f Makefile ] && make distclean) > /dev/null || true
(rm -f .make-*)
(echo "" > .make-cflags)
(echo "" > .make-ldflags)
MAKE hiredis
cd hiredis && make static
make[3]: Entering directory `/alidata/redis/deps/hiredis'
cc -std=c99 -pedantic -c -O3 -fPIC  -Wall -W -Wstrict-prototypes -Wwrite-strings -g -ggdb  net.c
cc -std=c99 -pedantic -c -O3 -fPIC  -Wall -W -Wstrict-prototypes -Wwrite-strings -g -ggdb  hiredis.c
cc -std=c99 -pedantic -c -O3 -fPIC  -Wall -W -Wstrict-prototypes -Wwrite-strings -g -ggdb  sds.c
cc -std=c99 -pedantic -c -O3 -fPIC  -Wall -W -Wstrict-prototypes -Wwrite-strings -g -ggdb  async.c
cc -std=c99 -pedantic -c -O3 -fPIC  -Wall -W -Wstrict-prototypes -Wwrite-strings -g -ggdb  read.c
ar rcs libhiredis.a net.o hiredis.o sds.o async.o read.o
make[3]: Leaving directory `/alidata/redis/deps/hiredis'
MAKE linenoise
cd linenoise && make
make[3]: Entering directory `/alidata/redis/deps/linenoise'
cc  -Wall -Os -g  -c linenoise.c
make[3]: Leaving directory `/alidata/redis/deps/linenoise'
MAKE lua
cd lua/src && make all CFLAGS="-O2 -Wall -DLUA_ANSI -DENABLE_CJSON_GLOBAL -DREDIS_STATIC='' " MYLDFLAGS="" AR="ar rcu"
make[3]: Entering directory `/alidata/redis/deps/lua/src'
cc -O2 -Wall -DLUA_ANSI -DENABLE_CJSON_GLOBAL -DREDIS_STATIC=''    -c -o lapi.o lapi.c
cc -O2 -Wall -DLUA_ANSI -DENABLE_CJSON_GLOBAL -DREDIS_STATIC=''    -c -o lcode.o lcode.c
cc -O2 -Wall -DLUA_ANSI -DENABLE_CJSON_GLOBAL -DREDIS_STATIC=''    -c -o ldebug.o ldebug.c
cc -O2 -Wall -DLUA_ANSI -DENABLE_CJSON_GLOBAL -DREDIS_STATIC=''    -c -o ldo.o ldo.c
ldo.c: In function ‘f_parser’:
ldo.c:496:7: warning: unused variable ‘c’ [-Wunused-variable]
   int c = luaZ_lookahead(p->z);
       ^
cc -O2 -Wall -DLUA_ANSI -DENABLE_CJSON_GLOBAL -DREDIS_STATIC=''    -c -o ldump.o ldump.c
cc -O2 -Wall -DLUA_ANSI -DENABLE_CJSON_GLOBAL -DREDIS_STATIC=''    -c -o lfunc.o lfunc.c
cc -O2 -Wall -DLUA_ANSI -DENABLE_CJSON_GLOBAL -DREDIS_STATIC=''    -c -o lgc.o lgc.c
cc -O2 -Wall -DLUA_ANSI -DENABLE_CJSON_GLOBAL -DREDIS_STATIC=''    -c -o llex.o llex.c
cc -O2 -Wall -DLUA_ANSI -DENABLE_CJSON_GLOBAL -DREDIS_STATIC=''    -c -o lmem.o lmem.c
cc -O2 -Wall -DLUA_ANSI -DENABLE_CJSON_GLOBAL -DREDIS_STATIC=''    -c -o lobject.o lobject.c
cc -O2 -Wall -DLUA_ANSI -DENABLE_CJSON_GLOBAL -DREDIS_STATIC=''    -c -o lopcodes.o lopcodes.c
cc -O2 -Wall -DLUA_ANSI -DENABLE_CJSON_GLOBAL -DREDIS_STATIC=''    -c -o lparser.o lparser.c
cc -O2 -Wall -DLUA_ANSI -DENABLE_CJSON_GLOBAL -DREDIS_STATIC=''    -c -o lstate.o lstate.c
cc -O2 -Wall -DLUA_ANSI -DENABLE_CJSON_GLOBAL -DREDIS_STATIC=''    -c -o lstring.o lstring.c
cc -O2 -Wall -DLUA_ANSI -DENABLE_CJSON_GLOBAL -DREDIS_STATIC=''    -c -o ltable.o ltable.c
cc -O2 -Wall -DLUA_ANSI -DENABLE_CJSON_GLOBAL -DREDIS_STATIC=''    -c -o ltm.o ltm.c
cc -O2 -Wall -DLUA_ANSI -DENABLE_CJSON_GLOBAL -DREDIS_STATIC=''    -c -o lundump.o lundump.c
cc -O2 -Wall -DLUA_ANSI -DENABLE_CJSON_GLOBAL -DREDIS_STATIC=''    -c -o lvm.o lvm.c
cc -O2 -Wall -DLUA_ANSI -DENABLE_CJSON_GLOBAL -DREDIS_STATIC=''    -c -o lzio.o lzio.c
cc -O2 -Wall -DLUA_ANSI -DENABLE_CJSON_GLOBAL -DREDIS_STATIC=''    -c -o strbuf.o strbuf.c
cc -O2 -Wall -DLUA_ANSI -DENABLE_CJSON_GLOBAL -DREDIS_STATIC=''    -c -o fpconv.o fpconv.c
cc -O2 -Wall -DLUA_ANSI -DENABLE_CJSON_GLOBAL -DREDIS_STATIC=''    -c -o lauxlib.o lauxlib.c
cc -O2 -Wall -DLUA_ANSI -DENABLE_CJSON_GLOBAL -DREDIS_STATIC=''    -c -o lbaselib.o lbaselib.c
cc -O2 -Wall -DLUA_ANSI -DENABLE_CJSON_GLOBAL -DREDIS_STATIC=''    -c -o ldblib.o ldblib.c
cc -O2 -Wall -DLUA_ANSI -DENABLE_CJSON_GLOBAL -DREDIS_STATIC=''    -c -o liolib.o liolib.c
cc -O2 -Wall -DLUA_ANSI -DENABLE_CJSON_GLOBAL -DREDIS_STATIC=''    -c -o lmathlib.o lmathlib.c
cc -O2 -Wall -DLUA_ANSI -DENABLE_CJSON_GLOBAL -DREDIS_STATIC=''    -c -o loslib.o loslib.c
cc -O2 -Wall -DLUA_ANSI -DENABLE_CJSON_GLOBAL -DREDIS_STATIC=''    -c -o ltablib.o ltablib.c
cc -O2 -Wall -DLUA_ANSI -DENABLE_CJSON_GLOBAL -DREDIS_STATIC=''    -c -o lstrlib.o lstrlib.c
cc -O2 -Wall -DLUA_ANSI -DENABLE_CJSON_GLOBAL -DREDIS_STATIC=''    -c -o loadlib.o loadlib.c
cc -O2 -Wall -DLUA_ANSI -DENABLE_CJSON_GLOBAL -DREDIS_STATIC=''    -c -o linit.o linit.c
cc -O2 -Wall -DLUA_ANSI -DENABLE_CJSON_GLOBAL -DREDIS_STATIC=''    -c -o lua_cjson.o lua_cjson.c
cc -O2 -Wall -DLUA_ANSI -DENABLE_CJSON_GLOBAL -DREDIS_STATIC=''    -c -o lua_struct.o lua_struct.c
cc -O2 -Wall -DLUA_ANSI -DENABLE_CJSON_GLOBAL -DREDIS_STATIC=''    -c -o lua_cmsgpack.o lua_cmsgpack.c
cc -O2 -Wall -DLUA_ANSI -DENABLE_CJSON_GLOBAL -DREDIS_STATIC=''    -c -o lua_bit.o lua_bit.c
ar rcu liblua.a lapi.o lcode.o ldebug.o ldo.o ldump.o lfunc.o lgc.o llex.o lmem.o lobject.o lopcodes.o lparser.o lstate.o lstring.o ltable.o ltm.o lundump.o lvm.o lzio.o strbuf.o fpconv.o lauxlib.o lbaselib.o ldblib.o liolib.o lmathlib.o loslib.o ltablib.o lstrlib.o loadlib.o linit.o lua_cjson.o lua_struct.o lua_cmsgpack.o lua_bit.o	# DLL needs all object files
ranlib liblua.a
cc -O2 -Wall -DLUA_ANSI -DENABLE_CJSON_GLOBAL -DREDIS_STATIC=''    -c -o lua.o lua.c
cc -o lua  lua.o liblua.a -lm 
liblua.a(loslib.o): In function `os_tmpname':
loslib.c:(.text+0x28c): warning: the use of `tmpnam' is dangerous, better use `mkstemp'
cc -O2 -Wall -DLUA_ANSI -DENABLE_CJSON_GLOBAL -DREDIS_STATIC=''    -c -o luac.o luac.c
cc -O2 -Wall -DLUA_ANSI -DENABLE_CJSON_GLOBAL -DREDIS_STATIC=''    -c -o print.o print.c
cc -o luac  luac.o print.o liblua.a -lm 
make[3]: Leaving directory `/alidata/redis/deps/lua/src'
MAKE jemalloc
cd jemalloc && ./configure --with-version=5.1.0-0-g0 --with-lg-quantum=3 --with-jemalloc-prefix=je_ --enable-cc-silence CFLAGS="-std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops " LDFLAGS=""
configure: WARNING: unrecognized options: --enable-cc-silence
checking for xsltproc... false
checking for gcc... gcc
checking whether the C compiler works... yes
checking for C compiler default output file name... a.out
checking for suffix of executables... 
checking whether we are cross compiling... no
checking for suffix of object files... o
checking whether we are using the GNU C compiler... yes
checking whether gcc accepts -g... yes
checking for gcc option to accept ISO C89... none needed
checking whether compiler is cray... no
checking whether compiler supports -std=gnu11... yes
checking whether compiler supports -Wall... yes
checking whether compiler supports -Wshorten-64-to-32... no
checking whether compiler supports -Wsign-compare... yes
checking whether compiler supports -Wundef... yes
checking whether compiler supports -Wno-format-zero-length... yes
checking whether compiler supports -pipe... yes
checking whether compiler supports -g3... yes
checking how to run the C preprocessor... gcc -E
checking for g++... g++
checking whether we are using the GNU C++ compiler... yes
checking whether g++ accepts -g... yes
checking whether g++ supports C++14 features by default... no
checking whether g++ supports C++14 features with -std=c++14... no
checking whether g++ supports C++14 features with -std=c++0x... no
checking whether g++ supports C++14 features with +std=c++14... no
checking whether g++ supports C++14 features with -h std=c++14... no
configure: No compiler with C++14 support was found
checking for grep that handles long lines and -e... /usr/bin/grep
checking for egrep... /usr/bin/grep -E
checking for ANSI C header files... yes
checking for sys/types.h... yes
checking for sys/stat.h... yes
checking for stdlib.h... yes
checking for string.h... yes
checking for memory.h... yes
checking for strings.h... yes
checking for inttypes.h... yes
checking for stdint.h... yes
checking for unistd.h... yes
checking whether byte ordering is bigendian... no
checking size of void *... 8
checking size of int... 4
checking size of long... 8
checking size of long long... 8
checking size of intmax_t... 8
checking build system type... x86_64-pc-linux-gnu
checking host system type... x86_64-pc-linux-gnu
checking whether pause instruction is compilable... yes
checking number of significant virtual address bits... 48
checking for ar... ar
checking for nm... nm
checking for gawk... gawk
checking malloc.h usability... yes
checking malloc.h presence... yes
checking for malloc.h... yes
checking whether malloc_usable_size definition can use const argument... no
checking for library containing log... -lm
checking whether __attribute__ syntax is compilable... yes
checking whether compiler supports -fvisibility=hidden... yes
checking whether compiler supports -fvisibility=hidden... yes
checking whether compiler supports -Werror... yes
checking whether compiler supports -herror_on_warning... no
checking whether tls_model attribute is compilable... yes
checking whether compiler supports -Werror... yes
checking whether compiler supports -herror_on_warning... no
checking whether alloc_size attribute is compilable... yes
checking whether compiler supports -Werror... yes
checking whether compiler supports -herror_on_warning... no
checking whether format(gnu_printf, ...) attribute is compilable... yes
checking whether compiler supports -Werror... yes
checking whether compiler supports -herror_on_warning... no
checking whether format(printf, ...) attribute is compilable... yes
checking for a BSD-compatible install... /usr/bin/install -c
checking for ranlib... ranlib
checking for ld... /usr/bin/ld
checking for autoconf... /usr/bin/autoconf
checking for memalign... yes
checking for valloc... yes
checking whether compiler supports -O3... yes
checking whether compiler supports -O3... yes
checking whether compiler supports -funroll-loops... yes
checking configured backtracing method... N/A
checking for sbrk... yes
checking whether utrace(2) is compilable... no
checking whether a program using __builtin_unreachable is compilable... yes
checking whether a program using __builtin_ffsl is compilable... yes
checking LG_PAGE... 12
checking pthread.h usability... yes
checking pthread.h presence... yes
checking for pthread.h... yes
checking for pthread_create in -lpthread... yes
checking dlfcn.h usability... yes
checking dlfcn.h presence... yes
checking for dlfcn.h... yes
checking for dlsym... no
checking for dlsym in -ldl... yes
checking whether pthread_atfork(3) is compilable... yes
checking whether pthread_setname_np(3) is compilable... yes
checking for library containing clock_gettime... none required
checking whether clock_gettime(CLOCK_MONOTONIC_COARSE, ...) is compilable... yes
checking whether clock_gettime(CLOCK_MONOTONIC, ...) is compilable... yes
checking whether mach_absolute_time() is compilable... no
checking whether compiler supports -Werror... yes
checking whether syscall(2) is compilable... yes
checking for secure_getenv... yes
checking for sched_getcpu... yes
checking for sched_setaffinity... yes
checking for issetugid... no
checking for _malloc_thread_cleanup... no
checking for _pthread_mutex_init_calloc_cb... no
checking for TLS... yes
checking whether C11 atomics is compilable... no
checking whether GCC __atomic atomics is compilable... yes
checking whether GCC __sync atomics is compilable... yes
checking whether Darwin OSAtomic*() is compilable... no
checking whether madvise(2) is compilable... yes
checking whether madvise(..., MADV_FREE) is compilable... no
checking whether madvise(..., MADV_DONTNEED) is compilable... yes
checking whether madvise(..., MADV_DO[NT]DUMP) is compilable... yes
checking whether madvise(..., MADV_[NO]HUGEPAGE) is compilable... yes
checking whether to force 32-bit __sync_{add,sub}_and_fetch()... no
checking whether to force 64-bit __sync_{add,sub}_and_fetch()... no
checking for __builtin_clz... yes
checking whether Darwin os_unfair_lock_*() is compilable... no
checking whether Darwin OSSpin*() is compilable... no
checking whether glibc malloc hook is compilable... yes
checking whether glibc memalign hook is compilable... yes
checking whether pthreads adaptive mutexes is compilable... yes
checking whether compiler supports -D_GNU_SOURCE... yes
checking whether compiler supports -Werror... yes
checking whether compiler supports -herror_on_warning... no
checking whether strerror_r returns char with gnu source is compilable... yes
checking for stdbool.h that conforms to C99... yes
checking for _Bool... yes
configure: creating ./config.status
config.status: creating Makefile
config.status: creating jemalloc.pc
config.status: creating doc/html.xsl
config.status: creating doc/manpages.xsl
config.status: creating doc/jemalloc.xml
config.status: creating include/jemalloc/jemalloc_macros.h
config.status: creating include/jemalloc/jemalloc_protos.h
config.status: creating include/jemalloc/jemalloc_typedefs.h
config.status: creating include/jemalloc/internal/jemalloc_preamble.h
config.status: creating test/test.sh
config.status: creating test/include/test/jemalloc_test.h
config.status: creating config.stamp
config.status: creating bin/jemalloc-config
config.status: creating bin/jemalloc.sh
config.status: creating bin/jeprof
config.status: creating include/jemalloc/jemalloc_defs.h
config.status: creating include/jemalloc/internal/jemalloc_internal_defs.h
config.status: creating test/include/test/jemalloc_test_defs.h
config.status: executing include/jemalloc/internal/public_symbols.txt commands
config.status: executing include/jemalloc/internal/private_symbols.awk commands
config.status: executing include/jemalloc/internal/private_symbols_jet.awk commands
config.status: executing include/jemalloc/internal/public_namespace.h commands
config.status: executing include/jemalloc/internal/public_unnamespace.h commands
config.status: executing include/jemalloc/internal/size_classes.h commands
config.status: executing include/jemalloc/jemalloc_protos_jet.h commands
config.status: executing include/jemalloc/jemalloc_rename.h commands
config.status: executing include/jemalloc/jemalloc_mangle.h commands
config.status: executing include/jemalloc/jemalloc_mangle_jet.h commands
config.status: executing include/jemalloc/jemalloc.h commands
configure: WARNING: unrecognized options: --enable-cc-silence
===============================================================================
jemalloc version   : 5.1.0-0-g0
library revision   : 2

CONFIG             : --with-version=5.1.0-0-g0 --with-lg-quantum=3 --with-jemalloc-prefix=je_ --enable-cc-silence 'CFLAGS=-std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops ' LDFLAGS=
CC                 : gcc
CONFIGURE_CFLAGS   : -std=gnu11 -Wall -Wsign-compare -Wundef -Wno-format-zero-length -pipe -g3 -fvisibility=hidden -O3 -funroll-loops
SPECIFIED_CFLAGS   : -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops 
EXTRA_CFLAGS       : 
CPPFLAGS           : -D_GNU_SOURCE -D_REENTRANT
CXX                : g++
CONFIGURE_CXXFLAGS : -fvisibility=hidden -O3
SPECIFIED_CXXFLAGS : 
EXTRA_CXXFLAGS     : 
LDFLAGS            : 
EXTRA_LDFLAGS      : 
DSO_LDFLAGS        : -shared -Wl,-soname,$(@F)
LIBS               : -lm  -lpthread -ldl
RPATH_EXTRA        : 

XSLTPROC           : false
XSLROOT            : 

PREFIX             : /usr/local
BINDIR             : /usr/local/bin
DATADIR            : /usr/local/share
INCLUDEDIR         : /usr/local/include
LIBDIR             : /usr/local/lib
MANDIR             : /usr/local/share/man

srcroot            : 
abs_srcroot        : /alidata/redis/deps/jemalloc/
objroot            : 
abs_objroot        : /alidata/redis/deps/jemalloc/

JEMALLOC_PREFIX    : je_
JEMALLOC_PRIVATE_NAMESPACE
                   : je_
install_suffix     : 
malloc_conf        : 
autogen            : 0
debug              : 0
stats              : 1
prof               : 0
prof-libunwind     : 0
prof-libgcc        : 0
prof-gcc           : 0
fill               : 1
utrace             : 0
xmalloc            : 0
log                : 0
lazy_lock          : 0
cache-oblivious    : 1
cxx                : 0
===============================================================================
cd jemalloc && make CFLAGS="-std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops " LDFLAGS="" lib/libjemalloc.a
make[3]: Entering directory `/alidata/redis/deps/jemalloc'
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -DJEMALLOC_NO_PRIVATE_NAMESPACE -o src/jemalloc.sym.o src/jemalloc.c
nm -a src/jemalloc.sym.o | gawk -f include/jemalloc/internal/private_symbols.awk > src/jemalloc.sym
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -DJEMALLOC_NO_PRIVATE_NAMESPACE -o src/arena.sym.o src/arena.c
nm -a src/arena.sym.o | gawk -f include/jemalloc/internal/private_symbols.awk > src/arena.sym
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -DJEMALLOC_NO_PRIVATE_NAMESPACE -o src/background_thread.sym.o src/background_thread.c
nm -a src/background_thread.sym.o | gawk -f include/jemalloc/internal/private_symbols.awk > src/background_thread.sym
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -DJEMALLOC_NO_PRIVATE_NAMESPACE -o src/base.sym.o src/base.c
nm -a src/base.sym.o | gawk -f include/jemalloc/internal/private_symbols.awk > src/base.sym
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -DJEMALLOC_NO_PRIVATE_NAMESPACE -o src/bin.sym.o src/bin.c
nm -a src/bin.sym.o | gawk -f include/jemalloc/internal/private_symbols.awk > src/bin.sym
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -DJEMALLOC_NO_PRIVATE_NAMESPACE -o src/bitmap.sym.o src/bitmap.c
nm -a src/bitmap.sym.o | gawk -f include/jemalloc/internal/private_symbols.awk > src/bitmap.sym
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -DJEMALLOC_NO_PRIVATE_NAMESPACE -o src/ckh.sym.o src/ckh.c
nm -a src/ckh.sym.o | gawk -f include/jemalloc/internal/private_symbols.awk > src/ckh.sym
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -DJEMALLOC_NO_PRIVATE_NAMESPACE -o src/ctl.sym.o src/ctl.c
nm -a src/ctl.sym.o | gawk -f include/jemalloc/internal/private_symbols.awk > src/ctl.sym
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -DJEMALLOC_NO_PRIVATE_NAMESPACE -o src/div.sym.o src/div.c
nm -a src/div.sym.o | gawk -f include/jemalloc/internal/private_symbols.awk > src/div.sym
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -DJEMALLOC_NO_PRIVATE_NAMESPACE -o src/extent.sym.o src/extent.c
nm -a src/extent.sym.o | gawk -f include/jemalloc/internal/private_symbols.awk > src/extent.sym
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -DJEMALLOC_NO_PRIVATE_NAMESPACE -o src/extent_dss.sym.o src/extent_dss.c
nm -a src/extent_dss.sym.o | gawk -f include/jemalloc/internal/private_symbols.awk > src/extent_dss.sym
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -DJEMALLOC_NO_PRIVATE_NAMESPACE -o src/extent_mmap.sym.o src/extent_mmap.c
nm -a src/extent_mmap.sym.o | gawk -f include/jemalloc/internal/private_symbols.awk > src/extent_mmap.sym
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -DJEMALLOC_NO_PRIVATE_NAMESPACE -o src/hash.sym.o src/hash.c
nm -a src/hash.sym.o | gawk -f include/jemalloc/internal/private_symbols.awk > src/hash.sym
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -DJEMALLOC_NO_PRIVATE_NAMESPACE -o src/hooks.sym.o src/hooks.c
nm -a src/hooks.sym.o | gawk -f include/jemalloc/internal/private_symbols.awk > src/hooks.sym
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -DJEMALLOC_NO_PRIVATE_NAMESPACE -o src/large.sym.o src/large.c
nm -a src/large.sym.o | gawk -f include/jemalloc/internal/private_symbols.awk > src/large.sym
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -DJEMALLOC_NO_PRIVATE_NAMESPACE -o src/log.sym.o src/log.c
nm -a src/log.sym.o | gawk -f include/jemalloc/internal/private_symbols.awk > src/log.sym
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -DJEMALLOC_NO_PRIVATE_NAMESPACE -o src/malloc_io.sym.o src/malloc_io.c
nm -a src/malloc_io.sym.o | gawk -f include/jemalloc/internal/private_symbols.awk > src/malloc_io.sym
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -DJEMALLOC_NO_PRIVATE_NAMESPACE -o src/mutex.sym.o src/mutex.c
nm -a src/mutex.sym.o | gawk -f include/jemalloc/internal/private_symbols.awk > src/mutex.sym
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -DJEMALLOC_NO_PRIVATE_NAMESPACE -o src/mutex_pool.sym.o src/mutex_pool.c
nm -a src/mutex_pool.sym.o | gawk -f include/jemalloc/internal/private_symbols.awk > src/mutex_pool.sym
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -DJEMALLOC_NO_PRIVATE_NAMESPACE -o src/nstime.sym.o src/nstime.c
nm -a src/nstime.sym.o | gawk -f include/jemalloc/internal/private_symbols.awk > src/nstime.sym
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -DJEMALLOC_NO_PRIVATE_NAMESPACE -o src/pages.sym.o src/pages.c
nm -a src/pages.sym.o | gawk -f include/jemalloc/internal/private_symbols.awk > src/pages.sym
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -DJEMALLOC_NO_PRIVATE_NAMESPACE -o src/prng.sym.o src/prng.c
nm -a src/prng.sym.o | gawk -f include/jemalloc/internal/private_symbols.awk > src/prng.sym
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -DJEMALLOC_NO_PRIVATE_NAMESPACE -o src/prof.sym.o src/prof.c
nm -a src/prof.sym.o | gawk -f include/jemalloc/internal/private_symbols.awk > src/prof.sym
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -DJEMALLOC_NO_PRIVATE_NAMESPACE -o src/rtree.sym.o src/rtree.c
nm -a src/rtree.sym.o | gawk -f include/jemalloc/internal/private_symbols.awk > src/rtree.sym
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -DJEMALLOC_NO_PRIVATE_NAMESPACE -o src/stats.sym.o src/stats.c
nm -a src/stats.sym.o | gawk -f include/jemalloc/internal/private_symbols.awk > src/stats.sym
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -DJEMALLOC_NO_PRIVATE_NAMESPACE -o src/sz.sym.o src/sz.c
nm -a src/sz.sym.o | gawk -f include/jemalloc/internal/private_symbols.awk > src/sz.sym
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -DJEMALLOC_NO_PRIVATE_NAMESPACE -o src/tcache.sym.o src/tcache.c
nm -a src/tcache.sym.o | gawk -f include/jemalloc/internal/private_symbols.awk > src/tcache.sym
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -DJEMALLOC_NO_PRIVATE_NAMESPACE -o src/ticker.sym.o src/ticker.c
nm -a src/ticker.sym.o | gawk -f include/jemalloc/internal/private_symbols.awk > src/ticker.sym
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -DJEMALLOC_NO_PRIVATE_NAMESPACE -o src/tsd.sym.o src/tsd.c
nm -a src/tsd.sym.o | gawk -f include/jemalloc/internal/private_symbols.awk > src/tsd.sym
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -DJEMALLOC_NO_PRIVATE_NAMESPACE -o src/witness.sym.o src/witness.c
nm -a src/witness.sym.o | gawk -f include/jemalloc/internal/private_symbols.awk > src/witness.sym
/bin/sh include/jemalloc/internal/private_namespace.sh src/jemalloc.sym src/arena.sym src/background_thread.sym src/base.sym src/bin.sym src/bitmap.sym src/ckh.sym src/ctl.sym src/div.sym src/extent.sym src/extent_dss.sym src/extent_mmap.sym src/hash.sym src/hooks.sym src/large.sym src/log.sym src/malloc_io.sym src/mutex.sym src/mutex_pool.sym src/nstime.sym src/pages.sym src/prng.sym src/prof.sym src/rtree.sym src/stats.sym src/sz.sym src/tcache.sym src/ticker.sym src/tsd.sym src/witness.sym > include/jemalloc/internal/private_namespace.gen.h
cp include/jemalloc/internal/private_namespace.gen.h include/jemalloc/internal/private_namespace.gen.h
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -o src/jemalloc.o src/jemalloc.c
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -o src/arena.o src/arena.c
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -o src/background_thread.o src/background_thread.c
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -o src/base.o src/base.c
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -o src/bin.o src/bin.c
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -o src/bitmap.o src/bitmap.c
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -o src/ckh.o src/ckh.c
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -o src/ctl.o src/ctl.c
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -o src/div.o src/div.c
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -o src/extent.o src/extent.c
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -o src/extent_dss.o src/extent_dss.c
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -o src/extent_mmap.o src/extent_mmap.c
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -o src/hash.o src/hash.c
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -o src/hooks.o src/hooks.c
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -o src/large.o src/large.c
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -o src/log.o src/log.c
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -o src/malloc_io.o src/malloc_io.c
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -o src/mutex.o src/mutex.c
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -o src/mutex_pool.o src/mutex_pool.c
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -o src/nstime.o src/nstime.c
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -o src/pages.o src/pages.c
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -o src/prng.o src/prng.c
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -o src/prof.o src/prof.c
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -o src/rtree.o src/rtree.c
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -o src/stats.o src/stats.c
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -o src/sz.o src/sz.c
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -o src/tcache.o src/tcache.c
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -o src/ticker.o src/ticker.c
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -o src/tsd.o src/tsd.c
gcc -std=gnu99 -Wall -pipe -g3 -O3 -funroll-loops  -c -D_GNU_SOURCE -D_REENTRANT -Iinclude -Iinclude -o src/witness.o src/witness.c
ar crus lib/libjemalloc.a src/jemalloc.o src/arena.o src/background_thread.o src/base.o src/bin.o src/bitmap.o src/ckh.o src/ctl.o src/div.o src/extent.o src/extent_dss.o src/extent_mmap.o src/hash.o src/hooks.o src/large.o src/log.o src/malloc_io.o src/mutex.o src/mutex_pool.o src/nstime.o src/pages.o src/prng.o src/prof.o src/rtree.o src/stats.o src/sz.o src/tcache.o src/ticker.o src/tsd.o src/witness.o
make[3]: Leaving directory `/alidata/redis/deps/jemalloc'
make[2]: Leaving directory `/alidata/redis/deps'
    CC adlist.o
    CC quicklist.o
    CC ae.o
    CC anet.o
    CC dict.o
    CC server.o
    CC sds.o
    CC zmalloc.o
    CC lzf_c.o
    CC lzf_d.o
    CC pqsort.o
    CC zipmap.o
    CC sha1.o
    CC ziplist.o
    CC release.o
    CC networking.o
    CC util.o
    CC object.o
    CC db.o
    CC replication.o
    CC rdb.o
    CC t_string.o
    CC t_list.o
    CC t_set.o
    CC t_zset.o
    CC t_hash.o
    CC config.o
    CC aof.o
    CC pubsub.o
    CC multi.o
    CC debug.o
    CC sort.o
    CC intset.o
    CC syncio.o
    CC cluster.o
    CC crc16.o
    CC endianconv.o
    CC slowlog.o
    CC scripting.o
    CC bio.o
    CC rio.o
    CC rand.o
    CC memtest.o
    CC crc64.o
    CC bitops.o
    CC sentinel.o
    CC notify.o
    CC setproctitle.o
    CC blocked.o
    CC hyperloglog.o
    CC latency.o
    CC sparkline.o
    CC redis-check-rdb.o
    CC redis-check-aof.o
    CC geo.o
    CC lazyfree.o
    CC module.o
    CC evict.o
    CC expire.o
    CC geohash.o
    CC geohash_helper.o
    CC childinfo.o
    CC defrag.o
    CC siphash.o
    CC rax.o
    CC t_stream.o
    CC listpack.o
    CC localtime.o
    CC lolwut.o
    CC lolwut5.o
    LINK redis-server
    INSTALL redis-sentinel
    CC redis-cli.o
    LINK redis-cli
    CC redis-benchmark.o
    LINK redis-benchmark
    INSTALL redis-check-rdb
    INSTALL redis-check-aof

Hint: It's a good idea to run 'make test' ;)

make[1]: Leaving directory `/alidata/redis/src'
[root@wusc001 redis]#
```
可以看到在src目录下生成了几个新的文件
```bash
[root@wusc001 redis]# ll -tr src
total 52380
-rw-rw-r-- 1 root root    4079 Sep 25 18:40 zmalloc.h
.
.
.
**-rwxr-xr-x 1 root root 8121896 Nov 15 18:16 redis-server**
**-rwxr-xr-x 1 root root 8121896 Nov 15 18:16 redis-sentinel**
-rw-r--r-- 1 root root  931560 Nov 15 18:16 redis-cli.o
**-rwxr-xr-x 1 root root 4807680 Nov 15 18:16 redis-cli**
-rw-r--r-- 1 root root  109120 Nov 15 18:16 redis-benchmark.o
**-rwxr-xr-x 1 root root 4366616 Nov 15 18:16 redis-benchmark**
**-rwxr-xr-x 1 root root 8121896 Nov 15 18:16 redis-check-rdb**
**-rwxr-xr-x 1 root root 8121896 Nov 15 18:16 redis-check-aof**
```

编译make install
```bash
[root@wusc001 redis]# make install
cd src && make install
make[1]: Entering directory `/alidata/redis/src'
    CC Makefile.dep
make[1]: Leaving directory `/alidata/redis/src'
make[1]: Entering directory `/alidata/redis/src'

Hint: It's a good idea to run 'make test' ;)

    INSTALL install
    INSTALL install
    INSTALL install
    INSTALL install
    INSTALL install
make[1]: Leaving directory `/alidata/redis/src'
```

可以看到，这几个文件就已经被加载到bin目录下了
```bash
[root@wusc001 redis]# cd /usr/local/bin/
[root@wusc001 bin]# ll
total 33052
-rwxr-xr-x 1 root root    2363 Nov 15 14:37 pcre-config
-rwxr-xr-x 1 root root   97664 Nov 15 14:37 pcregrep
-rwxr-xr-x 1 root root  194824 Nov 15 14:37 pcretest
-rwxr-xr-x 1 root root 4366616 Nov 15 20:17 redis-benchmark
-rwxr-xr-x 1 root root 8121896 Nov 15 20:17 redis-check-aof
-rwxr-xr-x 1 root root 8121896 Nov 15 20:17 redis-check-rdb
-rwxr-xr-x 1 root root 4807680 Nov 15 20:17 redis-cli
lrwxrwxrwx 1 root root      12 Nov 15 20:17 redis-sentinel -> redis-server
-rwxr-xr-x 1 root root 8121896 Nov 15 20:17 redis-server
```

## 4. 启动测试
下面启动服务器，来看看安装是否成功。使用redis-server命令。
```bash
[root@wusc001 bin]# redis-server 
10467:C 15 Nov 2019 21:08:32.403 # oO0OoO0OoO0Oo Redis is starting oO0OoO0OoO0Oo
10467:C 15 Nov 2019 21:08:32.403 # Redis version=5.0.6, bits=64, commit=00000000, modified=0, pid=10467, just started
10467:C 15 Nov 2019 21:08:32.403 # Warning: no config file specified, using the default config. In order to specify a config file use redis-server /path/to/redis.conf
                _._                                                  
           _.-``__ ''-._                                             
      _.-``    `.  `_.  ''-._           Redis 5.0.6 (00000000/0) 64 bit
  .-`` .-```.  ```\/    _.,_ ''-._                                   
 (    '      ,       .-`  | `,    )     Running in standalone mode
 |`-._`-...-` __...-.``-._|'` _.-'|     Port: 6379
 |    `-._   `._    /     _.-'    |     PID: 10467
  `-._    `-._  `-./  _.-'    _.-'                                   
 |`-._`-._    `-.__.-'    _.-'_.-'|                                  
 |    `-._`-._        _.-'_.-'    |           http://redis.io        
  `-._    `-._`-.__.-'_.-'    _.-'                                   
 |`-._`-._    `-.__.-'    _.-'_.-'|                                  
 |    `-._`-._        _.-'_.-'    |                                  
  `-._    `-._`-.__.-'_.-'    _.-'                                   
      `-._    `-.__.-'    _.-'                                       
          `-._        _.-'                                           
              `-.__.-'                                               

10467:M 15 Nov 2019 21:08:32.404 # WARNING: The TCP backlog setting of 511 cannot be enforced because /proc/sys/net/core/somaxconn is set to the lower value of 128.
10467:M 15 Nov 2019 21:08:32.404 # Server initialized
10467:M 15 Nov 2019 21:08:32.405 # WARNING overcommit_memory is set to 0! Background save may fail under low memory condition. To fix this issue add 'vm.overcommit_memory = 1' to /etc/sysctl.conf and then reboot or run the command 'sysctl vm.overcommit_memory=1' for this to take effect.
10467:M 15 Nov 2019 21:08:32.405 # WARNING you have Transparent Huge Pages (THP) support enabled in your kernel. This will create latency and memory usage issues with Redis. To fix this issue run the command 'echo never > /sys/kernel/mm/transparent_hugepage/enabled' as root, and add it to your /etc/rc.local in order to retain the setting after a reboot. Redis must be restarted after THP is disabled.
10467:M 15 Nov 2019 21:08:32.405 * DB loaded from disk: 0.000 seconds
10467:M 15 Nov 2019 21:08:32.405 * Ready to accept connections
```

　　看到这个界面的话，就表示安装成功了。

　　下面通过在启动一个linux客户端，通过server-cli shutdown来关闭服务器。
```bash
[root@localhost ~]# redis-cli shutdown
[root@localhost ~]#

下面是刚刚服务器启动的客户端的log
9190:M 03 Sep 10:20:45.566 # User requested shutdown...
9190:M 03 Sep 10:20:45.566 * Saving the final RDB snapshot before exiting.
9190:M 03 Sep 10:20:45.631 * DB saved on disk
9190:M 03 Sep 10:20:45.631 # Redis is now ready to exit, bye bye...
[root@localhost local]#
```

## 5. 配置
　可以看到，前面在启动redis服务器后，都是在前台启动的，需要重新启动一个客户端来进行登陆操作。这样非常不方便，所以，我们需要设置后台启动。

下面需要设置redis服务器开机自动启动：
> 要先让redis服务自动启动的话，首先需要在/etc/init.d目录下创建redis的启动脚本。
> 将redis安装目录下的utils/redis_init_script复制到/etc/init.d目录下，命名为redis（名字简单，使用方便）
```bash
[root@wusc001 utils]# cp redis_init_script /etc/init.d/redis
[root@wusc001 utils]# ll /etc/init.d/redis 
-rwxr-xr-x 1 root root 1352 Nov 15 21:15 /etc/init.d/redis
[root@wusc001 utils]# 
```

查看运行命令脚本，可知：
默认pid文件：/var/run/redis_6379.pid
默认配置文件：/etc/redis/6379.conf
```bash
[root@wusc001 redis]# vim /etc/init.d/redis 
.
.
.
REDISPORT=6379
EXEC=/usr/local/bin/redis-server
CLIEXEC=/usr/local/bin/redis-cli

PIDFILE=/var/run/redis_${REDISPORT}.pid
CONF="/etc/redis/${REDISPORT}.conf"
.
.
.
```

> 配置文件
> 拷贝redis.conf文件至/etc/redis目录，并重命名为6379.conf
```bash
[root@wusc001 redis]# mkdir /etc/redis
[root@wusc001 redis]# cp redis.conf /etc/redis/6379.conf
```

接下来，开始修改配置/etc/redis/6379.conf
> 设置为在后台运行
```bash
daemonize no
修改为：
daemonize yes
```

> 去除本机ip绑定，便于外网连接
```bash
bind 127.0.0.1
修改为：
#bind 127.0.0.1
```

> 指定日志文件
```bash
# Specify the log file name. Also the empty string can be used to force
# Redis to log on the standard output. Note that if you use standard
# output for logging but daemonize, logs will be sent to /dev/null
logfile "/alidata/redis/logs/redis.log"
```

> 修改数据文件目录
```bash
# The working directory.
#
# The DB will be written inside this directory, with the filename specified
# above using the 'dbfilename' configuration directive.
#
# The Append Only File will also be created inside this directory.
#
# Note that you must specify a directory here, not a file name.
dir /alidata/redis/data
```

> 创建数据文件&日志文件目录
```bash
[root@wusc001 redis]# mkdir data
[root@wusc001 redis]# mkdir logs
```

> 至此为止，我们已经可以通过service redis start/stop来启动和关闭redis服务了。
```bash
[root@wusc001 redis]# service redis start
Starting Redis server...
[root@wusc001 redis]# service redis stop
Stopping ...
Redis stopped
[root@wusc001 redis]# 
```

> 最后只需要通过chkconfig redis on命令来设置开机启动即可。
```bash
[root@wusc001 redis]# chkconfig redis on
[root@wusc001 redis]# 
```

> 如果提示redis 服务不支持 chkconfig的话，只需要在/etc/init.d/redis这个启动脚本的第二行后面加上下面的内容即可。
```bash
# chkconfig:2345 90 10
#
# description:Redis is a persistent key-value database
```
```bash
[root@localhost ~]# chkconfig redis on
redis 服务不支持 chkconfig
[root@localhost ~]# vi /etc/init.d/redis
[root@localhost ~]# chkconfig redis on
[root@localhost ~]#
```

## 5. 卸载

卸载redis非常的简单，只需要简单的三步
> 1) 停止redis服务器
首先，通过下面的命令查看redis服务是否在运行
```bash
[root@localhost ~]# ps aux|grep redis
root      2553  0.2  0.1  41964  1916 ?        Ssl  09:38   0:00 redis-server 127.0.0.1:6379
root      2565  0.0  0.0   6048   780 pts/0    S+   09:39   0:00 grep redis
[root@localhost ~]#
```

　　可以看到，在6379端口，有redis-server的监听

　　通过下面的命令停止redis服务器。
```bash
[root@localhost ~]# redis-cli shutdown
[root@localhost ~]# ps aux|grep redis

root      2575  0.0  0.0   6048   780 pts/0    S+   09:41   0:00 grep redis
[root@localhost ~]# 
```
　　可以看到，已经停止了redis服务了。

　　需要注意的是，由于我的redis命令都安装到/usr/local/bin目录下面了，并且添加到环境变量PATH里面了，所以可以直接运行。


> 2) 删除make的时候生成的几个redisXXX的文件
```bash
[root@localhost local]# ll /usr/local/bin
总用量 30908
-rwxr-xr-x. 1 root root 4985307 9月   2 21:13 redis-benchmark
-rwxr-xr-x. 1 root root 7185872 9月   2 21:13 redis-check-aof
-rwxr-xr-x. 1 root root 7185872 9月   2 21:13 redis-check-rdb
-rwxr-xr-x. 1 root root 5092475 9月   2 21:13 redis-cli
lrwxrwxrwx. 1 root root      12 9月   2 21:13 redis-sentinel -> redis-server
-rwxr-xr-x. 1 root root 7185872 9月   2 21:13 redis-server
[root@localhost local]# rm -f /usr/local/bin/redis*
[root@localhost local]# ll /usr/local/bin
总用量 0
[root@localhost local]#
```

> 3) 顺便也删除掉解压后的文件目录和所以文件
```bash
[root@localhost local]# ll
总用量 40
drwxr-xr-x. 2 root root 4096 9月   3 09:43 bin
drwxr-xr-x. 2 root root 4096 9月  23 2011 etc
drwxr-xr-x. 2 root root 4096 9月  23 2011 games
drwxr-xr-x. 2 root root 4096 9月  23 2011 include
drwxr-xr-x. 2 root root 4096 9月  23 2011 lib
drwxr-xr-x. 2 root root 4096 9月  23 2011 libexec
drwxrwxr-x. 6 root root 4096 9月   2 21:11 redis
drwxr-xr-x. 2 root root 4096 9月  23 2011 sbin
drwxr-xr-x. 5 root root 4096 4月   1 04:48 share
drwxr-xr-x. 2 root root 4096 9月  23 2011 src
[root@localhost local]# rm -rf redis
[root@localhost local]# ll
总用量 36
drwxr-xr-x. 2 root root 4096 9月   3 09:43 bin
drwxr-xr-x. 2 root root 4096 9月  23 2011 etc
drwxr-xr-x. 2 root root 4096 9月  23 2011 games
drwxr-xr-x. 2 root root 4096 9月  23 2011 include
drwxr-xr-x. 2 root root 4096 9月  23 2011 lib
drwxr-xr-x. 2 root root 4096 9月  23 2011 libexec
drwxr-xr-x. 2 root root 4096 9月  23 2011 sbin
drwxr-xr-x. 5 root root 4096 4月   1 04:48 share
drwxr-xr-x. 2 root root 4096 9月  23 2011 src
[root@localhost local]#
```
这样，redis就卸载完成了。

