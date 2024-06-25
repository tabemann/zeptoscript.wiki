## Introduction

zeptoscript comes with optional support for filesystems. Currently it supports FAT32 filesystems on SDHC/SDXC cards, but it provides an interface that could be easily extended to support other filesystems and physical media, and is deliberately non-FAT32-specific. (It does have some limitations imposed by FAT32, however, e.g. there is no capacity for *moving*, as opposed to *renaming* files.) This support belongs in the `zscript-fs` module, located in `src/common/extra/fs.fs`.

zeptoscript also comes with a number of convenience tools for working with filesystems. These are in the `zscript-fs-tools` module, located in `src/common/extra/fs_tools.fs`.

## Working with filesystems

### Setting up a FAT32 filesystem on an SDHC/SDXC card

To create a FAT32 filesystem from the first partition on an SDHC/SDXC card, execute something like this:

```
zscript-fs import
zscript-block-dev import
zscript-simple-fat32 import

0 constant spi0
2 constant spi0-sck-pin
3 constant spi0-tx-pin
4 constant spi0-rx-pin
5 constant spi0-cs-pin
true constant do-we-write-through?

global my-fs

: init-test
  spi0-sck-pin spi0-tx-pin spi0-rx-pin spi0-cs-pin spi0 make-simple-fat32-fs my-fs!
  do-we-write-through? my-fs@ write-through!
;
```

`make-simple-fat32-fs` ( *sck-pin* *tx-pin* *rx-pin* *cs-pin* *spi-peripheral* -- *filesystem* ) is a convenience word for configuring an SDHC/SDXC card using SPI, reading the first partition entry from its master boot record, and creating a wrapped FAT32 filesystem from that first partition entry.

Here `spi0` is the index of the SPI peripheral and `spi0-sck-pin` is the index of the SCK (i.e clock) pin, `spi0-tx-pin` is the index of the TX pin, `spi0-rx-pin` is the index of the RX pin, and `spi0-cs-pin` is the index of the CS (i.e. chip select) pin, in this case for SPI0. Note that the chip select pin is not actually driven by the SPI peripheral but rather is controlled as a normal GPIO in software.

Also note that `do-we-write-through?` is whether we want writes to the SDHC/SDXC media by the FAT32 filesystem to be automatically written through to the underlying media immediately rather than being cached. This will slow down writing to media significantly, but will obviate the need for intentionally flushing the filesystem, and will reduce the chances of data corruption, e.g. in the case of power loss or an unexpected reboot or crash. Also note that `write-through!` ( *write-through?* *sd-device* -- ) is not in the `zscript-fs` or `zscript-simple-fat32` modules but rather is in the `zscript-block-dev` module.

There are more elaborate ways of setting up FAT32 filesystems, e.g. if you want to use a partition other than the first one, but in normal cases that is unnecessary.

### Filesystem basics

Filesystems in zeptoscript use `/` for path separators and initial `/` to indicate the root directory. In the case of FAT32 filesystems, file and directory names are case-insensitive, files must obey 8.3 character file naming conventions, and directories must obey 8 character directory naming conventions. Unlike Unix-like systems there are no mount points, and unlike Windows systems there are no drive letters. Each filesystem is a separate self-contained entity. (Note that while there is nothing internally stopping one from creating the same filesystem twice, this will have disastrous results.)

Files and directories' open states are kept track of, unlike with FAT32 filesystems in zeptoforth. Certain operations require files or directories to not be open, specifically removing files or directories. The garbage collector is not aware of filesystems, so if a file or directory is garbage-collected without being closed it will remain open forever. This can prove problematic, e.g. if one wants to later truncate the file or remove the file or directory.

The same file or directory can be opened multiple times and read or written to simultaneously. Note that there are certain operations that require a file to be opened only once at a given time, specifically `truncate-file`.

Outstanding unwritten sectors in a filesystem can be written out to the physical media with `flush` ( *filesystem* -- ).

### Working with files

A file that does not exist can be opened with `create-file` ( *path* *filesystem*|*directory* -- *file* ). As indicated, both filesystems and directories can have files created within them. Files are open when initially created

A file that already exists can be opened with `open-file` ( *path* *filesystem*|*directory* -- *file* ). As indicated, both filesystems and directories can have files opened within them.

A file or directory must be closed explicitly when one is done with it with `close` ( *file*|*directory* -- ).

A file or directory can be renamed (but not moved) with `rename` ( *new-name* *old-path* *filesystem*|*directory* -- ). As indicated, both filesystems and directories can have files or directories renamed within them.

A file can be removed with `remove-file` ( *path* *filesystem*|*directory* -- ). As indicated, both filesystems and directories can have files removed within them.

Data is read out of a file with `read-file` ( *buffer* *file* -- *bytes* ), which reads data out of a file from the current offset into *buffer*, which must be a byte sequence or slice, and then returns the number of bytes actually read, up to the size of the buffer. The offset of the file is advanced by the number of bytes read.

Data is written to a file with `write-file` ( *buffer* *file* -- *bytes* ), write writes data to a file at the current offset from *buffer*, which must be a byte sequence or slice, and then returns the number of bytes actually written, up to the size of the buffer. The offset of the file is advanced by the number of bytes written.

The current offset within a file can be explicitly set with `seek-file` ( *offset* *whence* *file* -- ), where *offset* is a signed integer comprising an offset in bytes from *whence* in the file. *whence* can be either `seek-set`, which indicates the start of the file, `seek-cur`, which indicates the current offset within the file, or `seek-end`, which indicates the end of the file. Note that attempts to set an offset before the start of the file will result in the offset being at the start of the file, and attempts to set an offset after the end of the file will result in the offset being at the end of the file.

The current offset in bytes within a file can be gotten with `tell-file` ( *file* -- *offset* ).

The size of a file in bytes can be gotten with `file-size@` ( *file* -- *bytes* ).

A file can be truncated to the current offset with `truncate-file` ( *file* -- ), which results in the file being shortened so that it ends at the its current offset. Note that this can only be done if no other open file objects exist which refer to the same file.

The filesystem object corresponding to a file or directory can be gotten with `fs@` ( *file*|*directory* -- *filesystem* ). Note that when using `simple-fat32-fs` objects this object does not refer to that object but rather the `fat32-fs` object that it wraps.

Console input can be redirected from a file with `with-file-input` ( *xt* *file* -- ), which results in console input being read from *file* within *xt*. Note that this input is buffered, so if the file is also written to, the file writes will be inconsistently reflected in the reads from the file.

Console output can be redirected to a file with `with-file-output` ( *xt* *file* -- ), which results in console output being written to *file* within *xt*. Note that this output is buffered, so if the file is also read or separately written to, the file writes will be inconsistently reflected in the reads from the file, for a separate reader, or in writes to the file, for a separate writer.

Console error output can be redirected to a file with `with-file-error-output` ( *xt* *file* -- ), which results in console error output being written to *file* within *xt*. Note that this output is buffered, so if the file is also read or separately written to, the file writes will be inconsistently reflected in the reads from the file, for a separate reader, or in writes to the file, for a separate writer.

Both console output and console error output can be simultaneously redirected to a file with `with-file-all-output` ( *xt* *file* -- ), which results in console output and console error output being written to *file* within *xt*. This is highly recommended if one wants to write both output and error output to a file, to avoid the problems with multiple separate buffered writers to a file. Note that this output is buffered, so if the file is also read or separately written to, the file writes will be inconsistently reflected in the reads from the file, for a separate reader, or in writes to the file, for a separate writer.

### Working with directories

The root directory of a filesystem can be gotten with `root-dir@` ( *filesystem* -- *directory*); note that in that case the root directory must be closed when one is done with it.

A directory that does not exist can be opened with `create-dir` ( *path* *filesystem*|*directory* -- *directory* ). As indicated, both filesystems and directories can have directories created within them. Directories are open when they have been initially created. The pseudo-directories `.` and `..` are automatically created by `create-dir`.

A directory that already exists can be opened with `open-dir` ( *path* *filesystem*|*directory* -- *directory* ). As indicated, both filesystems and directories can have directories opened within them.

As mentioned, a directory that is open must be explicitly closed when one is done with it with `close` ( *file*|*directory* -- ).

A *directory entry* can be read from a directory with `read-dir` ( *directory* -- *entry*|0 *entry-read?* ). *entry-read?* is whether an entry has been read, i.e. we were not at the end of the directory, and *entry* is the entry read, if there was one.

Note that there is no-builtin ability to seek within a directory.

As mentioned, a directory can be renamed (but not moved) with `rename` ( *new-name* *old-path* *filesystem*|*directory* -- ). As indicated, both filesystems and directories can have files or directories renamed within them.

A directory can be removed with `remove-dir` ( *path* *filesystem*|*directory* -- ). As indicated, both filesystems and directories can have directories removed within them. Note that the directory must have been empty except for the pseudo-directories `.` and `..`.

A filesystem's root directory or an open directory can be tested for emptiness with `dir-empty?` ( *filesystem*|*directory* -- *empty?* ).

A path within a filesystem or directory can be tested for existence with ( *path* *filesystem*|*directory* -- *exists?* ).

A file or directory within a filesystem or directory can be tested for file-hood with `file?` ( *path* *filesystem*|*directory* -- *file?* ).

A file or directory within a filesystem or directory can be tested for directory-hood with `dir?` ( *path* *filesystem*|*directory* -- *directory?* ).

The name of a directory entry can be gotten with `name@` ( *entry* -- *name* ).

A directory entry can be tested for file-hood with `entry-file?` ( *entry* -- *file?* ).

A directory entry can be tested for directory-hood with `entry-dir?` ( *entry* -- *directory?* ).

The creation date-time of a directory entry can be gotten with `create-date-time@` ( *entry* -- *date-time* ).

The modification date-time of a directory entry can be gotten with `modify-date-time@` ( *entry* -- *date-time* ).

The size in bytes of a directory entry for a file can be gotten with `entry-file-size@` ( *entry* -- *bytes* ).

## Using filesystem tools

Filesystem tools are in the `zscript-fs-tools` module. They comprise a set of convenience words for working with filesystems, including things such as listing directories, dumping files to the console (whether as hexadecimal, ASCII, or raw data), executing the contents of files, copying files, creating and writing files, reading files, creating directories, removing files and directories, and renaming files and directories.

Note that many of them look up files or directories by name each time they are invoked, so in many cases they are slower than using the more lower-level words appropriately.

The filesystem tools have a notion of a *current filesystem*. The current filesystem can be set with `current-fs!` ( *filesystem* -- ) and gotten with `current-fs@` ( -- *filesystem* ).

Listing a directory is accomplished with `list-dir` ( *path* -- ). This word will list each file and directory in a directory specified path including its name, creation date, modification date, and in the case of files, its size. Note that directories are indicated by a lack of a file extension and, in its place, a `/` after the directory name.

Dumping files to the console as hexadecimal, along with ASCII, is accomplished with `dump-file` ( *path* -- ). This will list a file as 16 bytes at a time, complete with offset, bytes in hexadecimal, and bytes as ASCII. The same but with a specified offset and length in bytes is accomplished with `dump-file-window` ( *offset* *length* *path* -- ).

Dumping files to the console as ASCII is accomplished with `dump-file-ascii` ( *path* -- ). This with list a file as 64 bytes at a time in ASCII, complete with offset. The same but with a specified offset and length in bytes is accomplished with `dump-file-ascii-window` ( *offset* *length* *path* -- ).

Dumping files to the console as raw data without processing is accomplished with `dump-file-raw` ( *path* -- ). Note that this may have unexpected results, e.g. terminal programs such as zeptocom.js and picocom typically require CRLF newlines, while files likely will have LF endlines, resulting in "stair-stepping" rather than the expected output. The same but with a specified offset and length in bytes is accomplished with `dump-file-raw-window` ( *offset* *length* *path* -- ).

Loading a file and executing it is accomplished with `included` ( *path* -- ), `include` ( "path" -- ), or `load-file` ( *file* -- ). These words differ only in that `included` takes a file path on the stack, `include` takes a file path as a token after it, and `load-file` takes a file object. Note that nested loading and executing of files is supported. Also note that `load-file` will close the provided file once it is complete.

Copying a file is accomplished with `copy-file` ( *original-path* *new-path* -- ).

Creating a file with specified data is accomplished with `create-file` ( *data* *new-path* -- ). Note that this has the same name as `zscript-fs::create-file`.

Overwriting a file with specified data and truncating it afterwards is accomplished with `write-file` ( *data* *path* -- ). Note that this has the same name as `zscript-fs::write-file`.

Overwriting a file with data at an offset without truncating it is accomplished with `write-file-window` ( *data* *offset* *path* -- ).

Appending data to a file is accomplished with `append-file` ( *data* *path* -- ).

Reading data from a file into a buffer starting at an offset in bytes is accomplished with `read-file` ( *buffer* *offset* *path* -- *bytes* ), where *buffer* is a byte sequence or slice and *bytes* is the number of bytes actually read, up to the size in bytes of *buffer*.

Creating a directory is accomplished with `create-dir` ( *new-path* -- ). Note that this has the same name as `zscript-fs::create-dir`.

Renaming a file or directory is accomplished with `rename` ( *path* *new-name* -- ). Note that this cannot move a file. Also note that this has the same name as `zscript-fs::rename`.

Removing a file is accomplished with `remove-file` ( *path* -- ). Note that this has the same name as `zscript-fs::remove-file`.

Removing an empty directory (except for the pseudo-directories `.` and `..`) is accomplished with `remove-dir` ( *path* -- ). Note that this has the same name as `zscript-fs::remove-dir`.

Getting the size in bytes of a file is accomplished with `file-size@` ( *path* -- *bytes* ). Note that this has the same name as `zscript-fs::file-size@`.

Getting whether a file or directory exists is accomplished with `exists?` ( *path* -- *exists?* ). Note that this has the same name as `zscript-fs::exists?`.

Getting the file-hood of a directory entry is accomplished with `file?` ( *path* --- *file?* ). Note that this has the same name as `zscript-fs::file?`.

Getting the directory-hood of a directory entry is accomplished with `dir?` ( *path* -- *directory?* ). Note that this has the same name as `zscript-fs::dir?`.