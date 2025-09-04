# Как собрать проект

📚 [Автогенерация из кода (Doxygen)](file://wsl.localhost/Ubuntu/home/depress/work/my-calculator-project/docs/html/index.html)

Чтобы собрать этот проект локально:

### 📦 Зависимости

Убедитесь, что у вас установлены:

- `cmake` >= 3.10
- `g++` >= 9
- `ninja` (или `make`)
- `Qt5` (например, `qtbase5-dev`)
- `Catch2` (подключается автоматически через CMake)

### ⚙️ Сборка проекта

**В корне проекта создай папку build и в ней**
```bash
cmake ..
make
./calculator