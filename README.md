# Dear ImGui C++ DirectX 11 Base Tutorial

Этот туториал объясняет, как создавать и настраивать пользовательский интерфейс на базе готового шаблона Win32 и DirectX 11 с использованием библиотеки Dear ImGui.

---

## 1. Структура главного цикла

Вся логика рендеринга и обработки событий выполняется внутри бесконечного цикла `while (!done)`. Каждый кадр начинается с инициализации кадров ImGui, отрисовки интерфейса и вывода через DirectX 11:

```cpp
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

    // Обновление размеров буферов при изменении окна...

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
