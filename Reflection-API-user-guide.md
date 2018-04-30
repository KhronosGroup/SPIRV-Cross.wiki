The reflection API of SPIRV-Cross is quite comprehensive, but for more exotic use cases, it's not always obvious how to go about reflecting stuff. There are some idiosyncrasies with SPIR-V which are mirrored in the API to some degree.

# Creating the reflection object

The first step you will always take is creating the reflection object.
```
#include "spirv_cross.hpp"
vector<uint32_t> spirv = load_spirv_from_file();
spirv_cross::Compiler comp(move(spirv)); // const uint32_t *, size_t interface is also available.
```

# Gathering resources

The most common thing to do is to collect which resources are used in a SPIR-V module.
Resources are things like images and buffer and the variations of these things.
It also contains information about the input and output interfaces of your shaders.

Resources have decorations attached to them. These decorations tell where a resource is bound. The most common ones you want are:
- `DecorationDescriptorSet` maps to `layout(set = N)` in Vulkan GLSL.
- `DecorationBinding` maps to `layout(binding = N)` in GLSL or `: register(bN)` in HLSL.
- `DecorationLocation` maps to `layout(location = N)` in GLSL. This is used for in/out variables.

SPIRV-Cross has a convenient function for gathering all this information from a shader:
```
ShaderResources res = comp.get_shader_resources();
```
In this struct you will find arrays of all resource types.

ShaderResources member | GLSL type | HLSL type
---------------------- | --------- | ---------
uniform_buffers        | uniform UBO { ... } ubo; | cbuffer cbuf { ... }; ConstantBuffer<T> Buf; |
storage_buffers        | buffer SSBO { ... } ssbo; | UAV buffers, i.e. RWByteAddressBuffer, ByteAddressBuffer, StructuredBuffer, etc (it's complicated, read on) |
stage_inputs           | in vec4 foo; | void main(float4 pos : POSITION) { ... } |
stage_outputs          | out vec4 foo; | float4 main() : TEXCOORD0 { ... } |
subpass_inputs         | uniform subpassInput foo; | N/A |
storage_images         | uniform image2D foo; uniform imageBuffer buf; | RWTexture2D<float4> UAVImage; RWBuffer<float4> UAVBuffer; |
sampled_images         | uniform sampler2D uCombined; | N/A, tex2D and friends in DX9 HLSL and older |
atomic_counters        | uniform atomic_uint counter; | N/A |
push_constant_buffers  | layout(push_constant) uniform Push { ... } push; | N/A |
separate_images        | uniform texture2D uTexture; | Texture2D<float4> SRV; |
separate_samplers      | uniform sampler uSamp; | Sampler Samp; SamplerComparisonState CompareSampler; |