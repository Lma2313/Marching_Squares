# Marching Squares on Perlin noise

A small personal Unity (C#) project that implements the 2D marching squares algorithm on a Perlin-noise field. Hobby project.

## What it does

* Samples Unity's `Mathf.PerlinNoise` on a 71 x 41 grid.
* For every grid cell, compares its four corners with the 0.5 threshold, builds a 4-bit case index (16 cases) and draws the corresponding iso-line segments. Each crossing is placed by linear interpolation along the cell edge.
* Redraws the contour every 0.1 s.

## Controls

* Arrow keys / WASD (Unity's default Horizontal and Vertical axes): move through the noise field.
* Q / E: change the scale of the drawn contour (`Resolution`).

## Run it

Made with Unity 2022.3.19f1. Open the project folder from Unity Hub, open `Assets/Scenes/SampleScene.unity` and press Play.

The contour is drawn with `Debug.DrawLine`, so it is visible in the Scene view (or in the Game view with Gizmos enabled) inside the Unity Editor, not in a standalone build.
