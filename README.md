# OpenGL_Stuff
Just a repo for setting up freeGLUT and testing OpenGL apps.  
It's a pain to setup its dev env so here's a barebones setup.

![preview.png](preview.png)

## Setup
1. GNU make and build tools: `sudo apt install build-essential libxmu-dev libxi-dev libgl-dev binutils`
2. GLEW packages: `sudo apt install glew-utils libglew2.2 libglewmx-dev libglewmx1.13`
3. freeGLUT: `sudo apt install freeglut3-dev freeglut3`
4. mesa-common-dev: `sudo apt install mesa-common-dev`

## Compile and Run
1. `g++ YOUR_PROGRAM.cpp -lglut -lGL -lGLU -o YOUR_PROGRAM_NAME`
2. `./YOUR_PROGRAM`

# Credits
Examples: https://cs.lmu.edu/~ray/notes/openglexamples/  
Setup: https://www.wikihow.com/Install-Mesa-(OpenGL)-on-Linux-Mint