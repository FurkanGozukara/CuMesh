<!-- SECOURSES:START -->
<div align="center">

# CuMesh: CUDA Mesh Cleaning, Remeshing and UV Unwrapping for PyTorch

**A GPU library for 3D meshes in PyTorch, with SECourses build options that compile one CUDA wheel for every GPU architecture. TRELLIS 2 image to 3D depends on it.**

<a href="https://www.patreon.com/posts/147686623"><img src="https://img.shields.io/badge/Patreon-Get%20the%20files-F96854?style=for-the-badge&amp;logo=patreon&amp;logoColor=white" alt="TRELLIS 2 App: Image to 3D Mesh &amp; Texture With UniRig Auto Rigging"></a>
<a href="https://furkangozukara.com/apps/trellis-2-app-image-to-3d-mesh-texture-with-unirig-auto-rigging/"><img src="https://img.shields.io/badge/Guide-furkangozukara.com-0EA5E9?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white" alt="Guide on furkangozukara.com"></a>
<a href="https://www.youtube.com/watch?v=EhU7Jil9WAk"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="SECourses video tutorial on YouTube"></a>
<a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="SECourses Discord community"></a>

</div>

> [!IMPORTANT]
> **This repository is made to be only used by SECourses Patreon members.** Get the 1-click installer, the files and every update from this Patreon post: **[TRELLIS 2 App: Image to 3D Mesh & Texture With UniRig Auto Rigging](https://www.patreon.com/posts/147686623)**
>
> Not a member, or want to use this repository in another way? Ask me through [the About page of furkangozukara.com](https://furkangozukara.com/about/).
>
> Original project: [JeffreyXiang/CuMesh](https://github.com/JeffreyXiang/CuMesh)

CuMesh by JeffreyXiang cleans, simplifies, remeshes and UV-unwraps 3D meshes on the GPU, directly from PyTorch.

SECourses added build settings to this copy: `CUMESH_CUDA_ARCH_LIST=all` compiles the extensions for every GPU architecture that the installed CUDA Toolkit supports, and the README below explains it for Windows. The SECourses TRELLIS 2 app installs ready CuMesh wheels for Windows and Linux, so its users compile nothing.

## 📺 Video tutorials

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=EhU7Jil9WAk"><img src="https://img.youtube.com/vi/EhU7Jil9WAk/maxresdefault.jpg" width="100%" alt="Image to 3D Made Easy: TRELLIS Step by Step With One-Click Install and Batch Processing"></a><br><a href="https://www.youtube.com/watch?v=EhU7Jil9WAk"><b>Image to 3D Made Easy: TRELLIS Step by Step With One-Click Install and Batch Processing</b></a><br><a href="https://furkangozukara.com/videos/step-by-step-trellis-tutorial-to-generate-amazing-high-quality-3d/">Chapters, notes and transcript</a></td>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=HjbD20B2C1g"><img src="https://img.youtube.com/vi/HjbD20B2C1g/maxresdefault.jpg" width="100%" alt="Hi3DGen: Turn One Image Into a Detailed 3D Mesh - Full Tutorial With a One-Click App"></a><br><a href="https://www.youtube.com/watch?v=HjbD20B2C1g"><b>Hi3DGen: Turn One Image Into a Detailed 3D Mesh - Full Tutorial With a One-Click App</b></a><br><a href="https://furkangozukara.com/videos/hi3dgen-full-tutorial-with-ultra-advanced-app-to-generate-the-very/">Chapters, notes and transcript</a></td>
</tr>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=WeICHQ2kpLA"><img src="https://img.youtube.com/vi/WeICHQ2kpLA/maxresdefault.jpg" width="100%" alt="Generative AI Full Course - Lecture 13: Pixal3D in ComfyUI • Follow a Photo Through the 3D Graph"></a><br><a href="https://www.youtube.com/watch?v=WeICHQ2kpLA"><b>Generative AI Full Course - Lecture 13: Pixal3D in ComfyUI • Follow a Photo Through the 3D Graph</b></a><br><a href="https://furkangozukara.com/videos/generative-ai-full-course-lecture-13-pixal3d-in-comfyui-follow-a/">Chapters, notes and transcript</a></td>
</tr>
</table>

## 📖 Guides on furkangozukara.com

- [TRELLIS 2 App: Image to 3D Mesh & Texture With UniRig Auto Rigging](https://furkangozukara.com/apps/trellis-2-app-image-to-3d-mesh-texture-with-unirig-auto-rigging/): Microsoft TRELLIS 2 premium app generates top quality 3D models with mesh and texture from images, with libraries precompiled for RTX 1000 to 5000 series GPUs.
- [Image to 3D Model with Local AI: Pixal3D vs TRELLIS.2 Tested](https://furkangozukara.com/guides/image-to-3d-model-ai-local/): Turn one photo into a 3D model on your own GPU: Pixal3D vs TRELLIS.2 in ComfyUI and our Hi3DGen app, tested with times, VRAM, print fixes and texturing.
- [How to Fix CUDA and C++ Build Errors for Python AI Apps on Windows](https://furkangozukara.com/guides/fix-cuda-cpp-build-errors-python-ai-windows/): Fix CUDA and C++ build errors in Python AI apps on Windows: set up Visual Studio, MSVC, CUDA 13.1 and 12.9.1, cuDNN, Python and PATH order the right way.
- [Image to 3D Generation Apps](https://furkangozukara.com/topics/image-to-3d/): Generate 3D meshes from images: TRELLIS, TRELLIS 2, Hi3DGen, Hunyuan3D, TripoSR, TripoSF and SAM 3D Objects, with installers and tutorials.

## 🧩 Related SECourses apps and posts

- **[Pre-Compiled Flash Attention & xFormers Wheels + CUDA Archs Guide](https://www.patreon.com/posts/159064759)**: Pre-compiled AI library wheels for Windows and Linux, such as Flash Attention 2.8.4 for Torch 2.11 and CUDA 13, built with the right CUDA archs for each GPU. ([guide](https://furkangozukara.com/apps/pre-compiled-flash-attention-xformers-wheels-cuda-archs-guide/))
- **[CUDA and C++ Tools Compiling Errors: Windows Fix Guide for AI Apps](https://www.patreon.com/posts/111553210)**: CUDA and C++ build errors in Python AI apps are solved once and for all: set up Visual Studio, CUDA 13.1 and 12.9.1, cuDNN, FFmpeg and TensorRT on Windows. ([guide](https://furkangozukara.com/apps/cuda-and-c-tools-compiling-errors-windows-fix-guide-for-ai-apps/))
- **[Hi3DGen Image to 3D Mesh Generator App: 1-Click Windows & Cloud](https://www.patreon.com/posts/130766890)**: Hi3DGen turns a single image into a detailed, UV-unwrapped 3D mesh on your own PC; on an RTX 5090 our dwarf example became a 344,622-face mesh in 1 minute. ([guide](https://furkangozukara.com/apps/hi3dgen-image-to-3d-mesh-generator-app-1-click-windows-cloud/))

## ❓ Questions and answers

**Do I have to compile CuMesh to use TRELLIS 2?**

Not with our app. The [TRELLIS 2 installer on Patreon](https://www.patreon.com/posts/147686623) downloads a finished wheel for Windows or Linux.

**How do I build a CuMesh wheel that runs on all NVIDIA GPUs?**

Set `CUMESH_CUDA_ARCH_LIST=all` before the build. The section "CUDA Wheel for All Architectures" in the README below has the commands.

## 🔗 SECourses links

[Patreon](https://www.patreon.com/c/SECourses) · [furkangozukara.com](https://furkangozukara.com/) · [YouTube](https://www.youtube.com/@SECourses) · [Discord](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) · [Stable Diffusion and generative AI hub](https://github.com/FurkanGozukara/Stable-Diffusion) · [About Dr. Furkan Gözükara](https://furkangozukara.com/about/)

---

## Original project README

<!-- SECOURSES:END -->

# CuMesh: High-Performance Geometry Processing for PyTorch

**CuMesh** is a GPU-accelerated library designed for high-performance 3D geometry processing directly within the PyTorch ecosystem. It provides efficient primitives for mesh cleaning, decimation, remeshing, and UV unwrapping.

Key features include:
*   **CUDA-Accelerated Mesh Operations**: Fast topology queries, simplification, hole filling, and cleaning.
*   **Remeshing**: Remesh arbitrary meshes using narrow-band UDF and Dual Contouring.
*   **UV Unwrapping**: Efficient UV parameterization with `xatlas` enhenced by a fast mesh clustering on the GPU.

## Installation

### Prerequisites
*   Python >= 3.8
*   PyTorch >= 2.4 (with CUDA support)
*   CUDA Toolkit >= 12.4 (matching your PyTorch version)

### Build from Source

```bash
git clone https://github.com/FurkanGozukara/CuMesh.git --recursive
pip install CuMesh --no-build-isolation
```

### CUDA Wheel for All Architectures Supported by nvcc

CuMesh forwards `CUMESH_NVCC_FLAGS` to every CUDA extension. It also accepts
`CUMESH_CUDA_ARCH_LIST=all`, which is translated to `-arch=all` so nvcc embeds
SASS for every real GPU architecture supported by the installed CUDA Toolkit,
plus PTX for the highest major virtual architecture.

Windows example:

```bat
call C:\cu13\venv311\Scripts\activate.bat
cd /d C:\cu13\CuMesh
git submodule update --init --recursive
set DISTUTILS_USE_SDK=1
set BUILD_TARGET=cuda
set "CUDA_HOME=C:\Program Files\NVIDIA GPU Computing Toolkit\CUDA\v13.1"
set "CUDA_PATH=%CUDA_HOME%"
set "PATH=%CUDA_PATH%\bin;%CUDA_PATH%\libnvvp;%PATH%"
set MAX_JOBS=10
set "NVCC_PREPEND_FLAGS=-I %CUDA_PATH%\include\cccl"
set CL=/Zc:preprocessor
set USE_NINJA=1
set CUMESH_CUDA_ARCH_LIST=all
set "CUMESH_NVCC_FLAGS=--threads=4"
python -m pip install --upgrade pip setuptools wheel ninja packaging
python -m pip wheel . --no-deps --no-build-isolation -w dist
```

Linux example:

```bash
cd /workspace
git clone --recursive https://github.com/FurkanGozukara/CuMesh
source venv311/bin/activate
cd CuMesh
git submodule update --init --recursive
export CUDA_HOME=/usr/local/cuda
export CUDA_PATH=$CUDA_HOME
export PATH=$CUDA_HOME/bin:$PATH
export CPATH=$CUDA_HOME/include:$CPATH
export LD_LIBRARY_PATH=$CUDA_HOME/lib64:$LD_LIBRARY_PATH
export MAX_JOBS=10
export BUILD_TARGET=cuda
export CUMESH_CUDA_ARCH_LIST=all
export CUMESH_NVCC_FLAGS="--threads=4"
python -m pip install --upgrade pip setuptools wheel ninja packaging
python -m pip wheel . --no-deps --no-build-isolation -w dist
```

Use `nvcc --list-gpu-code` to see the exact `sm_*` set included by your CUDA
Toolkit. Build one wheel per Python minor version, for example `cp310`,
`cp311`, `cp312`, and `cp313`.


## Quick Start & Modules

See the [examples](examples) directory for more detailed usage.


## API Reference

### `cumesh.CuMesh`

*   **`init(vertices, faces)`**: Initialize mesh with `[V,3]` and `[F,3]` CUDA tensors.
*   **`read()`**: Return current `(vertices, faces)` tensors.
*   **`simplify(target_num_faces, verbose=False, options={})`**: Fast GPU-accelerated mesh decimation.
*   **`uv_unwrap(verbose=False, ...)`**: Generate UVs using accelerated clustering and Xatlas.
*   **`fill_holes(max_hole_perimeter)`**: Triangulate and close boundary loops.
*   **`repair_non_manifold_edges()`**: Split edges to resolve non-manifold geometry.
*   **`remove_degenerate_faces()`**: Remove zero-area faces or those with NaN normals.
*   **`remove_duplicate_faces()`**: Remove faces with identical vertex indices.
*   **`remove_small_connected_components(min_area)`**: Delete isolated components below area threshold.
*   **`unify_face_orientations()`**: Reorient faces to have consistent winding order.
*   **`compute_face_normals()`**, **`compute_vertex_normals()`**: Trigger normal calculation (access via `read_*_normals`).
*   **`get_connected_components()`**: Compute connectivity (access via `read_connected_components`).
*   **`get_boundary_loops()`**: Detect boundaries (access via `read_boundary_loops`).
*   **Properties**: `num_vertices`, `num_faces`, `num_edges`, `num_boundaries`.

### `cumesh.remeshing`
*   `remesh_narrow_band_dc(...)`: Performs Dual Contouring reconstruction based on the UDF of the input mesh.

### `cumesh.cuBVH`

*NOTE: This is a wrapper around the [`cubvh`](https://github.com/ashawkey/cubvh) library.*

### `cumesh.Atlas`

*NOTE: This is a wrapper around the [`xatlas`](https://github.com/jpcy/xatlas) library.*

*   **`add_mesh(vertices, faces, normals=None, uvs=None)`**: Register mesh geometry (Must be **CPU** tensors).
*   **`compute_charts(max_chart_area, ...)`**: Segment mesh into UV charts (parameterization).
*   **`pack_charts(resolution, padding, ...)`**: Pack generated charts into a texture atlas.
*   **`get_mesh(index)`**: Retrieve processed data as `(vertex_map, faces, uvs)`.
    *   `vertex_map`: Maps new vertex indices to original input indices.


## Acknowledgements

This package builds upon and integrates code from several excellent open-source libraries. We would like to express our gratitude to the authors of:

*   **[cubvh](https://github.com/ashawkey/cubvh)**: For the high-performance CUDA BVH acceleration toolkit.
*   **[xatlas](https://github.com/jpcy/xatlas)**: For the robust UV parameterization and atlas packing library.
*   **[pamo](https://github.com/SarahWeiii/pamo)**: For the reference implementation of the GPU parallel edge collapse algorithm used in our mesh simplification module.

## License

[MIT License](LICENSE)
