# Benchmarking Wavers

The plan is to expand these benchmarks a lot. Similarly to the goal for testing, ideally the benchmarks will cover all areas of the project.

Also, the tables in the current version of this document will be replaced with markdown tables in the near future.

The quickstart Genspeech dataset referred to in these images can be downloaded from [here](https://github.com/QxLabIreland/datasets).
Some information on the data:

1. Durations are between approximately 5s and 14s.
2. They contain a single (mono) channel.
3. They are sampled at 16KHz in PCM_16 format.

## Plain ol' Vector
![wavers_benchmarks_temp](https://github.com/jmg049/wavers/assets/121042936/a572c5f5-0a42-4ba9-a49e-b0f74010a698)

## With ndarray
![wavers_ndarray_bench](https://github.com/jmg049/wavers/assets/121042936/f57ade22-33a3-4642-bd90-da4262945d2e)

---
Everything below is outdated, I am working on gathering an up-to-date version of all benchmarks

## Execution Time
![Screenshot from 2023-04-29 14-59-35](https://user-images.githubusercontent.com/121042936/235309373-c29dbb57-702f-440e-9486-53ffee5ca8b0.png)
### Discussion
There is a few stand-out results in terms of execution time. However, it is important to note that in the current version of Wavers an Ndarray is returned from all of the reading functions. With hound the expected usage is collection to a vec. This is why there are tests for both reading as an Ndarray and as a vec.

**Reading => **The first major point to note is the significant difference in execution time for reading the data as an Ndarray versus as a vector. Likely, the Rust compiler is doing the heavy lifting here and during compilation is modifying the code to remove the extra wrapping and then unwrapping. But this doesn't necessarily carry across to the hound versionm _If there's better way of using hound I would love to know_.

Another takeaway point from these results is the potential overhead of returning an Ndarray. It warrants further investigation and maybe removing the Ndarray. Maybe the crate just isn't there yet. 

Finally, for reading both i16 and f32, Wavers achieves a faster execution time when compared to hound.

** Writing => ** This is not the case for writing however, as hound very clearly outperforms Wavers.

![Screenshot from 2023-04-29 15-00-12](https://user-images.githubusercontent.com/121042936/235309398-d3bb244d-55a6-4d43-95b4-03f8cfc7fcbc.png)
Hound appears to make much better use of memory when compared to Wavers.

So far, from the limited benchmarks performed, there is clearly room for improvements for reading and writing.