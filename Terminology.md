Various terms are used to describe the different processes of working with OpenGL, and sometimes other graphics API's as well. It can be difficult to understand the various terms, hence this page that helps explain the terms, how they fit into the bigger picture, and how to understand them.

# Input
Input is rather simple as this refers to either keyboard events or mouse movement events. Everything that comes directly from a user via some sort of peripheral, is considered input. Input is not only limited to keyboard and mouse, but might as well be a joystick or a controller, such as an Xbox controller.

# Render loop
The render loop is defined as a loop that continuously runs throughout the application life cycle, in which rendering of objects happen. A simple render loop would look like this:

```cpp
while(!glfwWindowShouldClose(window))
{
    // input
    processInput(window);

    // rendering commands here
    ...

    // check and call events and swap the buffers
    glfwPollEvents();
    glfwSwapBuffers(window);
}
```

# Graphics pipeline
In OpenGL everything is in 3D space, but the screen or window is a 2D array of pixels so a large part of OpenGL's work is about transforming all 3D coordinates to 2D pixels that fit on your screen. The process of transforming 3D coordinates to 2D pixels is managed by the graphics pipeline of OpenGL. The graphics pipeline can be divided into two large parts: the first transforms your 3D coordinates into 2D coordinates and the second part transforms the 2D coordinates into actual colored pixels. In this chapter we'll briefly discuss the graphics pipeline and how we can use it to our advantage to create fancy pixels.

The graphics pipeline takes as input a set of 3D coordinates and transforms these to colored 2D pixels on your screen. The graphics pipeline can be divided into several steps where each step requires the output of the previous step as its input. All of these steps are highly specialized (they have one specific function) and can easily be executed in parallel. Because of their parallel nature, graphics cards of today have thousands of small processing cores to quickly process your data within the graphics pipeline. The processing cores run small programs on the GPU for each step of the pipeline. These small programs are called shaders.

Some of these shaders are configurable by the developer which allows us to write our own shaders to replace the existing default shaders. This gives us much more fine-grained control over specific parts of the pipeline and because they run on the GPU, they can also save us valuable CPU time. Shaders are written in the OpenGL Shading Language (GLSL).

![pipeline](https://github.com/user-attachments/assets/88c0eb72-bc12-4368-b803-5b23c2178583)

# Depth testing
Depth testing is used to calculate whether some object is in front of another object. Imagine drawing 2 objects onto the scene, one in front of the other. By default, depth testing is enabled, thus the object that is rendered last, overrides whatever fragments have already been rendered. All this boils down to, is that the rendering order matters whenever speaking of 3D perspective, unless depth testing is enabled.

Depths testing is used to correctly render the objects based on their distance to the camera (_which object is in front of which and should block_) without having to think about the rendering order of objects.

The best explanation I've been able to find is by GetIntoGameDev on YouTube. The video explanation can be found at the below YouTube link.

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/KLFT6oXkmvo/0.jpg)](https://youtu.be/KLFT6oXkmvo?si=Iz9yMHvRbP8qCw43&t=193)

Depth testing is enabled with OpenGL using the following code (_GLAD_):

```cpp
glEnable(GL_DEPTH_TEST);
```

With depth testing enabled, remember to clear the depth buffer on each render cycle:

```cpp
glClear(GL_DEPTH_BUFFER_BIT);
```