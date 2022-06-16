# 🏷 Tile Based Rendering
## Arm Mali GPU  
- [Arm Mali GPU Training Series Ep1.1 ~ Ep3.6](https://www.youtube.com/playlist?list=PLKjl7IFAwc4QUTejaX2vpIwXstbgf8Ik7)
    - _MidnightCoder_ 中譯 [第一單元導讀](https://fallingcat.notion.site/Arm-Mali-GPU-Training-80ea06d26869412a990c8fa91f1b66c2)
    - _MidnightCoder_ 中文短漫 [Part.1](https://www.facebook.com/midnitecoder/posts/1531878270480296) [Part.2](https://www.facebook.com/midnitecoder/posts/1598956140439175)

# 🏷 Compute Shader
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
* #