# NotDefteri

C++20 ile yazılmış konsol tabanlı öğrenci not defteri.

## Özellikler
- Öğrenci ve ders ekleme, derse kaydetme
- Sınav, ödev ve proje notu girme
- Karne, GANO, ders raporu, onur listesi
- Dosyaya kaydetme ve dosyadan yükleme

## Klasörler
- `include/okul/`: başlık dosyaları
- `src/`: kaynak dosyalar ve menü (`main.cpp`)
- `tests/`: testler

## Derleme
CMake 3.16+ ve C++20 destekleyen bir derleyici gerekir.

```bash
cmake -B build
cmake --build build
```

## Çalıştırma
Linux / macOS:

```bash
./build/notdefteri
```

Windows (Visual Studio): `build\Debug\notdefteri.exe`

## Testler
```bash
ctest --test-dir build -C Debug --output-on-failure
```
