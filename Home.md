Welcome to the 3d-Model-Viewer wiki!

# Model Viewer Application

![ScreenShot](https://i.imgur.com/wlTGzj3.png)

The Model Viewer Application is a Qt-based tool designed to facilitate the viewing of 3D models. This application utilizes balsam.exe, a conversion tool provided by Qt, to transform various model formats into a native format that can be easily rendered in Qt applications.

## Features

* Model Loading: Users can load different types of 3D models into the viewer, supporting various formats
* Conversion: The application leverages balsam.exe to convert models into a format compatible with Qt, ensuring efficient rendering and interaction.
* 3D Interaction: Users can interact with models in real-time, allowing for panning, rotating, and zooming to explore the model details.
* User-Friendly Interface: Built using Qt Quick, the application provides a clean and intuitive interface, making it easy to navigate and utilize its features.

## Supported 3D Asset Types

* Wavefront (.obj) 
* COLLADA (.dae)
* FBX (.fbx)
* STL (.stl)
* PLY (.ply)
* GLTF2 (.gltf, .glb)

## Development

The application is structured using C++ for backend processing, while the UI is developed with QML for a responsive and modern user experience. The project has been meticulously organized, utilizing CMake for build management, ensuring compatibility across different environments.

## Links
[Debug Build](https://drive.google.com/file/d/1Snjuzaqs7fF6v182ximAM-mubg_YhE8Y/view?usp=sharing)

[Balsam Tool](https://doc.qt.io/qt-6.7/qtquick3d-tool-balsam.html)

[QT](https://www.qt.io/)
