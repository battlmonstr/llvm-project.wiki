# objc-rules: clang-format tweaks for Objective-C

The purpose is to:
* adapt the formatting rules to a certain taste
* make it closer to the Xcode default formatting style
* reduce the git churn

## Usage

Use this configuration by copy-pasting it to a `.clang-format` file in a source code folder (or the root of your repo):

```
---
BasedOnStyle: WebKit
Language: ObjC
SortIncludes: false
PointerAlignment: Right
IndentCaseLabels: true
AllowShortCaseLabelsOnASingleLine: true
AllowShortBlocksOnASingleLine: true
AllowShortIfStatementsOnASingleLine: true
BreakBeforeBraces: Custom
BraceWrapping:
  AfterObjCDeclaration: true
MaxEmptyLinesToKeep: 2
ObjCBinPackProtocolList: Never
ReflowComments: false
SpacesInContainerLiterals: false
...
```

Run the tool using:

    clang-format -i -style=file some_file_path.m

Use this command to measure the churn:

    git diff --stat | tail -1



## Building clang-format with objc-rules

1. Install CMake.
1. Checkout the `objc-rules` branch.
1. Generate an Xcode project using:

        cd llvm && mkdir -p build/xcode && cd build/xcode
        cmake -G Xcode -DLLVM_ENABLE_PROJECTS=clang ../..

1. Open the project `llvm/build/xcode/LLVM.xcodeproj`
1. Autogenerate schemes and select `clang-format` target.
1. Run it.

The output is produced at `llvm/build/xcode/Debug/bin/clang-format`.

## Debugging

For simpler debugging workflow you can go to "Edit Scheme" - Run - Arguments,
and add the following to the "Arguments passed on launch":

* -debug
* -style=file
* /Users/xxx/Desktop/objcfmt/test.m

The last one is a file you need to create containing some sample code to format.
Make sure to also put a `.clang-format` file inside the same directory - `/Users/xxx/Desktop/objcfmt`.

## Release build

	cd llvm && mkdir -p build/release && cd build/release
	cmake -G Ninja -DLLVM_ENABLE_PROJECTS=clang -DCMAKE_BUILD_TYPE=Release -DLLVM_ENABLE_THREADS=NO ../..
	ninja clang-format

The output is produced at `llvm/build/release/bin/clang-format`.

See also:
https://chromium.googlesource.com/chromium/src.git/+/master/docs/updating_clang_format_binaries.md

