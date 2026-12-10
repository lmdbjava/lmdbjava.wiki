This is the log of changes made in each release of LMDBJava.

See the [Release Notes](https://github.com/lmdbjava/lmdbjava/wiki/Release-Notes) for more details of new features or breaking changes.

### 0.10.0 (Currently unreleased)
* Remove `DbiFlags.MDB_UNSIGNEDKEY` and change default comparators to be unsigned ([#249](https://github.com/lmdbjava/lmdbjava/issues/249)).
  * Add a builder for `Dbi` (`Env.createDbi()`) that makes the choice of comparator more clear.
  * Deprecate all `Env.openDbi()` methods. The builder is now the only way to create a `Dbi`.
  * Add `MDB_INTEGERKEY` specific comparators to `ByteBufferProxy`, `ByteBufProxy` and `DirectBufferProxy`.
  * Deprecate all methods that take a `XxxFlags...` varargs param.
  * Add `XxxFlagSet` interfaces and factory methods so users can pre-compute a `FlagSet` (and thus its mask value).
  * Change `BufferProxy.getComparator()` to take the `DbiFlagSet` as an argument so the proxy can return a comparator appropriate with the `Dbi` flags.
  * Allow the native `mdb_cmp` comparator to optionally be used for `CursorIterable` start/stop key comparisons.
  * Deprecate all `Env.Builder.open()` methods. `Path` is now preferred to `File`. Other arguments have been added as new builder methods.
  * Add a single new `Env.Builder.open(final Path path)` method.
  * Add `Env.Builder` methods for setting/adding flags.
  * Add `Env.Builder` methods for setting the file permissions.
  * Add `Env.Builder` method for setting the map size with a `ByteUnit`.
  * Remove dependency on `com.jakewharton.byteunits:byteunits`.
* Prevent JVM crashes by refusing to close an `Env` with open transactions ([#279](https://github.com/lmdbjava/lmdbjava/issues/279))
* Make `Env.close()` safe to call from several threads at once ([b63ba4d](https://github.com/lmdbjava/lmdbjava/commit/b63ba4d5b4dbe5931e58d541516b43be416e460f))
* Improve performance by reusing native memory in transactions and cursors ([020bc96](https://github.com/lmdbjava/lmdbjava/commit/020bc969753a7f103612b0b66fed9efc583dae84))

### 0.9.4 (Currently unreleased)
* Add Windows `aarch64` support ([#300](https://github.com/lmdbjava/lmdbjava/issues/300))
* Select the `musl` native library on `musl`-based Linux ([#280](https://github.com/lmdbjava/lmdbjava/issues/280))
* Update to LMDB 0.9.38, which rejects 0-length values in `MDB_DUPSORT` databases ([ITS#10522](https://bugs.openldap.org/show_bug.cgi?id=10522))
* Fix backward iteration from a start key with `MDB_DUPSORT` ([#267](https://github.com/lmdbjava/lmdbjava/issues/267))
* Add `KeyRangeType.isStartKeyInclusive()` and `KeyRangeType.isStopKeyInclusive()` ([23f7ae3](https://github.com/lmdbjava/lmdbjava/commit/23f7ae33c7f35109bc40cd20276b7c0dab54f5d9))
* Support heap `ByteBuf` instances in `ByteBufProxy` ([#291](https://github.com/lmdbjava/lmdbjava/pull/291))
* Document Netty 4.2 requirements for Java 25 and later ([#261](https://github.com/lmdbjava/lmdbjava/issues/261))
* Document `ByteBufProxy` `nioBuffer()` limitation ([#215](https://github.com/lmdbjava/lmdbjava/issues/215))
* Fix JVM crash when calling `Env.copy()`, `Env.setMapSize()` or `Env.readerCheck()` after `Env.close()` ([11c959a](https://github.com/lmdbjava/lmdbjava/commit/11c959a2dde994c32f03327aff761568ba6056df))
* Reject `Cursor.putMultiple()` on a closed `Cursor` ([55c362d](https://github.com/lmdbjava/lmdbjava/commit/55c362d21c3dcda2b83d06f3f74d2727b87125b0))
* Reject creating a child `Txn` whose parent has ended ([4b7c63e](https://github.com/lmdbjava/lmdbjava/commit/4b7c63efa4c89fc20408c6ae72f7a458edf0f266))
* Reject `Txn.reset()` of a committed or aborted transaction, which could end another transaction ([69b5799](https://github.com/lmdbjava/lmdbjava/commit/69b5799a1ac875ade4444dac869d461ff4d65b12))
* Fix JVM crash when closing a child `Txn` after its parent has ended ([42dfb50](https://github.com/lmdbjava/lmdbjava/commit/42dfb5018ca3a27c06bf979b9b5756ca6a3b69c1))
* Fix JVM crash when passing a heap buffer to `DirectBufferProxy` ([e9457d2](https://github.com/lmdbjava/lmdbjava/commit/e9457d2d37634fc500fd52223cd13b8e16236b05))
* Fix possible corrupt values from `Cursor.putMultiple()` with `byte[]` or heap `ByteBuf` values ([99146ca](https://github.com/lmdbjava/lmdbjava/commit/99146caaadbc0feee317e61710222d53c4fd75f0))
* Fix `Cursor.key()` reading freed memory after `MDB_SET` or `MDB_GET_BOTH` with a heap `ByteBuf` key ([6825fa5](https://github.com/lmdbjava/lmdbjava/commit/6825fa57987699cd2051e39e9618b2555016f4b9))
* Update to JNR-FFI 2.3.7 ([#287](https://github.com/lmdbjava/lmdbjava/pull/287))
* Updated dependencies: JNR Constants, Guava and Netty

### 0.9.3 (06 Feb 2026)
* Repackage LMDB 0.9.33 with broader Linux compatibility (`glibc` and add `musl`) ([#280](https://github.com/lmdbjava/lmdbjava/issues/280))
* Improve error message for undetected operating systems ([#283](https://github.com/lmdbjava/lmdbjava/issues/283))

### 0.9.2 (08 Nov 2025)
* Resolve `ByteArrayProxy` bug when subject to GC ([#252](https://github.com/lmdbjava/lmdbjava/issues/252))
* Change GPG key which signs releases ([#260](https://github.com/lmdbjava/lmdbjava/issues/260))
* Introduce automated benchmark infrastructure ([#262](https://github.com/lmdbjava/lmdbjava/issues/262))
* Fix major read performance regression ([e634b3f](https://github.com/lmdbjava/lmdbjava/commit/e634b3f48fd2dcc6790f580085b8c44dd5d7077b))
* Fix major write performance regression ([#268](https://github.com/lmdbjava/lmdbjava/issues/268))
* Identified LMDB system library write regression and packaged old versions ([#277](https://github.com/lmdbjava/lmdbjava/issues/277))
* Update to LMDB 0.9.33 ([#266](https://github.com/lmdbjava/lmdbjava/pull/266))
* Replace Zig cross-compiled LMDB with natively compiled versions ([e5b510c](https://github.com/lmdbjava/lmdbjava/commit/e5b510c00a693f3746db6afbba1b51fe1dacc1dc))

### 0.9.1 (20 Feb 2025)
* Add `DbiFlags.MDB_UNSIGNEDKEY` to fix regression in unsigned buffer comparators ([#237](https://github.com/lmdbjava/lmdbjava/pull/237))
* Update to LMDB 0.9.31 ([#245](https://github.com/lmdbjava/lmdbjava/pull/245))
* Updated dependencies: [JNR-FFI](https://github.com/lmdbjava/lmdbjava/pull/235), Agrona, Guava and Netty

### 0.9.0 (05 Dec 2023)
* Adopt Zig cross compilation including Apple Silicon support ([#217](https://github.com/lmdbjava/lmdbjava/pull/217))
* Hold strong reference to all buffers passed to LmdbJava ([#214](https://github.com/lmdbjava/lmdbjava/pull/214))
* Refactor `Comparator` handling ([#199](https://github.com/lmdbjava/lmdbjava/issues/199))
* Add `Env.readerCheck()` method and fix associated `Library` method ([#212](https://github.com/lmdbjava/lmdbjava/pull/212))
* Introduce `Automatic-Module-Name` to `MANIFEST.MF` ([#213](https://github.com/lmdbjava/lmdbjava/pull/213))
* Updated dependencies: JNR-FFF, Agrona, Guava and Netty

### 0.8.3 (04 Feb 2023)
* Update to LMDB native library 0.9.29 ([#194](https://github.com/lmdbjava/lmdbjava/issues/194))
* Fix bug where `Cursor` won't release `KeyVal` if write `Txn` already closed ([#197](https://github.com/lmdbjava/lmdbjava/issues/197))
* Support Netty `ByteBuf` variable sized data ([#183](https://github.com/lmdbjava/lmdbjava/issues/183))
* `Env` concurrency documentation clarifications ([#195](https://github.com/lmdbjava/lmdbjava/issues/195))
* `Env.openDbi(..)` now supports user-defined `Txn` ([#192](https://github.com/lmdbjava/lmdbjava/issues/192))
* `DirectBufferProxy` no longer uses an unnecessary concurrent queue for its pool ([#200](https://github.com/lmdbjava/lmdbjava/issues/200))
* Closed `Env` is now tracked to prevent unexpected SIGSEGV from later usage  ([#185](https://github.com/lmdbjava/lmdbjava/issues/185))
* Updated dependencies: JNR-FFI, Agrona and Netty

### 0.8.2 (24 Sep 2021)

* Support user-defined Netty `PooledByteBufAllocator` ([#162](https://github.com/lmdbjava/lmdbjava/pull/162))
* Fix bug when comparing `ByteBuffer`s with differing lengths ([#170](https://github.com/lmdbjava/lmdbjava/pull/170))
* Fix typo in `ByteBufferProxy` ([#172](https://github.com/lmdbjava/lmdbjava/pull/172))
* Updated dependencies: JNR-FFI, Agrona and Netty

### 0.8.1 (04 Jun 2020)
* Recompiled with Java 8 to fix JDK 9+ regression with `NoSuchMethodError` in `ByteBuffer` ([#158](https://github.com/lmdbjava/lmdbjava/issues/158))

### 0.8.0 (02 Jun 2020)
* Update to LMDB native library 0.9.24 ([#148](https://github.com/lmdbjava/lmdbjava/issues/148))
* Promote Netty support from test to main source code ([#152](https://github.com/lmdbjava/lmdbjava/issues/152))
* Added support for `mdb_dbi_flags` ([#146](https://github.com/lmdbjava/lmdbjava/pull/146))
* Added `Cursor.get(BufferProxy, BufferProxy, SeekOp)` method ([#100](https://github.com/lmdbjava/lmdbjava/pull/100))
* JavaDoc improvements ([#141](https://github.com/lmdbjava/lmdbjava/pull/141))
* Fixed typo in `ConstantDerivedException` class name ([#137](https://github.com/lmdbjava/lmdbjava/issues/137))
* `CursorIterator.iterable()` should only return once ([#153](https://github.com/lmdbjava/lmdbjava/issues/153))
* `CursorIterator` design changes ([#154](https://github.com/lmdbjava/lmdbjava/issues/154))
* Allow configuration of target directory for extracted library ([#155](https://github.com/lmdbjava/lmdbjava/issues/155))
* Fix bug where `Env.copy(File, CopyFlags)` should permit destination to be a file ([#157](https://github.com/lmdbjava/lmdbjava/issues/157))
* `ByteArrayProxy` should be accessed using `PROXY_BA` (commit [57b1b5](https://github.com/lmdbjava/lmdbjava/commit/57b1b5b48e150d47d3184c6681e3a0e98a0e1591))
* `DirectBufferProxy` should be accessed using `PROXY_DB` (commit [b60e7d](https://github.com/lmdbjava/lmdbjava/commit/b60e7d009da57bc3d311e65f0f8c01769b2cf88c))
* Created [wiki pages](https://github.com/lmdbjava/lmdbjava/wiki) to assist new users ([#151](https://github.com/lmdbjava/lmdbjava/issues/151))
* Updated dependencies: JNR-FFI, Agrona and Netty

### 0.7.0 (04 Jun 2019)
* Added `Verifier` class to assist with support ([#124](https://github.com/lmdbjava/lmdbjava/issues/124))
* Fixed bug where custom comparator used across threads ([#127](https://github.com/lmdbjava/lmdbjava/issues/127))
* Fixed bug where custom comparator in use across GC ([#125](https://github.com/lmdbjava/lmdbjava/issues/125))
* Fixed Netty `IndexOutOfBoundsException` due to unexpected buffer class ([#133](https://github.com/lmdbjava/lmdbjava/issues/133))
* Improved `TutorialTest` so it doesn't unnecessarily use readers ([#129](https://github.com/lmdbjava/lmdbjava/issues/129))
* Updated dependencies: Agrona and Netty

### 0.6.3 (08 Feb 2019)
* Fixed Windows 10 segmentation faults on Java 9 or above ([#97](https://github.com/lmdbjava/lmdbjava/issues/97))
* Fixed Java 8 compiler use ([#116](https://github.com/lmdbjava/lmdbjava/issues/116))
* Updated bundled LMDB library to version 0.9.23 ([#115](https://github.com/lmdbjava/lmdbjava/issues/115))
* Updated dependencies: Agrona and Netty

### 0.6.2 (27 Dec 2018)
* Fixed `KeyRange` `IndexOutOfBoundsException` bug ([#101](https://github.com/lmdbjava/lmdbjava/issues/101))
* Fixed Netty `IndexOutOfBoundsException` due to writer index exceeding buffer capacity ([#113](https://github.com/lmdbjava/lmdbjava/issues/113))
* `Env` `maxReader` now defaults to 126 as per LMDB C library ([#114](https://github.com/lmdbjava/lmdbjava/issues/114))
* `Env` now offers `setMaxReader(long)` to change map size while in use ([#112](https://github.com/lmdbjava/lmdbjava/issues/112))
* Documentation improvements ([#105](https://github.com/lmdbjava/lmdbjava/issues/105), [#99](https://github.com/lmdbjava/lmdbjava/issues/99))
* Modifications to build and execute on Java 11 (Java 8 remains the minimum version)
* Updated dependencies: JNR-FFF, Agrona, Guava and Netty

### 0.6.1 (25 Apr 2018)
* Fixed `KeyRange` reverse iteration bugs ([#72](https://github.com/lmdbjava/lmdbjava/issues/72), [#86](https://github.com/lmdbjava/lmdbjava/issues/86), [#89](https://github.com/lmdbjava/lmdbjava/issues/89))
* Fixed `ByteBuffer.order()` determinism from reused buffers ([#76](https://github.com/lmdbjava/lmdbjava/issues/76))
* Added `CursorIterator.remove()` ([#71](https://github.com/lmdbjava/lmdbjava/issues/71))
* Added support for deleting `Dbi`s ([#64](https://github.com/lmdbjava/lmdbjava/issues/64))
* Added `toString()` methods to `EnvInfo` and `Stat`
* Improved descriptions for native exceptions ([#63](https://github.com/lmdbjava/lmdbjava/issues/63))
* Improved JavaDocs for `DbiFlags` and `Cursor`
* Updated bundled LMDB library to version 0.9.22 ([#88](https://github.com/lmdbjava/lmdbjava/issues/88))
* Updated dependencies: JNR-FFI, Agrona, Guava and Netty

### 0.6.0 (16 Jul 2017)
* Added `mdb_set_compare` support ([#56](https://github.com/lmdbjava/lmdbjava/issues/56))
* Added `KeyRange` support ([#7](https://github.com/lmdbjava/lmdbjava/issues/7))
* Updated dependencies: Netty
