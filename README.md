# Dear ImGui C++ DirectX 11 Base Tutorial

Этот туториал объясняет, как создавать и настраивать пользовательский интерфейс на базе готового шаблона Win32 и DirectX 11 с использованием библиотеки Dear ImGui.

---

## 1. Структура главного цикла

Вся логика рендеринга и обработки событий выполняется внутри бесконечного цикла `while (!done)`. Каждый кадр начинается с инициализации кадров ImGui, отрисовки интерфейса и вывода через DirectX 11.

Пример кода главного цикла:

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

    // === ТВОЙ КОД ИНТЕРФЕЙСА ПИШЕТСЯ ЗДЕСЬ ===

    ImGui::Render();
    const float clear_color[4] = { 0.0f, 0.0f, 0.0f, 1.00f };
    g_pd3dDeviceContext->OMSetRenderTargets(1, &g_mainRenderTargetView, nullptr);
    g_pd3dDeviceContext->ClearRenderTargetView(g_mainRenderTargetView, clear_color);

    ImGui_ImplDX11_RenderDrawData(ImGui::GetDrawData());
    g_pSwapChain->Present(1, 0);
}

---

## 2. Создание окон внутри фонового контейнера

Шаблон использует фоновое невидимое окно (`BackgroundWindow`) на весь экран, внутри которого можно размещать свои рабочие окна. 

Пример создания двух независимых окон (панель управления слева и информационная панель справа):

// Фоновый контейнер на весь экран
ImGui::SetNextWindowPos(ImVec2(0, 0));
ImGui::SetNextWindowSize(ImGui::GetIO().DisplaySize);
ImGuiWindowFlags flags = ImGuiWindowFlags_NoTitleBar | ImGuiWindowFlags_NoResize | ImGuiWindowFlags_NoMove | ImGuiWindowFlags_NoCollapse | ImGuiWindowFlags_NoBringToFrontOnFocus;

ImGui::Begin("BackgroundWindow", nullptr, flags);
{
    // --- ПЕРВОЕ ОКНО (Слева) ---
    ImGui::SetNextWindowPos(ImVec2(30, 30), ImGuiCond_FirstUseEver);
    ImGui::SetNextWindowSize(ImVec2(300, 400), ImGuiCond_FirstUseEver);

    ImGui::Begin("Control Panel##left", nullptr, ImGuiWindowFlags_NoCollapse);
    {
        ImGui::Text("Upravlenie");
        ImGui::Separator();

        static bool toggleFeature = false;
        ImGui::Checkbox("Vklyuchit funkciyu", &toggleFeature);

        static float sliderVal = 50.0f;
        ImGui::SliderFloat("Skorost", &sliderVal, 0.0f, 100.0f);

        if (ImGui::Button("Nazhmi menya")) {
            // Действие при клике
        }
    }
    ImGui::End();

    // --- ВТОРОЕ ОКНО (Справа) ---
    ImGui::SetNextWindowPos(ImVec2(350, 30), ImGuiCond_FirstUseEver);
    ImGui::SetNextWindowSize(ImVec2(300, 400), ImGuiCond_FirstUseEver);

    ImGui::Begin("Information##right", nullptr, ImGuiWindowFlags_NoCollapse);
    {
        ImGui::Text("Informaciya");
        ImGui::Separator();

        ImGui::TextColored(ImVec4(0.0f, 1.0f, 0.0f, 1.0f), "Status: OK");

        static char textBuf[128] = "";
        ImGui::InputText("Vvod", textBuf, IM_ARRAYSIZE(textBuf));
    }
    ImGui::End();
}
ImGui::End();

---

## 3. Основные виджеты ImGui

* Текст:
  ImGui::Text("Обычный текст");
  ImGui::TextColored(ImVec4(1, 0, 0, 1), "Цветной текст");
  ImGui::Separator(); // Линия-разделитель

* Кнопки:
  if (ImGui::Button("Кнопка")) {
      // Код при нажатии
  }

* Чекбоксы:
  static bool check = false;
  ImGui::Checkbox("Включить", &check);

* Слайдеры:
  static float value = 10.0f;
  ImGui::SliderFloat("Значение", &value, 0.0f, 100.0f);

---

## 4. Важные правила разработки

1. Использование `static`: Так как ImGui рисует интерфейс заново каждый кадр, переменные для чекбоксов, слайдеров и полей ввода обязательно должны иметь модификатор `static`, иначе их значения будут сбрасываться до нуля в следующем кадре.
2. Уникальные ID (`##`): Если у тебя несколько окон или элементов с одинаковым названием, добавляй скрытый идентификатор через `##` (например, `"Menu##1"` и `"Menu##2"`), чтобы ImGui их не путал.
3. Закрытие окон: Каждый вызов `ImGui::Begin()` **обязан** заканчиваться вызовом `ImGui::End()`.
