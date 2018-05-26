## Background & History
- **Patch-based sampling** methods have become a popular tool for image and video synthesis and analysis.
  > - Efros and Leung [1999] introduced a simple **non-parametric texture synthesis** method that outperformed many previous **model based** methods by sampling patches from a texture example and pasting them in the synthesized image.
  > - Wexler et al. [2007] formulated the completion problem as a global optimization, thus obtaining more globally consistent completions of large missing regions. 
  > - This iterative multi-scale optimization algorithm repeatedly searches for nearest neighbor patches for all hole pixels in parallel.
  > - The high synthesis quality of patch optimization methods comes at the expense of **more search iterations**, which is the clear complexity bottleneck in all of these methods.
  > - Various speedups for this search have been proposed, generally involving tree structures such as 
      - TSVQ [Wei and Levoy2000]
      - kd-trees [Hertzmann et al. 2001; Wexler et al. 2007; Kopfet al. 2007]
      - VP-trees [Kumar et al. 2008]
  > -  approximate search is often used in conjunction with dimensionality reduction techniques such as PCA.
  > -  Ashikhmin [2001] proposed a local propagation technique exploiting local coherence in the synthesis process by limiting the search space for a patch to **the source locations of its neighbors** in the exemplar texture.

## Application Category of Patch-based sampling
- image retargeting allow images to be resized to a new aspect ratio 
  – computer automatically produces a good likeness of the contents of the original image but with new dimensions.
- image completion let a user simply erase an unwanted portion of an image
  - computer automatically synthesizes a fill region that plausibly matches the remainder of the image.
- Image reshuffling algorithms make it possible to grab portions of the image and move them around 
  – computer automatically synthesizes the remainder of the image so as to resemble the original while respecting the moved regions.

## structural image editing
- These methods are based on small (e.g. 7x7) densely sampled patches at multiple scales
- They are able to synthesize both texture and complex image structures that qualitatively resemble the input imagery
- So this class of techniques are called structural image editing

## **non-parametric patch sampling methods**
- The core element of nonparametric patch sampling method is a repeated search of all patches in one image region for the most similar patch in another image region.
  - Approaching this problem by a naive brute force search is expensive
  - tree-based acceleration structures
- perform a range of editing tasks meeting the flexibility criterion.
- far **too slow for interactive use** on all but the smallest images. 

# Patch Match Contribution
1. a fast randomized approximation algorithm for computing the nearest-neighbor field between two disjoint image regions
2. [algorithm's application demo]()

# Editing Tool Background
## bidirectional similarity synthesis approach
- This method is based on a bidirectional distance measure between pairs of images: 
  - a source (input) image S 
  - a target (output) image T.     
- The measure consists of two terms   
  > 1. The **completeness term** ensures that the output image contains as much visual information from the input as possible and therefore is a good summary. 
  > 1. The coherence term ensures that the output is coherent w.r.t. the input and that new visual structures (artifacts) are penalized.

### implementation in [ImageStack](https://github.com/abadams/ImageStack) 
- `-bidirectionalsimilarity` reconstructs the top image on the stack using patches from the second image on the stack, by enforcing coherence (every patch in the output must look like a patch from the input) and completeness (every patch from the input must be represented somewhere in the output).
- Bidirectional similarity uses patchmatch as the underlying `nearest-neighbour-field algorithm`
- The first argument is a number between zero and one, which trades off between favoring coherence only (at zero), and completeness only (at one).
  - defaults to 0.5. 
- The second arguments specifies the number of iterations that should be performed
  - defaults to five.
- The third argument specifies how many iterations of patchmatch should be performed each time it is run. 
  - defaults to five. 
- It is an implementation of the paper "Summarizing visual data using bidirectional similarity" by Simakov et al. from CVPR 2008. 
- Usage: `ImageStack -load source.jpg -load target.jpg -bidirectional 0.5 -display` 

## Refrence
- [PatchMatch: A Randomized Correspondence Algorithm for Structural Image Editing pdf](http://gfx.cs.princeton.edu/pubs/Barnes_2009_PAR/patchmatch.pdf) SIGGRAPH 2009, Connelly Barnes, Eli Shechtman, Adam Finkelstein, Dan B Goldman
- [homepage for PatchMatch](http://gfx.cs.princeton.edu/pubs/Barnes_2009_PAR/index.php)
- [Alexei (Alyosha) Efros Homepage](https://people.eecs.berkeley.edu/~efros/)
- [bidirectionalsimilarity.wiki@imagestack](https://code.google.com/archive/p/imagestack/wikis/bidirectionalsimilarity.wiki)
- [ImageStack@github](https://github.com/abadams/ImageStack)