# Hi, I'm Junqiang Li 👋

<p align="left">
  <img src="https://img.shields.io/badge/Focus-Industrial%20Data%20%7C%20Computer%20Vision-2563EB" />
  <img src="https://img.shields.io/badge/Location-Guangdong%2C%20China-EF4444" />
  <img src="https://komarev.com/ghpvc/?username=Partial2005&label=Profile%20Views&color=2563EB&style=flat" />
</p>

I'm an undergraduate at **Guangdong University of Technology**, majoring in **Industrial Data Management and Application**. I enjoy turning industrial problems into practical software systems, especially with computer vision and machine learning.

- 🔭 Building visual inspection systems for industrial equipment
- 🌱 Currently learning **YOLO**, **PyTorch**, and **industrial AI deployment**
- 🧩 Interested in machine vision, data analysis, and automation
- 📫 Open to project collaboration and learning opportunities

## 🛠️ Tech Stack

<p>
  <img src="https://skillicons.dev/icons?i=python,pytorch,opencv,numpy,pandas,mysql,git,github,linux,vscode&perline=5" />
</p>

## 🚀 Projects

### [陶瓷过滤机缺板视觉检测与报警仿真 / Ceramic Filter Missing-Plate Detection](https://github.com/Partial2005/Kirisaki_project/tree/ceramic-filter-vision/ceramic-filter-missing-plate-detection)

基于 **YOLOv8 + OpenCV** 的工业视觉检测项目：从旋转中的陶瓷过滤机图像里识别缺失扇形板，通过连续帧确认触发报警，并生成可视化仿真视频。

| 项目内容 | 说明 |
|---|---|
| 检测模型 | YOLOv8 单类缺板检测 |
| 数据集 | 220 张训练 / 56 张验证 / 76 张序列测试图像 |
| 验证集 | Precision **0.965** · Recall **0.984** · mAP50 **0.996** |
| 跨域测试 | Precision **0.993** · Recall **0.810** |
| 报警逻辑 | 连续帧确认，第 2 帧触发报警 |
| 工程内容 | 训练代码、推理仿真、完整数据集、模型权重、演示视频 |

![陶瓷过滤机缺板检测报警画面](https://raw.githubusercontent.com/Partial2005/Partial2005/main/assets/project-alarm.jpg)

[项目源码](https://github.com/Partial2005/Kirisaki_project/tree/ceramic-filter-vision/ceramic-filter-missing-plate-detection) · [数据集](https://github.com/Partial2005/Kirisaki_project/tree/ceramic-filter-vision/ceramic-filter-missing-plate-detection/dataset) · [模型权重](https://github.com/Partial2005/Kirisaki_project/blob/ceramic-filter-vision/ceramic-filter-missing-plate-detection/runs/detect/v8n_gpu/weights/best.pt) · [仿真视频](https://github.com/Partial2005/Kirisaki_project/blob/ceramic-filter-vision/ceramic-filter-missing-plate-detection/sim_out_gpu/sim_video.mp4)

### [零件成本管理系统 / Parts Cost Management](https://github.com/Partial2005/Kirisaki_project/tree/main/零件管理系统)

面向制造业零件成本与主数据管理的 Web 应用，覆盖从基础配置、零件和 BOM 维护到成本分析与数据治理的完整流程。

- **技术栈：** Streamlit · SQLAlchemy · Pandas · Plotly · OpenAI API
- **核心功能：** 系统首页、基础配置、零件主数据、BOM 管理、成本分析、数据地图、AI 助手
- **数据层：** 数据库初始化、示例数据、元数据配置与业务数据管理

[查看项目](https://github.com/Partial2005/Kirisaki_project/tree/main/零件管理系统) · [查看应用入口](https://github.com/Partial2005/Kirisaki_project/blob/main/零件管理系统/app.py)

### [船舶装配工艺知识图谱问答系统 / Shipbuilding Knowledge Graph RAG](https://github.com/Partial2005/Kirisaki_project/tree/main/Knowleage_Script)

将船舶装配工艺知识组织为知识图谱，并结合向量检索与大语言模型，实现基于工艺三元组的问答和知识可视化。

- **技术栈：** Python · NetworkX · Sentence Transformers · RAG · PyVis · OpenAI-compatible API
- **核心能力：** 三元组清洗、图谱存储与查询、语义向量检索、图谱/向量融合召回、中文问答
- **输出内容：** 知识图谱数据、交互式可视化页面、分析报告与问答脚本

[查看项目](https://github.com/Partial2005/Kirisaki_project/tree/main/Knowleage_Script) · [查看问答代码](https://github.com/Partial2005/Kirisaki_project/blob/main/Knowleage_Script/ship_kg_pycharm/rag_qa.py) · [查看图谱可视化](https://github.com/Partial2005/Kirisaki_project/blob/main/Knowleage_Script/ship_kg_pycharm/kg_viz.html)

## 📊 GitHub Stats

<p>
  <img height="165" src="https://github-stats-extended.vercel.app/api?username=Partial2005&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true" />
  <img height="165" src="https://github-stats-extended.vercel.app/api/top-langs/?username=Partial2005&layout=compact&theme=tokyonight&hide_border=true" />
</p>

## 🎓 Education

**Guangdong University of Technology**  
B.Eng. in Industrial Data Management and Application

---

<p align="center">
  <i>Learning by building, improving by measuring.</i>
</p>
