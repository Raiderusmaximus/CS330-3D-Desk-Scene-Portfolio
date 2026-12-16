**Author:** Joseph Villicano  
**University:** Southern New Hampshire University  
**Course:** CS-330 Computational Graphics and Visualization  
**Instructor:** Professor Diesch  
**Date:** December 2026

## Project: Desk Job, Turning My Desk Into a 3D World

For my final project I rebuilt a corner of my own desk in C++ and OpenGL, using photos I took as a reference. The scene includes a cherry wood desktop, a Kurt's Kola energy drink can with a custom label I designed, a collectible CS-330 toy box with my original robot inside behind glass, a pen, and my earbud case. Users can move through the scene with W, A, S, D, Q, and E, look around with the mouse, change speed with the scroll wheel, and switch between perspective and orthographic views with P and O.

### Portfolio Files

- **7-1_FinalProjectMilestones.zip:** the complete Visual Studio project, source code, textures, and the built EXE
- **CS330_7-1_Design_Decisions.docx:** my explanation of the design, navigation, and custom functions behind the scene

## How do I approach designing software?

I start with a real reference and break it into small pieces. For this project I photographed my own desk, then broke each object into five basic primitives: plane, box, cylinder, cone, and sphere. The can became a cylinder body and lid with a rounded tab and a straw, and the pen became a cylinder, a cone, and a sphere. This project helped me build new design skills, such as planning complex objects from simple shapes, designing textures to fit the shape they wrap around, and choosing materials and lighting that match real surfaces, like a matte wood desk next to a shiny metal can. My process followed the course milestones: plan the scene, build one complex object, add navigation, apply textures, and finish with lighting. I also learned to document trade-offs. I kept some objects above the 1,000 triangle guideline because cutting spheres would have cost the rounded detail that makes the scene look like my real desk. In future work I can apply these tactics by breaking large problems into smaller parts, working from a clear reference, and explaining my design decisions so others understand them.

## How do I approach developing programs?

I typed out my code myself so I would understand every line, and I tested after every change. I organized the code into custom functions, such as LoadSceneTextures, SetupSceneLights, RenderCan, RenderPen, and RenderRobot, so each object can be drawn again with one line and reused in another program. I also learned to back up files before changing them, leave header comments explaining what I changed and why, and check a function's signature instead of assuming its argument order. Iteration was a big part of development. A black marble desk hid the black pen, so I went back to cherry wood and used mirrored repeat to hide the seams of a texture that does not tile. The toy box started as a solid shape with the robot standing beside it, so I rebuilt it hollow from thin walls with alpha blended glass in front. My approach also grew across the milestones. Early on I mostly followed the template code, but by the end I was reading the fragment shader itself, where I found that it ignored each light's diffuse and specular color. A two-line fix let my blue accent light actually tint the scene. Instructor feedback also taught me to watch resource management, such as initializing counters before use and releasing textures during cleanup.

## How can computer science help me in reaching my goals?

Computational graphics gave me hands-on practice with the math behind 3D worlds, including vectors, cross products, transformation matrices, camera views, and projection. This connects directly to my linear algebra coursework and my focus on artificial intelligence as I finish my Bachelor of Science in Computer Science. Professionally, these skills support my game development projects, including a learning project in Unreal Engine, and my graphic design work. With my background in nursing, I am also interested in how 3D visualization is used in medical imaging and training, where clear visuals help people understand complex information.

## AI Usage Acknowledgment

Anthropic's Claude was used to help plan and debug code, explain shader and lighting behavior, and organize this reflection. I typed, built, and tested all of the code myself in Visual Studio.

## References

Anthropic. (2026). *Claude (Opus 5.5)* [Large language model]. https://claude.ai

de Vries, J. (n.d.). *Basic lighting*. LearnOpenGL. https://learnopengl.com/Lighting/Basic-Lighting

Phong, B. T. (1975). Illumination for computer generated pictures. *Communications of the ACM, 18*(6), 311–317. https://doi.org/10.1145/360825.360839
