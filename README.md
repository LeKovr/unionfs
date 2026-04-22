# unionfs

Пакет `unionfs` предоставляет реализацию объединения нескольких `fs.FS` в одну виртуальную файловую систему.

## Обзор

`UnionFS` позволяет объединять несколько файловых систем в одну, проверяя файлы в порядке приоритета. Это полезно, когда у вас есть встроенная файловая система (например, через `embed.FS`), но вы также хотите позволить приложению переопределять файлы через реальную файловую систему.

## Типы

### FS

`FS` — это срез файловых систем, представляющий их объединение:

```go
type FS []fs.FS
```

При обращении к файлу проверяются файловые системы в порядке их следования в срезе. Первая файловая система, содержащая файл, предоставляет его.

## Функции

### Sub

```go
func Sub(fsys fs.FS, dirs ...string) (FS, error)
```

`Sub` возвращает `FS`, содержащий объединённые поддерева из указанных директорий исходной файловой системы.

Пример:

```go
// Объединяем директории "dir1" и "dir2" из os.DirFS
mergedFS, err := Sub(os.DirFS("/path/to/root"), "dir1", "dir2")
if err != nil {
    log.Fatal(err)
}

// Теперь mergedFS содержит файлы из обоих директорий
```

## Методы FS

### Open

```go
func (fsys FS) Open(name string) (fs.File, error)
```

`Open` открывает файл, последовательно проверяя каждую файловую систему в порядке приоритета. Возвращает первый найденный файл или ошибку, если файл не найден ни в одной из систем.

### ReadDir

```go
func (fsys FS) ReadDir(name string) ([]fs.DirEntry, error)
```

`ReadDir` читает содержимое директории, объединяя результаты из всех файловых систем. Файлы с одинаковыми именами из ФС с более высоким приоритетом (ранее в срезе) "скрывают" файлы из других систем.

## Использование

### Базовое использование с os.DirFS

```go
import (
    "io"
    "io/fs"
    "log"
    "os"
    
    "your-module/unionfs"
)

func main() {
    // Объединяем две директории
    fsys, err := unionfs.Sub(os.DirFS("/path/to/root"), "dir1", "dir2")
    if err != nil {
        log.Fatal(err)
    }
    
    // Открываем файл (сначала ищет в dir1, затем в dir2)
    file, err := fsys.Open("somefile.txt")
    if err != nil {
        log.Fatal(err)
    }
    defer file.Close()
    
    content, err := io.ReadAll(file)
    // ...
}
```

### Использование с embed.FS и os.DirFS

```go
import (
    "embed"
    "io/fs"
    "log"
    "os"
    
    "your-module/unionfs"
)

//go:embed static/*
var embeddedFiles embed.FS

func createStaticFS(staticRoot string) (fs.FS, error) {
    var fsys unionfs.FS
    
    // Получаем встроенную ФС
    embeddedFS, err := fs.Sub(embeddedFiles, "static")
    if err != nil {
        return nil, err
    }
    
    if staticRoot != "" {
        // Объединяем реальную ФС (приоритетная) и встроенную
        fsys, err = unionfs.Sub(os.DirFS(staticRoot), ".")
        if err != nil {
            return nil, err
        }
        // Добавляем встроенную ФС как резервную
        sub, err := fs.Sub(fsys, ".")
        if err != nil {
            return nil, err
        }
        fsys = unionfs.FS{sub, embeddedFS}
    } else {
        fsys = unionfs.FS{embeddedFS}
    }
    
    return fsys, nil
}
```

### Прямое создание FS

```go
// Создаём объединённую файловую систему вручную
ufs := unionfs.FS{realFS, embeddedFS}

// realFS имеет приоритет над embeddedFS
file, err := ufs.Open("index.html")
```

## Реализация

`FS` реализует интерфейсы `fs.FS` и `fs.ReadDirFS`:

1. **Последовательный поиск файлов**: при открытии файла система последовательно проверяет каждую ФС в порядке приоритета.

2. **Объединение директорий**: при чтении содержимого директории результаты из всех ФС объединяются. Файлы с одинаковыми именами из ФС с более высоким приоритетом "скрывают" файлы из других ФС.

3. **Поддержка поддерева**: функция `Sub` позволяет получить объединённую поддиректорию из нескольких директорий исходной файловой системы.

## Тесты

Для запуска тестов:

```bash
go test -v
```

Тесты используют директории `testdata/dir1` и `testdata/dir2` для проверки работы объединения.

## Автор

Исходный код и тесты являются копией пакета [unionfs](https://go.googlesource.com/telemetry/+/392afab6f40ee82c0907f0c1ccc71faf1053a9c9/internal/unionfs/)
из [golang.org/x/telemetry@v0.0.0-20260421165255-392afab6f40e](https://go.googlesource.com/telemetry/+/392afab6f40ee82c0907f0c1ccc71faf1053a9c9),
см [LICENSE](LICENSE).
