# AcceleratorBeamAnimations — Интерактивные визуализации динамики движения заряженных частиц в ускорителях

Модуль научной визуализации и интерактивных демонстраций в составе программного комплекса **`AcceleratorQuantumTracker.jl`** (специальности ВАК 1.3.18 «Физика пучков заряженных частиц и ускорительная техника» и 1.2.2 «Математическое моделирование, численные методы и комплексы программ»).

Репозиторий содержит автономные интерактивные блокноты (`Pluto.jl` + `PlotlyJS.jl`) и генераторы сцен (Python / Plotly) для учебных курсов, научных семинаров (NICA, СКИФ, ВЭПП-2000/4М) и обучающего стенда ПО диспетчера.

---

## 1. Подключение репозитория

Клонируйте репозиторий и перейдите в рабочую директорию:

```bash
git clone https://github.com<your-username>/AcceleratorBeamAnimations.git
cd AcceleratorBeamAnimations
```

---

## 2. Проверка и установка актуальных версий Julia, Python и пакетов

### Автоматическая установка (Linux / macOS / WSL)

Запустите скрипт инициализации, который проверяет наличие `juliaup` и `python3`, обновляет **Julia** и **Python** до последних стабильных релизов и устанавливает все необходимые пакеты:

```bash
chmod +x scripts/setup_env.sh
./scripts/setup_env.sh
```

### Пошаговая ручная установка и проверка

1. **Проверка и обновление Julia (через официальный менеджер `juliaup`):**
   ```bash
   # Если juliaup не установлен:
   curl -fsSL https://julialang.org | sh -s -- -y
   export PATH="HOME/.juliaup/bin:PATH"

   # Обновление до последнего стабильного релиза и проверка версии:
   juliaup update release
   juliaup default release
   julia --version
   ```

2. **Установка пакетов Julia в изолированное окружение проекта:**
   ```bash
   julia --project=. -e '
     using Pkg;
     Pkg.activate(".");
     Pkg.add(["Pluto", "PlutoUI", "PlotlyJS", "LaTeXStrings", "StatsBase"]);
     Pkg.instantiate();
     Pkg.precompile();
   '
   ```

3. **Проверка Python (требуется Python ≥ 3.11) и установка зависимостей:**
   ```bash
   python3 --version
   python3 -m venv .venv
   source .venv/bin/activate   # Для Windows: .venv\Scripts\activate
   pip install --upgrade pip setuptools wheel
   pip install --upgrade numpy scipy plotly kaleido jupyter
   ```

---

## 3. Запуск интерактивных сцен и публикация на GitHub Pages

1. **Запуск сервера Pluto.jl:**
   ```bash
   julia --project=. -e 'using Pluto; Pluto.run()'
   ```
2. Откройте в браузере любой блокнот из папки `notebooks/` (например, `notebooks/01a_transverse_filamentation.jl`).
3. **Экспорт в автономный `.html` для GitHub Pages / GitLab Pages:**
   * В правом верхнем углу открытого блокнота Pluto нажмите кнопку **Export** (значок экспорта) $\rightarrow$ **Static HTML**.
   * Сохраните файл в директорию `docs/` (например, `docs/scene_01a.html`) — все графики `PlotlyJS` и состояния виджетов вшиваются внутрь файла и работают без интернета и без запущенного сервера Julia.
