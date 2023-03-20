1. Fork the repo.
2. Download the [Qt Installer](https://www.qt.io/download-qt-installer).
3. Launch and log in to the installer (if you don't have an account with Qt, make one using the "Sign Up" link).
4. Once you get to the "Installation Folder" page, select "Custom installation".
5. On the "Select Components" page, make sure to select:
   * Qt -> Developer and Designer Tools -> Qt Design Studio 4.0.0
   * Qt -> Qt 5.15.2 -> MSVC 2019 64-Bit
   * Qt -> Developer and Designer Tools -> Qt Creator 9.0.2
   * Qt -> Developer and Designer Tools -> Qt Creator 9.0.2 CDB Debugger Support
   * Qt -> Developer and Designer Tools -> Debugging Tools for Windows
   * Qt -> Developer and Designer Tools -> CMake 3.24.2
   * Note: Menu layout and versions may differ; these were the ones available last I checked the installer (20/03/2023).
6. Finish the installation process.
7. Open the "NifSkope.pro" using Qt Creator.
8. Set it up for MSVC 2019 64-bit (just check the box and click "Configure Project")
9. In the bottom left of the window is a monitor icon that says "Debug" below it. Click the monitor and set it to "Release".
10. Click the hammer in the bottom left and enjoy.