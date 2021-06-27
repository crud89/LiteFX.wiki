You can imagine [descriptors](https://litefx.crudolph.io/docs/class_lite_f_x_1_1_rendering_1_1_i_descriptor.html) as GPU-pointers that are used by shaders to access buffer memory (constant buffers, textures, etc.). They are grouped into [descriptor sets](https://litefx.crudolph.io/docs/class_lite_f_x_1_1_rendering_1_1_i_descriptor_set.html). Defining a descriptor does not yet allocate memory for it (similar to how pointers work in normal programming). You have to make sure to properly setup backing memory for each descriptor, as described [in the next page](resource-binding).

## Descriptors and Descriptor Sets

- [Descriptor Types](#descriptor-types)
  - [Constant/Uniform Buffers](#constantuniform-and-storage-buffers)
    - [Buffer Arrays](#buffer-arrays)
  - [Textures](#textures)
    - [Input Attachments](#input-attachments)
    - [Texture Arrays](#texture-arrays)
  - [Samplers](#samplers)
- [Descriptor Sets](#descriptor-sets)
- [Nuances in Descriptor Handling between DirectX 12 and Vulkan](#nuances-in-descriptor-handling-between-directx-12-and-vulkan)

### Descriptor Types

Currently LiteFX supports four descriptor types: constant/uniform buffers, storage buffers, textures (and input attachment views) and samplers. Each of them needs to be treated slightly differently.

#### Constant/Uniform and Storage Buffers

[Constant (or uniform) buffers](https://litefx.crudolph.io/docs/class_lite_f_x_1_1_rendering_1_1_i_constant_buffer.html) are the most simple form of passing data from the CPU to the GPU. A constant buffer can hold a single, read-only (hence the name) element that can be viewed from a shader. Typically constant buffers are short-lived, *Write once/Read once* objects with frequent changes between draw calls.

<!-- ... -->

##### Buffer Arrays

<!-- Element alignment, interface, etc. -->

#### Textures

##### Input Attachments

##### Texture Arrays

<!-- Two types: Arrays = Texture[], Layers = Texture with multiple slices -->
<!-- Copy from buffers: target element = mip/map level, elements = mip map count. Per mip/map: all slices must be in buffer. -->

#### Samplers

<!-- Sampler Arrays = Sampler[] -->

### Descriptor Sets

<!-- 
space
pool size
allocating sets
binding sets
-->

### Nuances in Descriptor Handling between DirectX 12 and Vulkan

There are some differences in how descriptors are handled in Vulkan and DirectX 12. LiteFX abstracts those away, so typically you do not have to worry about them at all. They are, however, nice to know and also might help understand problems with descriptor bindings.

<!--
heap vs pool
heap size (i.e. global heap size and setting it.)
-->