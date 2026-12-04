# Ray Tracing in C++

A small C++ ray tracer with diffuse materials, fuzzy metal reflections, and antialiasing. Built while working through [Ray Tracing in One Weekend](https://raytracing.github.io/books/RayTracingInOneWeekend.html).

![A matte blue sphere between two metal spheres with blurred reflections](docs/scene.png)

*Silver metal (`fuzz = 0.3`) · Matte blue · Gold metal (`fuzz = 1.0`)*

## Build and render

Requires CMake 3.12+ and a C++11 compiler. Run from the repository root.

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build
./build/inOneWeekend > image.ppm
```
