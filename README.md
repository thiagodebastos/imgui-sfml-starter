# imgui-SFML starter template

This template is up to date as of 14th September 2025 with a few caveats.

There are 2 bugs in imgui-SFML pertaining to imgui 1.92 support:

[Breaking changes to `ImTextureID`](https://github.com/SFML/imgui-sfml/issues/326)

One of the issues is not listed in that issue. You need to update the following line in `imgui-SFML.cpp`:

```diff
-const GLuint textureHandle = convertImTextureIDToGLTextureHandle(pcmd->TextureId);
+const GLuint textureHandle = convertImTextureIDToGLTextureHandle(pcmd->GetTexID());
```
