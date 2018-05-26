## Background & History
- **Patch-based sampling** methods have become a popular tool for image and video synthesis and analysis.
  > - Efros and Leung [1999] introduced a simple **non-parametric texture synthesis** method that outperformed many previous **model based** methods by sampling patches from a texture example and pasting them in the synthesized image.
  > - Wexler et al. [2007] formulated the completion problem as a global optimization, thus obtaining more globally consistent completions of large missing regions. 
  > - This iterative multi-scale optimization algorithm repeatedly searches for nearest neighbor patches for all hole pixels in parallel.
  > - The high synthesis quality of patch optimization methods comes at the expense of **more search iterations**, which is the clear complexity bottleneck in all of these methods.
  > - Various speedups for this search have been proposed, generally involving tree structures such as TSVQ [Wei and Levoy
2000], kd-trees [Hertzmann et al. 2001; Wexler et al. 2007; Kopfet al. 2007], and VP-trees [Kumar et al. 2008]
  > -  approximate search is often used in conjunction with dimensionality reduction techniques such as PCA.
  > -  Ashikhmin [2001] proposed a local propagation technique exploiting local coherence in the synthesis process by limiting the search space for a patch to **the source locations of its neighbors** in the exemplar texture.

- Application Category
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

# Patch Match Contribution
- a fast randomized approximation algorithm for computing the nearest-neighbor field between two disjoint image regions
- [algorithm demo]()

# Editing Tool Background
-  bidirectional similarity synthesis approach
   > - This method is based on a bidirectional distance measure between pairs of images: the source (input) image S and a target (output) image T.     
- The measure consists of two terms   
  > 1. The **completeness term** ensures that the output image contains as much visual information from the input as possible and therefore is a good summary. 
  > 1. The coherence term ensures that the output is coherent w.r.t. the input and that new visual structures (artifacts) are penalized.


## Refrence
- [PatchMatch: A Randomized Correspondence Algorithm for Structural Image Editing pdf](http://gfx.cs.princeton.edu/pubs/Barnes_2009_PAR/patchmatch.pdf) SIGGRAPH 2009, Connelly Barnes, Eli Shechtman, Adam Finkelstein, Dan B Goldman
- [homepage for PatchMatch](http://gfx.cs.princeton.edu/pubs/Barnes_2009_PAR/index.php)
- [Alexei (Alyosha) Efros Homepage](https://people.eecs.berkeley.edu/~efros/)
- [bidirectionalsimilarity.wiki@imagestack](https://code.google.com/archive/p/imagestack/wikis/bidirectionalsimilarity.wiki)
- [ImageStack@github](https://github.com/abadams/ImageStack)