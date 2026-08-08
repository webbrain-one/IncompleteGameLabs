

# IncompleteGameLabs

A collection of educational game development laboratories designed to teach core programming concepts using the **Microsoft XNA Framework** and **C#**. Each lab focuses on a specific game development topic, providing both incomplete templates for hands-on practice and complete reference implementations.

## 📚 Labs Overview

| Lab | Topic | Description |
|-----|-------|-------------|
| **Lab 1** | Animated Sprites | Sprite sheet animation, frame cycling, timing logic, and grid-based character movement. |
| **Lab 2** | Collision Detection | Axis-aligned bounding boxes (AABB), rotational transforms, and pixel-perfect collision algorithms. |
| **Lab 3** | Steering Behaviors | Implementation of the `Seek` behavior for autonomous entity movement. |
| **Lab 4** | Wandering | Advanced steering behaviors for generating organic, random wandering patterns. |
| **Lab 5** | A* Pathfinding | Grid-based navigation using the A* algorithm, including open/closed lists, G/H/F scoring, and path reconstruction. |
| **Lab 6** | Camera Systems | 2D camera transformation matrices supporting translation, rotation, and zoom relative to a viewport. |
| **Lab 7** | Particle Effects | Integration of the Project Mercury particle library, runtime emission, and XML-based effect configuration. |

## 🛠 Prerequisites & Installation

These projects were developed for the legacy **XNA 4.0** framework. To build and run them, you will need:

- **Windows** operating system
- **Visual Studio** (2010 or 2012 recommended for native XNA project template support)
- **Microsoft XNA Framework 4.0 Redistributable** ([Download](https://www.microsoft.com/en-us/download/details.aspx?id=20914))

## 🚀 Usage

1. Clone the repository:
   ```bash
   git clone https://github.com/Andrea/IncompleteGameLabs.git
   cd IncompleteGameLabs
   ```
2. Open the Visual Studio solution (`.sln`) file.
3. Navigate to your desired `Lab#` directory in the Solution Explorer.
4. **For learning:** Start with the `...Incomplete` folder. The code contains `// TODO` comments guiding you through the implementation steps.
5. **For reference:** Check the `...Complete` or `...Lab` folders to compare your work against the finished solution.
6. Press `F5` (or Build > Start Debugging) to run the lab in the XNA debug window.

## 📝 Notes

- All labs are written in **C#** and utilize `Microsoft.Xna.Framework` for graphics, input, and the core game loop (`Initialize`, `LoadContent`, `Update`, `Draw`).
- The repository is structured as a tutorial/course resource. Incomplete files are intentionally stripped of core logic to encourage active learning.
- Lab 7 references the **Project Mercury** library for particle generation. Ensure the `ProjectMercury` assembly is correctly linked in your project references if redistributing or modifying.
- Assembly metadata indicates original development between 2011–2012. Modern .NET runtimes will not natively support XNA; legacy tooling or the XNA Redistributable is required for execution.
