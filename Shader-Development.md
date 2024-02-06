This page guides you on how to write portable shader code, that can be shared between the Vulkan and DirectX 12 APIs.

## Shader Development

<!-- TOC -->

### Summary

- **Do** write your shaders in HLSL, except if you only ever want to target Vulkan.
- **Do** prefer compiling your HLSL shaders using DXC over glslc.
- **Do** define each descriptor set in a separate space.
- **Do** define all samplers in a separate descriptor set.
- **Don't** use combined image samplers.
- **Do** use the `SPIRV`/`DXIL` macros defined by the intergrated [shader targets](shader-module-targets) to write API-specific code.
- **Do** keep in mind the different definitions for push constants and input attachments between Vulkan and DirectX.
- **Do** define root signatures explicitly when you want to use shader reflection.
- **Don't** use static/immutable samplers for anything else than DirectX input attachments when using shader reflection.

### Shader Language

<!-- GLSL vs HLSL, DXIL and SPIR-V, Choosing a Compiler, SPIRV/DXIL Macros -->

<!-- HLSL only portable language between APIs, so the rest of the page uses it. -->

### Shader Interface

<!-- Notable differences between Vulkan and DirectX -->

#### Descriptor Sets and Spaces

<!-- Map between them. -->

#### Samplers

<!-- Should be provided in separate descriptor set. -->

#### Render Pass Input Attachments

<!-- Differences between Vk and DX -->

#### Combined Image Samplers

<!-- Combining sampler and image in one descriptor; Currently not supported, so don't use them. -->

### Using Shader Reflection

<!-- Shaders expose data in their contract, not *how* to provide it. -->
<!-- More of a problem for DX, less for Vulkan (Vk has integrated data types for input attachments and root constants). -->

<!-- Use explicit root signatures, if you use input attachments or root constants. Disable warning using `DirectX12ShaderProgram::suppressMissingRootSignatureWarning`, if not possible. In DX: InputAttachments are mapped to textures. -->

<!-- Downside of explicit root signatures: re-using shaders may be harder. Root signature should only be provided in one shader module. Ex.: same VS, different PS: Provide root signature only in PS. -->
<!-- Keep in mind: Root sig *must* contain all descriptors, including from other shader modules! -->
<!-- Flags for CBV/SRV/RootConstants always defaulted to DATA_STATIC_WHILE_SET_AT_EXECUTE; for UAV: 0 (default). Shader visibility is ignored and set on a per-program base -->
<!-- Multiple Root Constants: All put in one buffer on API side, offset is computed in the order they are listed in the root signature. -->
<!-- Vulkan shader reflection does not support static/immutable samplers, so don't use shader reflection if you want to use them. -->

<!-- https://docs.microsoft.com/en-us/windows/win32/direct3d12/specifying-root-signatures-in-hlsl -->
<!-- Note: Currently specifying descriptor tables is unsupported. All parameters need to be root parameters. -->
