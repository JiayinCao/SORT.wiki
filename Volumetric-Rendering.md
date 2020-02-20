To support volumetric rendering well in my renderer, it is by no means just figuring out the mathematics in volumetric rendering algorithms, which is mentioned quite well in some documents.
Instead of repeating the mathematics in this wiki, it is more about practical solutions to some engineering problems I'm facing during the development of volumetric rendering features in SORT.

With the following are questions in mind, this wiki is more of an analysis of existed solutions done by other open-source projects, PBRT and Cycles. At the end of this wiki, I will also mention the solutions that SORT chooses.
* How to attach a volume to geometry
* How to attach a volume to camera and light
* What if camera and light doesn't share the same volume
* How to handle the corner cases where area light cross a volume boundary
* What if there is ray leak through a volume with an incorrect volume attached
* How to handle overlapped volumes

# PBRT
PBRT is a well-known ray tracing solution and it is fully open-source. Its solution to the above problems will be briefly mentioned here.

In a nutshell, PBRT's solution is a robust and simple one.

Each primitive may attach up to two mediums, with each of the two on each side of the primitive. The advantage of this solution is that it allows asset authors to define complex volume setup which could not be easily achieved by Cycles (I'm not entirely sure of this though. ). Imagine there is a bottle of coke, the coke itself could be a volume, there could be bubbles inside the volume. By setting the outside of the bubble primitives having the same volume with the inside volume of the water primitives and the inside of the bubble primitives with no medium, it is possible to achieve vacuum in a volume. However, there is a catch by providing this flexibility, which is to enable asset authors to make invalid assets that don't converge to anything.

PBRT provides a feature to attach a camera or light to a volume, in a sense that the camera/light is fully inside the volume. This might sound like a good idea at the beginning. However, it doesn't provide the flexibility of area light being partially inside a volume, which greatly limits the flexibility of its usage. Though this is not a problem for cameras. And also it does require the asset authors to carefully set up the lights and cameras correctly to avoid mistakes.

Instead of keeping a container of existed volumes, PBRT holds the volume structure in the ray data structure, which is simple. However, with only one single volume pointer, it only allows one single volume at a time. It, unfortunately, doesn't support multiple volumes overlapping with each other.

In summary, PBRT does have solid implementation of volumetric rendering, especially the mathematics part. However, there is quite some space to improve it to achieve more practical solutions to be more productive.

# Cycles
Cycles, as a productional renderer, has more sophisticated solutions in term of volumetric rendering.

Instead of attaching two volumes to a primitive, it only allows us to specify the volume inside the surface. That said, there is very little control of what is outside the primitive. This, in general, results in a much easier workflow because the risk of making an invalid scene is way lower than PBRT's solution. And also there is probably no way to make the bottle of coke scene mentioned above.

Cycles does maintain a list of volumes, which it calls VolumeStack. Though, being called as a stack, it is by no means a stack. Imagine there are two volumes only partially overlapping with each other, without one of them being fully inside the other, we could end up with the volume stack being operated like this
1. Push Volume A
2. Push Volume B
3. Pop Volume A
4. Pop Volume B

This is by no means a stack behavior. Since it is content dependent, the so-called volume stack is more of a generic container than a standard stack. This behavior may remind us of a hash table at the beginning, with the id of the volume being the key and the volume itself being the value. Adding and removing volume can be easily done in O(1) time. However, since we don't expect too many volumes to overlap simultaneously, a standard array is probably better than a hash table since hash functions are also not free. Cycles only supports up to 32 volumes overlapping simultaneously at the time of this wiki being written, this is generally good enough for most of the practical scene.

There is no way to attach the camera with a volume to indicate the camera is actually inside the volume. The cool thing about Cycles is that it can automatically restore its volume stack based on the position of the point being evaluated at. The way it works is very straightforward, it shoots a ray from the point along any direction. During any intersection that has volume attached, it will apply the volumes in a reversed way. This does require all volumes have a water-proof geometric proxy, which has to be true for the algorithm to converge anyway. With a bit extra cost incurred, this solution is much robust in a way that there is no way to set up 'wrong' camera volume.

Technically speaking, rays from lights can also be done the same way with rays shoot from cameras. However, a smarter idea that Cycles adopts is that since the medium stack is known at the point to be shaded, instead of shooting rays from light sources, it chooses to shoot rays from the point to be shaded, where the volume stack is already known, to the light source, with the medium stack updated gradually, this totally eliminates the need to shoot a separate ray to restore its medium stack at the sampled light source point. Please note that shooting rays from the shaded point to light doesn't mean it can only sample BSDF, but no sampling from light. We can still do multiple importance sampling as we do normally, except that when shadow ray is traced, it always starts from the shaded point. The beauty of this solution is that it automatically supports light partially inside a volume, it even supports light crossing multiple volumes, with some of them being overlapped.

With more sophisticated shader system in Blender, there is a bit more complexity in its volumetric rendering comparing with PBRT. Basically, the so-called volume stack doesn't keep a list of actual Volume class, it actually keeps track of all shaders representing the volumes. The variety of its data type is a lot simpler than BRDF/BTDF system. Volumes of all types shares very common data types, usually just a couple of coefficients, like scattering, absorption and emissive. Cycles takes advantage of it so that it doesn't need to keep track of different Volume types in volume stack, it leaves the variation to the shaders, which eventually will update different parameter based on its type.

# SORT

The volumetric rendering system in SORT is heavily inspired by the work done in Cycles, with some major differences.
* VolumeStack does keep track of different data structures, which are all derived from a base class called 'Medium'. This design will inevitably add a bit of overhead in terms of performance, which might not be totally necessary. However, in order to keep the design consistent with BSDF system, which I call scattering-event though (because it also supports blending with BSSRDF for more flexibility). The beam transmittance evaluation could be a bit more accurate since Cycles treat a volume stack as heterogeneous as long as there is one medium in it that is heterogeneous, meaning all of the volumes inside will use Monte Carlo evaluation, but not closed-form evaluation for homogeneous ones.
* Cycles does allow the user to specify that the volume is a homogeneous one though its material panel interface, but not in the shader editor directly. SORT choose to provide two different nodes to differentiate for a better userbility.
* There is global volume for now. I don't see too much value of it for now. Maybe I will do it in further iterations.
* Ideally, there could be two levels of shaders, one level for identification of volume type, the other level specifically for evaluation of heterogeneous coefficients, the second level of which doesn't need to exist for anything else but heterogeneous. But these two levels are merged to only one single level so that it avoids a bit of complexity, it does come at a cost of slightly worse performance. Maybe I'll consider re-do it later if the performance is not quite good.
* Not too sure about Cycles though, SORT maintains two different spatial acceleration structures. One for regular ray tracing. The other only serves for restoring volume stack state, which just needs to take primitives with volumes attached into account. This should make volume stack restoring a lot faster in most cases.

There are for sure other differences there. But the above ones are noticed by myself.