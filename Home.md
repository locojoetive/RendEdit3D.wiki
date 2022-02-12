## 1. Why this Wiki?

I will use this page to document the requirements and development process of the project.

I hope this is helpful to you.

Requirement Sheet
Johannes Michael edited this page 1 minute ago · 1 revision


## 2. Requirements

### 2.1. Target System

This project is a C++ project created with Visual Studio 2022 Community.
I use the default VS 2022 setup targeting an x64 architecture.

### 2.2. Features

This project is supposed to have the following features:

1. Load and display 3D models.
2. Load and apply a given texture to the model
3. Support user inputs to rotate around and zoom into the model
4. Support user inputs to change the pivot of the camera's rotation

Additional Features may be:

1. Load multiple models with their respective textures
2. Including a light source

## 3. Packages

### 3.1. Additional Includes
- [ImGUI 1.8.7](https://github.com/ocornut/imgui)

### 3.2. External Packages
- [GLFW 3.3.6](https://github.com/glfw/glfw/releases)
- [Glad](https://glad.dav1d.de/)

### 3.3. Libs
- glfw3.lib (from GLFW source)
- opengl32.lib (included in Windows OS)

This is it for now.
