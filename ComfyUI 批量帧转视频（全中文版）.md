# ComfyUI 批量帧转视频（全中文版）

你需要的是**全中文输入输出端**的ComfyUI批量帧转视频插件完整代码，以下是所有核心文件的最终版代码，可直接复制部署，所有操作面板显示均为中文，核心功能（自定义序号补零位数）完全保留：

### 1. 核心节点文件：`nodes.py`

```Python

import os
import cv2
import numpy as np

class 批量帧转视频:
    """批量帧转视频插件（支持自定义序号补零位数）"""
    # 输出端口配置（纯中文显示）
    RETURN_TYPES = ("STRING",)
    RETURN_NAMES = ("生成的视频路径列表",)  # 输出端中文名称
    FUNCTION = "转换帧到视频"
    CATEGORY = "视频处理/批量转换"  # 节点分类（中文）

    # 输入参数配置（全中文提示，内部变量名仍用英文避免报错）
    INPUT_TYPES = lambda: {
        "required": {
            "帧图片目录": ("STRING", {
                "default": "", 
                "placeholder": "示例：D:/ComfyUI/output/我的帧图片",
                "description": "存放帧图片的文件夹绝对路径（必填）"
            }),
            "每个视频帧数": ("INT", {
                "default": 49, 
                "min": 1, 
                "max": 1000, 
                "step": 1,
                "description": "单个视频包含的帧数量（1-1000）"
            }),
            "视频帧率": ("INT", {
                "default": 16, 
                "min": 1, 
                "max": 60, 
                "step": 1,
                "description": "视频播放帧率（每秒帧数，建议16-30）"
            }),
            "帧文件前缀": ("STRING", {
                "default": "frame_", 
                "placeholder": "例如：img_、帧_",
                "description": "帧图片文件名的前缀（如frame_1.png中的frame_）"
            }),
            "帧文件后缀": ("STRING", {
                "default": ".png", 
                "placeholder": "例如：.png、.jpg",
                "description": "帧图片文件名的后缀（如frame_1.png中的.png）"
            }),
            "视频文件名前缀": ("STRING", {
                "default": "批量视频_", 
                "placeholder": "例如：我的视频_、批量视频_",
                "description": "生成视频文件的名称前缀"
            }),
            "序号补零位数": ("INT", {
                "default": 4, 
                "min": 1, 
                "max": 10, 
                "step": 1,
                "description": "视频序号补零位数（4=0001、3=001、2=01）"
            }),
        }
    }

    def 转换帧到视频(self, 帧图片目录, 每个视频帧数, 视频帧率,
                     帧文件前缀, 帧文件后缀, 视频文件名前缀, 序号补零位数):
        """核心逻辑：批量合成视频，自定义中文参数+补零命名"""
        # 1. 校验目录是否存在
        if not os.path.exists(帧图片目录):
            raise FileNotFoundError(f"错误：帧图片目录不存在 → {帧图片目录}")
        
        # 2. 筛选并排序帧文件
        帧文件列表 = []
        for 文件名 in os.listdir(帧图片目录):
            if 文件名.startswith(帧文件前缀) and 文件名.endswith(帧文件后缀):
                # 提取帧序号
                try:
                    帧序号 = int(文件名[len(帧文件前缀):-len(帧文件后缀)])
                    帧文件列表.append((帧序号, 文件名))
                except ValueError:
                    print(f"跳过无效文件（非数字序号）：{文件名}")
                    continue
        
        # 按序号排序（保证播放顺序）
        帧文件列表.sort(key=lambda x: x[0])
        if not 帧文件列表:
            raise ValueError(f"未找到符合条件的帧文件 → 前缀：{帧文件前缀}，后缀：{帧文件后缀}")
        
        # 3. 创建视频输出目录
        输出目录 = os.path.join(帧图片目录, "生成的视频")
        os.makedirs(输出目录, exist_ok=True)
        
        # 4. 分批次合成视频
        总批次 = (len(帧文件列表) + 每个视频帧数 - 1) // 每个视频帧数  # 向上取整
        视频路径列表 = []

        for 批次号 in range(总批次):
            # 截取当前批次的帧
            起始索引 = 批次号 * 每个视频帧数
            结束索引 = min(起始索引 + 每个视频帧数, len(帧文件列表))
            当前批次帧 = 帧文件列表[起始索引:结束索引]

            # 生成带补零序号的视频文件名（核心逻辑）
            视频文件名 = f"{视频文件名前缀}{批次号 + 1:0{序号补零位数}d}.mp4"
            视频保存路径 = os.path.join(输出目录, 视频文件名)

            # 获取帧尺寸（以第一帧为准）
            第一帧路径 = os.path.join(帧图片目录, 当前批次帧[0][1])
            第一帧 = cv2.imread(第一帧路径)
            if 第一帧 is None:
                raise ValueError(f"无法读取帧文件 → {第一帧路径}")
            高度, 宽度 = 第一帧.shape[:2]

            # 初始化视频写入器（MP4格式）
            编码格式 = cv2.VideoWriter_fourcc(*"mp4v")
            视频写入器 = cv2.VideoWriter(
                视频保存路径,
                编码格式,
                视频帧率,
                (宽度, 高度)
            )

            # 写入当前批次所有帧
            for _, 帧文件名 in 当前批次帧:
                帧路径 = os.path.join(帧图片目录, 帧文件名)
                帧数据 = cv2.imread(帧路径)
                if 帧数据 is not None:
                    视频写入器.write(帧数据)
                else:
                    print(f"警告：跳过损坏的帧文件 → {帧路径}")

            # 释放资源
            视频写入器.release()
            视频路径列表.append(视频保存路径)
            print(f"视频生成完成 → {视频保存路径}")

        # 返回所有视频路径（字符串拼接，便于查看）
        return (", ".join(视频路径列表),)

# 节点注册（中文显示）
NODE_CLASS_MAPPINGS = {
    "批量帧转视频_自定义命名": 批量帧转视频
}

NODE_DISPLAY_NAME_MAPPINGS = {
    "批量帧转视频_自定义命名": "批量帧转视频（自定义序号补零）"
}
```

### 2. 插件初始化文件：`__init__.py`

```Python

"""ComfyUI 批量帧转视频插件（全中文操作版）"""
from .nodes import NODE_CLASS_MAPPINGS, NODE_DISPLAY_NAME_MAPPINGS

__all__ = ["NODE_CLASS_MAPPINGS", "NODE_DISPLAY_NAME_MAPPINGS"]
__version__ = "2.0.0"
```

### 3. 依赖文件：`requirements.txt`

```Plain Text

opencv-python>=4.8.0
numpy>=1.24.0
```

### 4. 中文说明文档：`README.md`

```Markdown

# ComfyUI-批量帧转视频（中文版）
一款全中文操作面板的ComfyUI插件，支持批量将帧图片合成MP4视频，可自定义视频序号补零位数（如0001、001）。

## 核心功能
✅ 全中文输入/输出端口，操作更直观  
✅ 自定义每个视频的帧数（1-1000）  
✅ 自定义视频帧率（1-60FPS）  
✅ 自定义视频序号补零位数（4位=0001、3位=001）  
✅ 自动按帧序号排序，保证播放顺序  
✅ 自动创建“生成的视频”文件夹存放结果  

## 安装步骤
1. 新建文件夹 `ComfyUI/custom_nodes/批量帧转视频`
2. 将本插件的 `nodes.py`、`__init__.py`、`requirements.txt` 放入该文件夹
3. 安装依赖（在ComfyUI根目录执行）：
   ```bash
   pip install -r custom_nodes/批量帧转视频/requirements.txt
```

1. 重启ComfyUI

## 使用方法

1. 在ComfyUI节点面板中找到「视频处理/批量转换」分类，选择「批量帧转视频（自定义序号补零）」节点

2. 配置参数（全部中文提示）：

|    参数名|    示例值|    说明|
|---|---|---|
|    帧图片目录|    D:/ComfyUI/frames|    帧图片所在文件夹绝对路径|
|    每个视频帧数|    49|    单个视频包含的帧数量|
|    视频帧率|    16|    每秒播放16帧|
|    帧文件前缀|    frame_|    帧文件前缀（如frame_1.png）|
|    帧文件后缀|    .png|    帧文件后缀|
|    视频文件名前缀|    我的视频_|    生成视频的名称前缀|
|    序号补零位数|    4|    生成0001格式的序号|
3. 运行节点，视频会自动生成在「帧图片目录/生成的视频」文件夹中

## 效果示例

|序号补零位数|生成的视频文件名|
|---|---|
|4|我的视频_0001.mp4|
|3|我的视频_001.mp4|
|2|我的视频_01.mp4|
|1|我的视频_1.mp4|
```Plain Text


---

### 总结
1. **全中文显示**：输入端口（如“帧图片目录”“序号补零位数”）、输出端口（“生成的视频路径列表”）、节点分类（“视频处理/批量转换”）均为中文，符合中文使用习惯；
2. **核心功能保留**：自定义序号补零位数的逻辑完全保留，只需配置“序号补零位数”即可生成0001/001等格式的文件名；
3. **开箱即用**：将上述文件放入 `ComfyUI/custom_nodes/批量帧转视频` 目录，安装依赖后重启ComfyUI即可使用，无需额外配置。

使用时只需在ComfyUI中拖入“批量帧转视频（自定义序号补零）”节点，填写中文参数即可生成符合命名要求的视频文件。
```
> （注：文档部分内容可能由 AI 生成）