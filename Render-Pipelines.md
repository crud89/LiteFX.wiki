This page describes how render pipelines are implemented in LiteFX.

## Render Pipelines

A [render pipeline](https://litefx.crudolph.io/docs/class_lite_f_x_1_1_rendering_1_1_i_render_pipeline.html) stores all state information, that can easily and quickly be set to configure the GPU to execute draw calls and process input data. A pipeline state describes the following static aspects (i.e. immutable after initial configuration):

- [Pipeline Layout](https://litefx.crudolph.io/docs/class_lite_f_x_1_1_rendering_1_1_i_render_pipeline_layout.html)
  - Shader Program
  - Descriptor Sets
- Rasterizer: polygon mode, cull mode, cull order, depth/stencil state
- Input Assembler: vertex and index buffer layout, primitive topology

Besides the static state, a pipeline also has a dynamic state. This state is set whenever the pipeline is bound, so you can change it *on the fly*:

- Viewports
- Scissors
- Line Width †
- Stencil Ref
- Blend Constants

† Note that line width is only an emulated property, that is only supported in Vulkan.

Pipeline states are the core of every rendering application. They configure the [graphics pipeline](https://en.wikipedia.org/wiki/Graphics_pipeline) before submitting draw calls. Switching the pipeline state is not necessarily a low-cost operation on the hardware. In fact, much of the optimization potential from using modern graphics API's originates from making pipeline switches explicit. You should therefore minimize the amount of switches required. This can be done in different ways. For example you can rearrange your draw calls and bundle them together, so that all draw calls for one pipeline state are executed before switching to another one and doing the same. Additionally, you can parameterize your shaders to allow for better re-usability and minimize the need to switch pipeline states, because of changes in the shader program.