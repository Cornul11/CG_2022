# CG_2022

Assignments for the Computer Graphics course at the University of Groningen: two raytracers and two OpenGL apps, all in C++.

| Folder | What it does |
|---|---|
| `Plamadeala_Savin_Raytracing_1` | Spheres, triangles, quads and meshes with Phong lighting |
| `Plamadeala_Savin_Raytracing_2` | Adds shadows, reflection, refraction, anti-aliasing and textures |
| `Plamadeala_Savin_OpenGL_1` | Draws a cube, a pyramid and a sphere that you can rotate and scale |
| `Plamadeala_Savin_OpenGL_2` | Lights a textured cat with Phong, Gouraud, normal and z-buffer shaders |

| OpenGL 1 | OpenGL 2 | Raytracing 2 |
|---|---|---|
| ![Pyramid, sphere and cube](docs/opengl1.png) | ![Textured cat with Phong lighting](docs/opengl2.png) | ![Lit spheres with shadows](docs/raytracing2.png) |

## Build on Windows

You need CMake and the Visual Studio 2022 Build Tools with the C++ tools. Run all commands in PowerShell from the root of the repo.

### OpenGL

These two also need Qt 6. Version 6.8.3 works, and you can install it with [aqtinstall](https://github.com/miurahr/aqtinstall):

```powershell
python -m pip install aqtinstall
python -m aqt install-qt windows desktop 6.8.3 win64_msvc2022_64 -O C:\Qt
```

Then build and run:

```powershell
$env:PATH = "C:\Qt\6.8.3\msvc2022_64\bin;$env:PATH"
cmake -S Plamadeala_Savin_OpenGL_2\Code -B build-gl2 -G "Visual Studio 17 2022" -A x64 "-DCMAKE_PREFIX_PATH=C:\Qt\6.8.3\msvc2022_64"
cmake --build build-gl2 --config Release
.\build-gl2\Release\Code.exe
```

Set `PATH` again in each new terminal, or Windows will not find the Qt DLLs. For the first app, use `OpenGL_1` and `build-gl1`.

### Raytracers

```powershell
cmake -S Plamadeala_Savin_Raytracing_2 -B build-rt2 -G "Visual Studio 17 2022" -A x64 "-DCMAKE_POLICY_VERSION_MINIMUM=3.5" "-DCMAKE_CXX_FLAGS_RELEASE=-O2 -EHsc -permissive-"
cmake --build build-rt2 --config Release
.\build-rt2\Release\ray.exe Plamadeala_Savin_Raytracing_2\Scenes\4_anti-aliasing\1.json out.png
```

CMake 4 needs the `CMAKE_POLICY_VERSION_MINIMUM` flag, and MSVC needs `-permissive-`. Scenes with meshes or textures load their files from `..\models` and `..\textures`, so run `ray.exe` from the raytracer's `Scenes` folder for those. The two texture scenes also need an `earthmap1k.png` in `Plamadeala_Savin_Raytracing_2\textures`, which is not in the repo.

For the first raytracer, use `Raytracing_1` and `build-rt1`.

The [raytracer README](Plamadeala_Savin_Raytracing_2/README.md) describes the scene files and the source.
