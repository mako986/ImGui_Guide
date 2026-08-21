# 🚀 Туториал: Dear ImGui + C++ + DirectX 11 (Шаг за шагом)
Если ты хочешь быстро поднять интерфейс на базе готового шаблона, можешь использовать репозиторий:
🔗 [Desktop-Application-ImGui-Template-Visual-Studio](https://github.com/mako986/Desktop-Application-ImGui-Template-Visual-Studio)

## 1. Как устроен главный цикл (Main Loop)?
В ImGui нет привычных «событий по клику», которые вызывают функцию сами. Интерфейс рисуется каждый кадр заново.

Весь процесс в бесконечном цикле выглядит так:

Обрабатываем системные сообщения Windows (клики, закрытие окна).

Объявляем новый кадр для ImGui и бэкендов (Win32 и DirectX 11).

Рисуем элементы интерфейса.

Рендерим всё это добро на экран через DirectX 11.

```
bool done = false;
while (!done)
{
    // 1. Обработка очереди сообщений Windows
    MSG msg;
    while (PeekMessage(&msg, nullptr, 0U, 0U, PM_REMOVE))
    {
        TranslateMessage(&msg);
        DispatchMessage(&msg);
        if (msg.message == WM_QUIT)
            done = true;
    }
    if (done) break;

    // 2. Сигнализируем ImGui о начале нового кадра
    ImGui_ImplDX11_NewFrame();
    ImGui_ImplWin32_NewFrame();
    ImGui::NewFrame();

    // ==========================================
    // ТВОЙ КОД ИНТЕРФЕЙСА ПИШЕТСЯ ЗДЕСЬ
    // ==========================================

    // 3. Отрисовка
    ImGui::Render();
    const float clear_color[4] = { 0.1f, 0.1f, 0.1f, 1.00f }; // Цвет фона
    g_pd3dDeviceContext->OMSetRenderTargets(1, &g_mainRenderTargetView, nullptr);
    g_pd3dDeviceContext->ClearRenderTargetView(g_mainRenderTargetView, clear_color);

    ImGui_ImplDX11_RenderDrawData(ImGui::GetDrawData());
    
    // (Опционально) Если включены мульти-окна (Multi-Viewports) в новых версиях:
    // ImGui::UpdatePlatformWindows();
    // ImGui::RenderPlatformWindowsDefault();

    g_pSwapChain->Present(1, 0); // Вывод на экран (VSync включен)
}
```
## 2. Архитектура окон: Фоновый контейнер и дочерние панели
Часто для кастомных оверлеев или тулзов делают невидимое фоновое окно на весь экран, внутри которого располагаются остальные рабочие панели.

Вот пример создания красивой структуры с двумя вкладками/панелями:

```
// Настройка фонового невидимого окна на весь экран
ImGui::SetNextWindowPos(ImVec2(0, 0));
ImGui::SetNextWindowSize(ImGui::GetIO().DisplaySize); // Авто-размер под текущий экран
ImGuiWindowFlags bg_flags = ImGuiWindowFlags_NoTitleBar | ImGuiWindowFlags_NoResize | 
                            ImGuiWindowFlags_NoMove | ImGuiWindowFlags_NoCollapse | 
                            ImGuiWindowFlags_NoBringToFrontOnFocus | ImGuiWindowFlags_NoBackground;

ImGui::Begin("BackgroundWindow", nullptr, bg_flags);
{
    // --- ОКНО СЛЕВА: Панель управления ---
    ImGui::SetNextWindowPos(ImVec2(30, 30), ImGuiCond_FirstUseEver);
    ImGui::SetNextWindowSize(ImVec2(320, 400), ImGuiCond_FirstUseEver);

    ImGui::Begin("Control Panel##left", nullptr, ImGuiWindowFlags_NoCollapse);
    {
        ImGui::Text("Параметры");
        ImGui::Separator();

        static bool toggleFeature = false;
        ImGui::Checkbox("Включить функцию", &toggleFeature);

        static float sliderVal = 50.0f;
        ImGui::SliderFloat("Скорость", &sliderVal, 0.0f, 100.0f);

        if (ImGui::Button("Применить настройки", ImVec2(-1, 0))) { // Кнопка на всю ширину
            // Логика нажатия
        }
    }
    ImGui::End();

    // --- ОКНО СПРАВА: Инфо-панель ---
    ImGui::SetNextWindowPos(ImVec2(370, 30), ImGuiCond_FirstUseEver);
    ImGui::SetNextWindowSize(ImVec2(320, 400), ImGuiCond_FirstUseEver);

    ImGui::Begin("Information##right", nullptr, ImGuiWindowFlags_NoCollapse);
    {
        ImGui::Text("Лог работы");
        ImGui::Separator();

        ImGui::TextColored(ImVec4(0.0f, 1.0f, 0.0f, 1.0f), "[STATUS]: Работает стабильно");

        static char textBuf[128] = "Привет, мир!";
        ImGui::InputText("Текст", textBuf, IM_ARRAYSIZE(textBuf));
    }
    ImGui::End();
}
ImGui::End();
```
## 3. Основные элементы управления (Виджеты)
Современный набор базовых элементов, которые используются в 90% случаев:

## Текст:

```
ImGui::Text("Обычный текст");
ImGui::TextColored(ImVec4(1, 0.5f, 0, 1), "Оранжевый текст статуса");
ImGui::Separator(); // Горизонтальная линия
```
## Кнопки:

```
if (ImGui::Button("Кнопка")) {
    // Сработает ровно в момент клика левой кнопкой мыши
}
```
## Чекбоксы:

```
static bool checkState = false;
ImGui::Checkbox("Активировать модуль", &checkState);
```
## Слайдеры (числовые значения):

```
static float volume = 75.0f;
ImGui::SliderFloat("Громкость", &volume, 0.0f, 100.0f);

static int count = 5;
ImGui::SliderInt("Количество", &count, 1, 10);
```
## 4. Золотые правила разработки на Dear ImGui
Модификатор static — твой лучший друг.
Так как интерфейс пересоздается каждый кадр, обычная локальная переменная внутри функции сбрасывалась бы до нуля на следующей итерации. Ключевое слово static сохраняет значение переменной между кадрами.

Уникальные ID через ##.
Если ты хочешь создать две разные кнопки с одинаковым текстом "Клик", ImGui запутается. Чтобы этого избежать, добавляй скрытый идентификатор через два знака хэша: "Клик##btn1" и "Клик##btn2". Пользователь увидит просто «Клик», но для ImGui это будут абсолютно разные элементы.

Строгая пара Begin / End.
Каждый вызов ImGui::Begin() (для окон) или ImGui::BeginChild() обязан заканчиваться вызовом ImGui::End(). Если забыть закрыть окно, интерфейс сломается, а приложение может вылететь с ошибкой валидации стека ImGui.
