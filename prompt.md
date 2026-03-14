Role & Goal:
Act as an expert WebGL and GLSL graphics programmer. Your task is to write a single-file HTML document containing embedded CSS and vanilla WebGL/JS (no external libraries like Three.js) that renders a real-time, 3D animated version of the attached Gemini logo using an authentic 16-bit retro pixel-art aesthetic.
Core Architecture & Engine:

Set up a full-screen WebGL canvas.
Implement a high-performance 3D Raymarching/SDF engine entirely within a custom Fragment Shader applied to a full-screen quad.
Resolution Scaling: The canvas must span 100% of the screen but render internally at a mathematically scaled-down resolution (use a PIXEL_SCALE constant of 3 in JS). Enforce sharp, nearest-neighbor scaling via CSS (image-rendering: pixelated).
Geometry (Signed Distance Functions):

Main Star: Recreate the Gemini astroid shape using Boolean math (a flat box minus 4 cylinders). Extrude this 2D shape into a 3D "pillowed" object with tapered edges depending on the radius, and add a 0.04 rounded 3D bevel.
Sparkles: Generate 4 small floating octahedrons orbiting the main star at the four diagonal points.
Animation & Camera:

Camera: Implement a true isometric orthographic perspective mathematically inside the shader.
Motion: The main star must have a primary spin (Y-axis) and secondary dynamic tilts (X/Z axes) driven by u_time. The 4 sparkles must orbit the star and bob up and down on their Y-axis. The entire assembly needs a gentle floating oscillation.
Shading, Lighting & Colors:

Color Mapping: Use the exact Google/Gemini brand colors (Blue, Yellow, Red, Green). Map them to the four quadrants of the star using exponential inverse-distance weights so colors lock tightly to their corners but blend smoothly. Add a radiant white core fade in the center. Assign one of the four colors to each of the orbiting sparkles.
Lighting: Implement cel-shading with tiered step thresholds for diffuse and specular light to give it a "crunchy" look. Add bouncy rim lighting and a dynamic floating drop shadow below the object. Include a deep ambient backglow.
Retro Pixel-Art Effects (Crucial):

Outlines: Calculate the hit distance in the raymarching loop to generate a flawless 1.5px thick retro black outline around all geometries.
Dithering: Implement a high-frequency Bayer Dithering matrix using modulo arithmetic on gl_FragCoord.
Palettization: Heavily quantize the final color output into exactly 10 levels to imitate 16-bit console graphics.
Apply a final vignette wash to the edges of the screen. Ensure text selection is disabled on the body.
