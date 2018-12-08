### 0.6.2 (Currently Unreleased)
* Fixed `KeyRange` `IndexOutOfBoundsException` bug ([#101](https://github.com/lmdbjava/lmdbjava/issues/101))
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
