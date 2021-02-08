This wiki keeps track of the history of job systems used in SORT.

# First Iteration
The very first version of job system was first introduced around July 2019.
This job system is still used until early 2021. This system did allow me to modulize different parts of the renderer, mostly everything is a job. For example, the following jobs are typical examples of how I used it
- Spatial structure construction
- Render job
- Serialization from file
- Shader compilation
- More
Basically, everything that matters is set up as jobs.

The issue with this implementation is the lack of flexibility.
- All jobs are pre-defined. There is no way to spawn a new job in a running job.
- Dependencies are also pre-defined. And dependency only exists at the beginning of a job. A running job can't wait for dependencies.
- Job switching is mostly done through OS scheduling. So this is more of a preemptive multi-threading. Since most of the time during rendering, there is no hole in CPU usage, context switch could very much likely to be a burden in terms of performance. What I ended up doing was to use exactly the number of physical cores as thread number to avoid it.
- This will be a big problem when the texture cache system is introduced in the future since running thread can't wait at all.

I would like to introduce a work concept to encapsulate all of the image generation logic in it so that the ray tracing algorithm could be used in other applications like light probe evaluation, which should be in another work. This job system is almost a blocker for this new work concept. This is the main reason that I decided to swap this whole job system in my renderer.

# Second Iteration
In the beginning, I thought I could implement a job system based on Fiber by myself, which is totally feasible and not too much work. But it seemed that by the time this was planned, Fiber was not properly supported through Mac OS's interface.

And also, since I didn't have any job system experience, I would prefer to use another library so that I can get a feel of how other people implemented it. After some research, I found this [Google project](https://github.com/google/marl) pretty attractive, it is not exactly what I want, but close enough for me to consider using it for now. I'm only making an offline renderer, not a game engine, the job interaction is very limited before there is a texture cache system, so this should generally be fine.

In terms of performance, there is probably still context switching under the hood and this is not exactly what I would like to see. But this should be good enough until I have a good reason to yield in the middle of a render job, like texture cache miss.

Another minor problem is that there seems no way for this job system to take over the main thread, so I will have to workaround it to make sure main thread is not taking too many resources.

Despite the problems, this will be still better and more flexible than the first job system I implemented since I can do the following things
- Spawn a job in the middle of a running job
- Wait in the middle of a job

So this should be good enough for now.