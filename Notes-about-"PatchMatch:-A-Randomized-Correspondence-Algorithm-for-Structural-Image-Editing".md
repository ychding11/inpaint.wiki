## notes
- **Patch-based sampling** methods have become a popular tool for image and video synthesis and analysis.
  > - Efros and Leung [1999] introduced a simple **non-parametric texture synthesis** method that outperformed many previous **model based **methods by sampling patches from a texture example and pasting them in the synthesized image.
  > - Wexler et al. [2007] formulated the completion problem as a global optimization, thus obtaining more globally consistent completions of large missing regions

- operations
  > - image retargeting allow images to be resized to a new aspect ratio – the computer automatically produces a good likeness of the contents of the original image but with new dimensions.
  > - image completion let a user simply erase an unwanted portion of an image, and the computer automatically synthesizes a fill region that plausibly matches the remainder of the image.
  > - Image reshuffling algorithms make it possible to grab portions of the image and move them around – the computer automatically synthesizes the remainder of the image so as to resemble the original while respecting the moved regions.

- one family of algorithms known loosely as **non-parametric patch sampling** has been shown to perform a range of editing tasks while meeting the criterion – flexibility.
- These methods are based on small (e.g. 7x7) densely sampled patches at multiple scales, and are able to synthesize both texture and complex image structures that qualitatively resemble the input imagery.  we call this class of techniques structural image editing.
- they are far **too slow for interactive** use on all but the smallest images. 

-  **non-parametric patch sampling methods**
   > - The core element of nonparametric patch sampling methodsi a repeated search of all patches in one image region for the most similar patch in another image region.
   > - Approaching this problem with a na¨ıve brute force search is expensive.
   > these tree-based acceleration structures use memory in the order of O(M) 

- a fast randomized approximation algorithm for computing the nearest-neighbor field between two disjoint image regions
- 

## Refrence
- [PatchMatch: A Randomized Correspondence Algorithm for Structural Image Editing pdf](http://gfx.cs.princeton.edu/pubs/Barnes_2009_PAR/patchmatch.pdf) SIGGRAPH 2009, Connelly Barnes, Eli Shechtman, Adam Finkelstein, Dan B Goldman

- [homepage for PatchMatch](http://gfx.cs.princeton.edu/pubs/Barnes_2009_PAR/index.php)