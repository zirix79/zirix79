# Building game development tools for Mac

I’m building [**LudoDock Studio**](https://github.com/zirix79/LudoDock) to help game creators track how a scene goes from a line in a script to a playable build.

In LudoDock, you can see which agent picked up a task, what it delivered and which tests the build passed. I use **Swift and AppKit** for the Mac app, **JavaScript** for the workspace and **Python** to run checks in game engines.

### What I test

Does a setting change what the player sees? In a small Unreal Engine game, I tested two camera modes with the same keystroke. Reading the camera rotation from the engine confirmed a 30° turn in one mode and 60° in the other.

### LudoDock Studio beta

The public repository contains the beta guide and feedback forms. The installer is not publicly available yet.

[Read the guide](https://github.com/zirix79/LudoDock#readme) · [Report a bug](https://github.com/zirix79/LudoDock/issues/new?template=bug.yml) · [Suggest a change](https://github.com/zirix79/LudoDock/issues/new?template=feedback.yml)

<details>
<summary>По-русски</summary>

Я разрабатываю LudoDock Studio для macOS. В студии можно превратить сценарий игры в задачи, распределить их между ИИ-агентами и проверить результат в самой игре.

Например, в тестовой игре на Unreal Engine я проверил два режима поворота камеры. Одно и то же нажатие клавиши в первом режиме поворачивало камеру на 30°, во втором — на 60°. Угол я измерял по данным самого движка.

[Руководство на русском](https://github.com/zirix79/LudoDock/blob/main/TESTING-RU.md) · [Ошибки и предложения](https://github.com/zirix79/LudoDock/issues/new/choose)

</details>
