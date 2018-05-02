## Background Notes
- it was the pioneering work of Bela Julesz on texture discrimination [12] that paved the way for the development of the field Texture analysis and synthesis.
  > - two texture images will be perceived by human observers to be the same if some appropriate statistics of these images match. 
  > - This indicates two main tasks:    
  >   - picking the right set of statistics to match   
  >   - finding an algorithm that matches them.    
- Heeger and Bergen [10] proposed to analyze texture in terms of histograms of filter responses at multiple scales and orientations.
  > - the histograms measure marginal, not joint, statistics they do not capture important relationships across scales and orientations.
  > - the algorithm fails for more structured textures.

- Approaches. 
  > - texture is synthesized by taking a **random noise image** and **coercing** it to have the same relevant statistics as in the input image.
  > - An opposite approach is to start with an **input image** and **randomize** it in such a way that only the statistics to be matched are preserved.
  > - Xu el.al. [21], propose a much simpler approach yielding similar or better results. That is to take random **square blocks** from the input texture and place them randomly onto the synthesized texture.
  >   - this technique will fail for highly structured patterns ( a chess board) due to boundary inconsistencies.

- Enforcing statistics globally is a difficult task.
  > - A easier problem is to enforce statistics locally, one pixel at a time. Efros and Leung [6] developed a simple method of “growing” texture using non-parametric sampling.
  > - The conditional distribution of each pixel given all its neighbors synthesized so far is estimated by searching the sample image and finding all similar neighborhoods.
  > - The algorithm produces good results for a wide range of textures, but is excruciatingly slow

- "one-pixel-at-a-time" synthesis algorithms  
  > - for most complex textures very few pixels actually have a choice of values that can be assigned to them.
  > - During the synthesis process most pixels have their values totally determined by what has been synthesized so far.
  > - This means that a lot of searching work is waisted on pixels that already “know their fate”. 
  > - It seems the unit of synthesis should be something more than a single pixel, a “patch” perhaps.

## Texture Synthesis
- the process of texture synthesis would be
  > - akin to putting together a jigsaw puzzle
  > - quilting together the patches, making sure they all fit together
  > - Determining precisely what are the patches for a given texture and how they are put together is still an open problem

## Texture Transfer
- For texture transfer, image being synthesized must respect two independent constraints:
  > - the output are legitimate, synthesized examples of the source texture.
  > - the correspondence image mapping is respected.
- a times the block overlap matching error plus (1 - a) times the squared error between the correspondence map pixels within the source texture block and those at the current target image position.


---
- [Image Quilting for Texture Synthesis and Transfer](http://graphics.cs.cmu.edu/people/efros/research/quilting/quilting.pdf)