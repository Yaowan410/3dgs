# Windows 环境设置指南

## 1. 克隆项目

在Windows上打开命令提示符或PowerShell，运行：

```bash
git clone https://github.com/Yaowan410/3dgs.git
cd 3dgs
```

## 2. 安装依赖

### 2.1 安装Python环境
- 下载并安装 Python 3.8+ (推荐3.9或3.10)
- 确保勾选"Add Python to PATH"

### 2.2 安装CUDA (必需)
- 下载并安装 CUDA Toolkit 11.6 或 11.7
- 从 https://developer.nvidia.com/cuda-downloads 下载
- 确保你的显卡支持CUDA

### 2.3 克隆子模块
```bash
git submodule update --init --recursive
```

如果子模块为空，手动克隆：
```bash
git clone https://github.com/graphdeco-inria/gaussian-splatting.git
git clone https://github.com/humansensinglab/taming-3dgs.git
```

## 3. 设置Python环境

### 3.1 创建虚拟环境
```bash
python -m venv venv
venv\Scripts\activate
```

### 3.2 安装PyTorch (CUDA版本)
```bash
pip install torch torchvision torchaudio --index-url https://download.pytorch.org/whl/cu117
```

### 3.3 安装其他依赖
```bash
pip install plyfile tqdm websockets
```

## 4. 编译CUDA扩展

### 4.1 进入gaussian-splatting目录
```bash
cd gaussian-splatting
pip install submodules/diff-gaussian-rasterization
pip install submodules/simple-knn
pip install submodules/fused-ssim
```

### 4.2 进入taming-3dgs目录
```bash
cd ../taming-3dgs
pip install submodules/diff-gaussian-rasterization
pip install submodules/simple-knn
pip install submodules/fused-ssim
```

## 5. 准备数据集

你的数据集已经准备好了，位于 `dataset/room1/` 目录下。

## 6. 运行训练

### 6.1 使用原版Gaussian Splatting
```bash
cd gaussian-splatting
python train.py -s ../dataset/room1 -m ../outputs/room1_gs
```

### 6.2 使用Taming-3DGS (推荐)
```bash
cd taming-3dgs
python train.py -s ../dataset/room1 -m ../outputs/room1_tame --budget 1000000 --cams 16 --resolution 1 --optimizer_type "taming"
```

## 7. 查看结果

训练完成后，可以使用以下方式查看结果：

### 7.1 使用SIBR Viewer (推荐)
```bash
cd gaussian-splatting/SIBR_viewers
# 按照SIBR文档编译viewer
# 然后运行viewer查看点云
```

### 7.2 使用Web Viewer
```bash
cd taming-3dgs/web_viewer
# 在浏览器中打开render.html
```

## 8. Unity集成

训练完成后，你会得到：
- `.ply` 点云文件
- 相机参数文件
- 渲染脚本

可以使用以下Unity插件：
1. **UnityGaussianSplatting** - 直接导入.ply文件
2. **自定义Shader** - 基于Compute Shader实现
3. **WebGL方案** - 使用web_viewer的render.html

## 常见问题

### Q: CUDA编译失败
A: 确保安装了正确版本的CUDA Toolkit和Visual Studio Build Tools

### Q: 内存不足
A: 减少 `--budget` 参数或使用更小的 `--resolution`

### Q: 训练速度慢
A: 确保使用CUDA版本的PyTorch，检查GPU使用率

## 性能建议

- 使用RTX 3060或更高级别的显卡
- 至少16GB内存
- SSD存储空间
- 确保CUDA和PyTorch版本兼容

## 联系方式

如果遇到问题，可以：
1. 查看原项目的GitHub Issues
2. 检查CUDA和PyTorch安装
3. 确认数据集格式正确