## Notes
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


---
- [Image Quilting for Texture Synthesis and Transfer](http://graphics.cs.cmu.edu/people/efros/research/quilting/quilting.pdf)