## Texture
1. You can't Map a `D3D11_USAGE_DEFAULT` texture. Instead You need to create a `D3D11_USAGE_STAGING` texture and then Map and CopyResource it to `D3D11_USAGE_DEFAULT` texture. A `D3D11_USAGE_STAGING` texture must be created with bind flag 0.
   > **D3D11_USAGE_DEFAULT** restricts access almost entirely to the GPU. **D3D11_USAGE_STAGING** restricts access almost entirely to the CPU and allows only a data transfer (copy) of a resource between the GPU and the CPU. 
1. [Texassemble](https://github.com/Microsoft/DirectXTex/wiki/Texassemble) `array` can only assemble simple textures without mipmaps.
1. [Texdiag](https://github.com/Microsoft/DirectXTex/wiki/Texdiag) can dispaly infomation of a texture.
1. `CreateDDSTextureFromFileEx() ` has little examples to learn.
1. How to create a Texture 2D array from an array of texture with mipmaps?
1. Why we need a DDS file format?

## Mesh Format
1. [Meshconvert](https://github.com/Microsoft/DirectXMesh/wiki/Meshconvert) 
   > Wavefront OBJ --->.SDKMESH file (the default),CMO file (requires normals, tangents and texture coordinates), .VBO file (requires normals and texture coordinates)
1. [geometry container formats](https://github.com/Microsoft/DirectXMesh/wiki/Geometry-formats)

## Building
1. VS2015 has a bug. only `#pragma comment(lib,"d3d11.lib")` takes effects.

## Reference
- [D3D11_USAGE](https://msdn.microsoft.com/en-us/library/windows/desktop/ff476259(v=vs.85).aspx)
- [D3D11_BIND_FLAG](https://msdn.microsoft.com/en-us/library/windows/desktop/ff476085(v=vs.85).aspx)
- [D3D11_CPU_ACCESS_FLAG](https://msdn.microsoft.com/en-us/library/windows/desktop/ff476106(v=vs.85).aspx)
- [DDSTextureLoader](https://github.com/Microsoft/DirectXTK/wiki/DDSTextureLoader)