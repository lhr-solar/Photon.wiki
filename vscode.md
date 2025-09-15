## Visual Studio Code development on Windows

Install the Vulkan SDK for windows
- [lunarg vulkan sdk](https://vulkan.lunarg.com/sdk/home#windows)

Install the Microsoft Visual C++ (MSVC Compiler Toolset)
- https://visualstudio.microsoft.com/vs/features/cplusplus/

Run the following in Powershell as administrator
- `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser`
---
To begin development, run the Developer Command Prompt for VS

<img width="512" height="200" alt="image" src="https://github.com/user-attachments/assets/60f37ee9-fbd8-4a20-8194-911e6d15e644" />

Run `code` from the open terminal

Ensure you have [git](https://git-scm.com/downloads/win) installed

Clone the Git Repository from within VS code with the link:
https://github.com/lhr-solar/Photon

Obtain the following Visual Studio extensions
- C/C++

Run the following line from powershell within VS Code to build

`.\winBuild.ps1`