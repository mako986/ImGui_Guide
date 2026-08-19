# Dear ImGui C++ DirectX 11 Base Tutorial

Этот туториал объясняет, как создавать и настраивать пользовательский интерфейс на базе готового шаблона Win32 и DirectX 11 с использованием библиотеки Dear ImGui.

---
## 1. Вы можете скачать у меня репозиторий с базовым кодом ImGui
Вот его ссылка https://github.com/mako986/Desktop-Application-ImGui-Template-Visual-Studio
## 2. Структура главного цикла

Вся логика рендеринга и обработки событий выполняется внутри бесконечного цикла. Каждый кадр начинается с инициализации кадров ImGui, отрисовки интерфейса и вывода через DirectX 11.

Пример реализации главного цикла приложения:

```
bool done = false;
while (!done)
{
    MSG msg;
    while (PeekMessage(&msg, nullptr, 0U, 0U, PM_REMOVE))
    {
        TranslateMessage(&msg);
        DispatchMessage(&msg);
        if (msg.message == WM_QUIT)
            done = true;
    }
    if (done)
        break;

    ImGui_ImplDX11_NewFrame();
    ImGui_ImplWin32_NewFrame();
    ImGui::NewFrame();

    // Здесь размещается логика пользовательского интерфейса

    ImGui::Render();
    const float clear_color[4] = { 0.0f, 0.0f, 0.0f, 1.00f };
    g_pd3dDeviceContext->OMSetRenderTargets(1, &g_mainRenderTargetView, nullptr);
    g_pd3dDeviceContext->ClearRenderTargetView(g_mainRenderTargetView, clear_color);

    ImGui_ImplDX11_RenderDrawData(ImGui::GetDrawData());
    g_pSwapChain->Present(1, 0);
}
```
## 3. Создание окон внутри фонового контейнера
Шаблон использует фоновое невидимое окно (BackgroundWindow) на весь экран, внутри которого можно размещать свои рабочие окна.

Пример создания двух независимых окон (панель управления слева и информационная панель справа):


``` 
// Фоновый контейнер на весь экран
ImGui::SetNextWindowPos(ImVec2(0, 0));
ImGui::SetNextWindowSize(ImVec2(0, 0)); // Автоматический размер под дисплей
ImGuiWindowFlags flags = ImGuiWindowFlags_NoTitleBar | ImGuiWindowFlags_NoResize | ImGuiWindowFlags_NoMove | ImGuiWindowFlags_NoCollapse | ImGuiWindowFlags_NoBringToFrontOnFocus;

ImGui::Begin("BackgroundWindow", nullptr, flags);
{
    // --- ПЕРВОЕ ОКНО (Слева) ---
    ImGui::SetNextWindowPos(ImVec2(30, 30), ImGuiCond_FirstUseEver);
    ImGui::SetNextWindowSize(ImVec2(300, 400), ImGuiCond_FirstUseEver);

    ImGui::Begin("Control Panel##left", nullptr, ImGuiWindowFlags_NoCollapse);
    {
        ImGui::Text("Управление");
        ImGui::Separator();

        static bool toggleFeature = false;
        ImGui::Checkbox("Включить функцию", &toggleFeature);

        static float sliderVal = 50.0f;
        ImGui::SliderFloat("Скорость", &sliderVal, 0.0f, 100.0f);

        if (ImGui::Button("Нажми меня")) {
            // Обработка нажатия
        }
    }
    ImGui::End();

    // --- ВТОРОЕ ОКНО (Справа) ---
    ImGui::SetNextWindowPos(ImVec2(350, 30), ImGuiCond_FirstUseEver);
    ImGui::SetNextWindowSize(ImVec2(300, 400), ImGuiCond_FirstUseEver);

    ImGui::Begin("Information##right", nullptr, ImGuiWindowFlags_NoCollapse);
    {
        ImGui::Text("Информация");
        ImGui::Separator();

        ImGui::TextColored(ImVec4(0.0f, 1.0f, 0.0f, 1.0f), "Статус: OK");

        static char textBuf[128] = "";
        ImGui::InputText("Ввод", textBuf, IM_ARRAYSIZE(textBuf));
    }
    ImGui::End();
}
ImGui::End();
```
## 4. Основные виджеты ImGui
Текст:


```
ImGui::Text("Обычный текст");
ImGui::TextColored(ImVec4(1, 0, 0, 1), "Цветной текст");
ImGui::Separator(); // Линия-разделитель
Кнопки:


if (ImGui::Button("Кнопка")) {
    // Действие при клике
}
```
## Чекбоксы:

```
static bool check = false;
ImGui::Checkbox("Включить", &check);
```
## Слайдеры:


```
static float value = 10.0f;
ImGui::SliderFloat("Значение", &value, 0.0f, 100.0f);
```
## 5. Важные правила разработки
Использование static: Так как ImGui перерисовывает интерфейс каждый кадр, переменные для элементов управления должны иметь модификатор static, чтобы сохранять состояние между итерациями.

Уникальные ID (##): При создании нескольких одинаковых названий окон или элементов используйте скрытые идентификаторы через ## (например, "Menu##1"), чтобы избежать конфликтов в ImGui.

Закрытие окон: Каждый вызов ImGui::Begin() строго должен сопровождаться соответствующим вызовом ImGui::End().
