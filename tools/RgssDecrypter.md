### Build instructions (C)

After downloading and unpacking [c sources][c sources] and build executable:

Requires only a standard C11 compiler (`gcc`, `clang`, or MSVC) and `make`. Release builds are automatically stripped of debug symbols and require no external libraries (`-lm` removed).

#### Arch Linux / Desktop Linux
```bash
make
sudo make install
```

#### Termux (Android)
```bash
pkg install clang make
make
make install
```
*(Note: Run `termux-setup-storage` once if unpacking or repacking files inside `/sdcard`.)*

#### Windows (MSYS2 / MinGW-w64)
```bash
make
```

#### Custom Version Override & Debug Build (AddressSanitizer & UBSan)
```bash
make VERSION=1.2
make debug
```

### Build instructions (Mono)

After downloading and unpacking [the sources][sources], apply [the patch][patch] and build the Mono executable:
```bash
# run from the sources folder, after copying patch file there
patch --strip=1 < RgssDecrypter-v1.0.0.1_linux.patch
mcs -out:RgssDecrypter.exe -recurse:'*.cs'
```

The patch deletes `RgssDecrypter.Lib/Properties/`, and modifies line #103 in `RgssDecrypter/Program.cs`:
```csharp
var targetPath = Path.Combine(outDir, pointer.Name.Replace('\\', '/'));
```
(this changes backslashes to slashes in generated paths – otherwise the paths don't get split into subfolders)
It also modifies the program to print out a message and return failure status if a botched archive is detected.

[c sources]: https://github.com/ddCeka/rgss-decryptor-cli
[sources]: https://github.com/usagirei/RGSS-Decryptor/releases
[patch]: https://github.com/ddCeka/RGSS-Decryptor/blob/master/RgssDecrypter-v1.0.0.1.patch
