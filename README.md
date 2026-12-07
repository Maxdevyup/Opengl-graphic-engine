# Voxel engine OpenGL graphic engine
Displays multiple chunks with different textures (dirt, grass, stone) and some trees,
using a noise algorithm to generate the terrain and the spawn of the trees.
I don't use heavy post-processing technologies; MSAA doesn't work well because of the texture atlas for the blocks and destroys performance (only anisotropic filtering is used).
I use face/occlusion culling to not generate the inner faces, huge perf upgrade.
99% of the code is written by me using [Victor Gordan's tutorials](https://www.youtube.com/@VictorGordan), looking into docs and general YouTubers on how to do it, and also using Gemini to ask some questions.
Only the culling part is vibe coded (sorry, my brain wasn't braining anymore).
Will do other projects related to graphics engineering.
