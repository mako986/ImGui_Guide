ПОШАГОВЫЙ ТУТОРИАЛ ПО РАБОТЕ С IMGUI (НА БАЗЕ ВАШЕГО ИХ КОДА)

Этот туториал объясняет, как добавлять свои элементы интерфейса (окна, кнопки, текст, чекбоксы) прямо в ту базу на DirectX 11 и Win32, которую вы используете.

---

1. ГДЕ ПИСАТЬ СВОЙ КОД ИНТЕРФЕЙСА?

Весь интерфейс в вашем коде создается внутри бесконечного цикла:
while (!done) {
    ...
    ImGui_ImplDX11_NewFrame();
    ImGui_ImplWin32_NewFrame();
    ImGui::NewFrame();

    // === ВЫ ПИШИТЕ СВОЙ КОД ЗДЕСЬ ===

    ImGui::Render();
    ...
}

В вашей базе уже есть стандартный контейнер (фоновое окно на весь экран), внутри которого находится `"Main Menu"`:

ImGui::SetNextWindowPos(ImVec2(0, 0));
ImGui::SetNextWindowSize(ImGui::GetIO().DisplaySize);
ImGuiWindowFlags flags = ImGuiWindowFlags_NoTitleBar | ImGuiWindowFlags_NoResize | ImGuiWindowFlags_NoMove | ImGuiWindowFlags_NoCollapse | ImGuiWindowFlags_NoBringToFrontOnFocus;

ImGui::Begin("BackgroundWindow", nullptr, flags);

    // Ваше окно меню находится здесь:
    ImGui::Begin("Main Menu", nullptr, ImGuiWindowFlags_NoCollapse);
    ImGui::Text("Workspace ready.");
    if (ImGui::Button("Action")) {
        // Код при нажатии
    }
    ImGui::End();

ImGui::End();


---

2. КАК СДЕЛАТЬ НЕСКОЛЬКО ОКОН (И РАСПОЛОЖИТЬ ИХ СЛЕВА И СПРАВА)

Чтобы создать отдельное окно, используется пара:
ImGui::Begin("Имя окна", nullptr, флаги);
// Здесь ваши элементы (текст, кнопки)
ImGui::End();

Пример того, как заменить стандартный блок `"Main Menu"` на два аккуратных окна (одно слева, второе справа) внутри фонового окна:

// --- ПЕРВОЕ ОКНО (Слева) ---
ImGui::SetNextWindowPos(ImVec2(20, 20), ImGuiCond_FirstUseEver);
ImGui::SetNextWindowSize(ImVec2(300, 400), ImGuiCond_FirstUseEver);

ImGui::Begin("Left Menu##mako", nullptr, ImGuiWindowFlags_NoCollapse);
{
    ImGui::Text("Panel upravleniya");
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


// --- ВТОРОЕ ОКНО (Правее первого) ---
ImGui::SetNextWindowPos(ImVec2(340, 20), ImGuiCond_FirstUseEver);
ImGui::SetNextWindowSize(ImGui::SetNextWindowSize if needed, ImVec2(300, 400), ImGuiCond_FirstUseEver); // или просто ImVec2(300, 400)

ImGui::Begin("Right Menu##mako", nullptr, ImGuiWindowFlags_NoCollapse);
{
    ImGui::Text("Informaciya i steyt");
    ImGui::Separator();

    ImGui::TextColored(ImVec4(0.0f, 1.0f, 0.0f, 1.0f), "Status: Rabotaet");

    static char textBuf[128] = "";
    ImGui::InputText("Vvod", textBuf, IM_ARRAYSIZE(textBuf));
}
ImGui::End();


---

3. ОСНОВНЫЕ ВИДЖЕТЫ И СИНТАКСИС

* Текст:
  ImGui::Text("Обычный текст");
  ImGui::TextColored(ImVec4(r, g, b, a), "Цветной текст");

* Кнопки:
  if (ImGui::Button("Кнопка")) {
      // Срабатывает в момент клика
  }

* Чекбоксы (обязательно с префиксом static для сохранения состояния):
  static bool check = false;
  ImGui::Checkbox("Чекбокс", &check);

* Слайдеры для чисел:
  static float val = 10.0f;
  ImGui::SliderFloat("Слайдер", &val, 0.0f, 100.0f);


---

4. ВАЖНЫЕ ПРАВИЛА ВАШЕЙ БАЗЫ

1. Не забывайте закрывать окна: каждое `ImGui::Begin` должно заканчиваться вызовом `ImGui::End()`.
2. Уникальные ID: Если вы создаете два окна или две кнопки с одинаковым именем, используйте символ `##` (например, `"Menu##1"` и `"Menu##2"`), чтобы ImGui их различал.
3. Переменные внутри цикла: Всегда используйте ключевое слово `static` для переменных, которые привязаны к чекбоксам, слайдерам и полям ввода, иначе их значение будет сбрасываться каждый кадр (60 раз в секунду).
