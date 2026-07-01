# Grounded-SAM Open-Vocabulary Detection and Segmentation Demo

本项目基于 Grounding DINO + Segment Anything Model（SAM）复现开放词汇目标检测与分割流程。

用户输入文本 prompt，例如 `dog.`、`person.`、`tree.`，系统自动完成：

1. 使用 Grounding DINO 根据文本 prompt 输出目标检测框；
2. 使用 SAM 根据检测框生成分割 mask；
3. 输出检测框、mask 与融合可视化结果。

## Current Progress

- [x] 在 Colab GPU 环境中跑通 Grounding DINO + SAM 推理流程
- [x] 跑通官方示例图片
- [x] 在自定义图片上测试文本 prompt 检测与分割效果
- [x] 保存并可视化检测框与 mask 结果
- [ ] 接入 Gradio 交互界面
- [ ] 扩展结果解释与图像编辑能力

## Demo Results

### Success Case: Prompt `dog.`

![dog result](results/success/dog_result.jpg)

### Official Demo: Prompt `bear.`

![bear result](results/success/demo_bear_result.jpg)

## Failure Case

### Prompt: `crack.`

![crack failure](results/failure/crack_mid_result.jpg)

在裂缝图像样例上测试 `crack.`、`thin crack.`、`black line.` 等 prompt 时，模型存在明显误检和漏检问题。初步说明开放词汇检测模型在细长弱目标、低对比度缺陷场景下存在不稳定情况，后续可考虑结合专用裂缝检测模型、局部裁剪或任务微调进行改进。
## Tech Stack

Python, PyTorch, OpenCV, HuggingFace Transformers, Grounding DINO, Segment Anything Model, Colab