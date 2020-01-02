Geometry masking, or translucent material, is a commonly available feature in real-time rendering, which could easily be implemented by discarding pixels in pixel shader. It greatly reduces the requirement of the complexity of geometries in certain scenes, like forests.

Given the extra simplicity gained in geometry detail, offline renderer also provides similar features. In order to support this feature, the followings are questions of my interest.
- How to make part of geometry transparent?
- Is there support for semi-transparent by blending the 'masking' feature with other materials if the feature is implemented in the form of a material?
- If semi-transparent is supported, how is ray attenuated when traveling through transparent materials? How expensive is it?
- Is it possible to use this feature as the wrapping geometry of volumes?
- How does supporting this feature affect SIMD intersection algorithm?

I investigated the solution of this feature in two different renderers, PBRT, and Cycles.

# PBRT's implementation

PBRT(3rd)'s implementation is a bit simpler comparing with Cycles. It only supports transparency without semi-transparency support, which is not quite a limitation to me since semi-transparent material can be simulated with other material types. The way it solves the problem is by adding another filtering in the intersection algorithm so that the rest of the system doesn't even know there could be an intersection if it is transparent. The obvious advantage of this implementation is that the way it works is transparent to the rest of the system, neither the lighting or the shadowing algorithm needs to be changed to support masking. The cache is two folds
- There is no semi-transparent support.
- It can't be used as geometric boundaries of volumes. PBRT uses a special material, which is nullptr, as an indication of geometric boundaries of volumes. It does introduce a bit of extra complexity here since this could also be handled similarly by the transparent solution too. But not in the way PBRT solves it.

There is no SIMD implementation in PBRT third edition so far. However, if there is such an extension, which I won't be surprised to see in the future, the above solution will inevitably introduce some corner case handling during resolving intersections. That said, every time we detect a nearest intersection among four/eight intersections, we need to check whether it is transparent or not. If it is transparent, we need to keep finding the next nearest one and keep doing it until we find a valid intersection. This will drag down the performance in case of transparent materials. But what is more important is whether it will do the same if there is no transparent material. I think the answer would be negative since modern CPU architecture is really good at branch prediction. If there is no execution of the other branch that handles transparent, the extra cost could be very minimal.

# Cycles' implementation
to be finished.