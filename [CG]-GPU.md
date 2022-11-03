# 🏷 Learning
## 🔖 Tile Based Rendering
### Arm Mali GPU  
- [Arm Mali GPU Training Series Ep1.1 ~ Ep3.6](https://www.youtube.com/playlist?list=PLKjl7IFAwc4QUTejaX2vpIwXstbgf8Ik7)
    - _MidnightCoder_ 中譯 [第一單元導讀](https://fallingcat.notion.site/Arm-Mali-GPU-Training-80ea06d26869412a990c8fa91f1b66c2)
    - _MidnightCoder_ 中文短漫 [Part.1](https://www.facebook.com/midnitecoder/posts/1531878270480296) [Part.2](https://www.facebook.com/midnitecoder/posts/1598956140439175)

## 🔖 Compute Shader
* Parallel Computer Architecture and Programming https://www.cs.cmu.edu/afs/cs/academic/class/15418-s18/www/schedule.html
  <details>
  <summary>A piece of advice - andyhsieh</summary>
  <pre>
  Block Level (Group)
  ▪ Programmer partitions problem into blocks of K threads each
  ▪ 32 ≤ K ≤ 1024
  ▪ Multiple of 32
  This has something to do with GPU architecture, (NVIDIA WARPS = 32, AMD...)
  Also, to further leverage GPU, many algorithms need different 'threads' to work together (e.g., you have a problem summing 4096^3 integers together). threads inside the same group can access neighbours' memory. (shared memory inside a single group/block) So it's important to choose the right number of threads per block so that each block can be fitted into the GPU architecture.  
  You may find related information here: (CUDA programming, basically the same as compute shader programming)  
  - https://home.gamer.com.tw/creationDetail.php?sn=5476357
  </pre>  
  </details>

# 🏷 Youtube Channel
| Image | Link | `Tag` |
|:-------------:|:-------------|:-----:|
|![](https://yt3.ggpht.com/ytc/AKedOLQ6r_FguvVaX8EG7_y_hl7acm9fd0Py3dNuu39A=s88-c-k-c0x00ffffff-no-rj)|[ACMSIGGRAPH](https://www.youtube.com/user/ACMSIGGRAPH)||

# 🏷 Optimization
## 🔖 Tile Based Rendering
For Mobile, Android all-in-one VR (Oculus Quest, Pico, HTC VIVE FOCUS 3)
- [How to Optimize your Oculus Quest App w/ RenderDoc: Quest Hardware and Software Offerings](https://developer.oculus.com/blog/how-to-optimize-your-oculus-quest-app-w-renderdoc-quest-hardware-and-software-offerings/)
- [Multisample Anti-Aliasing Analysis for Quest](https://developer.oculus.com/documentation/native/android/mobile-msaa-analysis)
- [PC Rendering Techniques to Avoid when Developing for Mobile VR](https://developer.oculus.com/blog/pc-rendering-techniques-to-avoid-when-developing-for-mobile-vr/)
- [Top Tips from Arm for VR Asset Optimization](https://developer.oculus.com/blog/top-tips-from-arm-for-vr-asset-optimization/)
- [Optimizing Virtual Reality: Understanding Multiview](https://community.arm.com/arm-community-blogs/b/graphics-gaming-and-vr-blog/posts/optimizing-virtual-reality-understanding-multiview)
# 🏷 Development
## 🔖 HLSL
* https://github.com/microsoft/DirectXShaderCompiler/wiki

## 🔖 Early-Z
* Early-Z https://hanecci.hatenadiary.org/entry/20131014  
  <img src="https://user-images.githubusercontent.com/45548858/172420657-b8e2b594-4e5f-4fde-b187-fcc4579f61c7.png" width="50%">  
* https://www.facebook.com/midnitecoder/photos/a.1014500748884720/1014489975552464  
  <img src="https://user-images.githubusercontent.com/45548858/172422744-c796545d-d92e-43e4-8c79-5762d2934ccd.png" width="50%">  

## 🔖 Alpha to Coverage
* https://bgolus.medium.com/anti-aliased-alpha-test-the-esoteric-alpha-to-coverage-8b177335ae4f

# 🏷 Shader Math
## 🔖 Math
* Cg Standard Library https://developer.download.nvidia.com/cg/index_stdlib.html
* Smoothstep https://en.wikipedia.org/wiki/Smoothstep
* How calculator calculate Sin (not sure...) https://en.wikipedia.org/wiki/Taylor_series
* Simplex noise snoise [Wiki](https://en.wikipedia.org/wiki/Simplex_noise)  [Cginc](https://github.com/tuxalin/water-shader/blob/master/shaders/hlsl/snoise.cginc)  

## 🔖 Precision
* Half-precision (0.00006,65504) https://en.wikipedia.org/wiki/Half-precision_floating-point_format
  <img src="https://user-images.githubusercontent.com/45548858/174039948-06688a57-629f-41b8-b21f-3fec1a0d096c.png" width="50%">  

## 🔖 Other
* Color Blend [com.unity.shadergraph@14.0](https://docs.unity3d.com/Packages/com.unity.shadergraph@14.0/manual/Blend-Node.html)  
  <img src="https://user-images.githubusercontent.com/45548858/170268375-574fcbd2-8c6e-40f4-9eb5-81326f0e0851.png" width="50%"> 

# 🏷 Dictionary
|  |  |  |  |
| :-----| :---- | :---- | :---- |
| ALU | Arithmetic logic unit | 算術邏輯單元 | 演算装置 |  
  <img src="https://user-images.githubusercontent.com/45548858/181096814-68c7ee88-82f6-403d-a3d8-4d0c33b6fdb5.png" width="50%"> 


# 🏷 Other
* 深度緩衝格式、深度衝突及平台差異 https://zhuanlan.zhihu.com/p/66175070?
