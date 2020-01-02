Geometry masking, or translucent material, is a commonly available feature in real-time rendering, which could easily be implemented by discarding pixels in pixel shader. It greatly reduces the requirement of the complexity of geometries in certain scenes, like forests.

Given the extra simplicity gained in geometry detail, offline renderer also provides similar features. In order to support this feature, the followings are questions of my interest.
- How to make part of geometry transparent?
- Is there support for semi-transparent by blending the 'masking' feature with other materials if the feature is implemented in the form of a material?
- If semi-transparent is supported, how is ray attenuated when traveling through transparent materials? How expensive is it?
- Is it possible to use this feature as the wrapping geometry of volumes?
- How does supporting this feature affect SIMD intersection algorithm?

I investigated the solution of this feature in two different renderers, PBRT, and Cycles.