To support volumetric rendering well in my renderer, it is by no means just figuring out the mathematics in volumetric rendering algorithms, which is mentioned quite well in some documents.
Instead of repeating the mathematics in this wiki, it is more about practical solutions to some engineering problems I'm facing during the development of volumetric rendering features in SORT.

With the following are questions in mind, this wiki is more of an analysis of existed solutions done by other open-source projects, PBRT and Cycles. At the end of this wiki, I will also mention the solutions that SORT chooses.
* How to attach a volume to geometry
* How to attach a volume to camera and light
* What if camera and light doesn't share the same volume
* How to handle the corner cases where area light cross a volume boundary
* What if there is ray leak through a volume with an incorrect volume attached
* How to handle overlapped volumes

## PBRT
PBRT is a well-known ray tracing solution and it is fully open-source. Its solution to the above problems will be briefly mentioned here.

In a nutshell, PBRT's solution is a robust and simple one.

Each primitive may attach up to two mediums, with each of the two on each side of the primitive. The advantage of this solution is that it allows asset authors to define complex volume setup which could not be easily achieved by Cycles (I'm not entirely sure of this though. ). Imagine there is a bottle of coke, the coke itself could be a volume, there could be bubbles inside the volume. By setting the outside of the bubble primitives having the same volume with the inside volume of the water primitives and the inside of the bubble primitives with no medium, it is possible to achieve vacuum in a volume. However, there is a catch by providing this flexibility, which is to enable asset authors to make invalid assets that don't converge to anything.