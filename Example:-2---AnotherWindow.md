# IrrIMGUI Examples
## Example 2 - Another Window

The second example shows how to create a second window with elements, that control the behaviour of the Irrlicht scene. The full source code can be found in the file [examples/02.AnotherWindow/main.cpp](https://github.com/ZahlGraf/IrrIMGUI/blob/master/examples/02.AnotherWindow/main.cpp). In this description we will not look further at the Irrlicht and IMGUI initialization, but we will concentrate on the new elements compared to the first example. 

* **Settings the initial position and size of Windows:** When creating a new window, it will be drawn at the top left edge of the Irrlicht render screen. Furthermore a new window will have a size that is dependent on the content of this window. Nevertheless there are possibilities to overwrite the default position and size. For that use the functions `ImGui::SetNextWindowPos(ImVec2 Position)` and `ImGui::SetNextWindowSize(ImVec2 Size)`. Call these functions directly before creating the new window with `ImGui::Begin("New Window")`.
<br><br>
However this will set the size and position of the window every time these functions are called from the main-loop. This means also, that the position and size is reset every frame, so you can not move and resize the windows anymore. To prevent such a behaviour you simply need to take care, these the size- and position-functions are performed just a single time in the first frame. Use for this a boolean that is only true in the first execution of the main-loop.

```cpp
// Irrlicht and IMGUI initialization...

bool IsFirstLoop = true;

  while(pDevice->run())
  {
    pDriver->beginScene(true, true, irr::video::SColor(255,100,101,140));

    GUI.startGUI();

    if (IsFirstLoop)
    {
      ImGui::SetNextWindowPos(ImVec2(20.0f, 200.0f));
      ImGui::SetNextWindowSize(ImVec2(600.0f, 100.0f));
    }
    ImGui::Begin("Control Interface", NULL, ImGuiWindowFlags_ShowBorders);
    
    // create window content here ...

    ImGui::End();

    pSceneManager->drawAll();
    GUI.drawAll();

    pDriver->endScene();

    IsFirstLoop = false;
  }

```



