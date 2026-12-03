> [!IMPORTANT]
> 🚀 **我正在参加「B站AI创造公开赛」，会在 B 站持续更新自己的 Build in Public 过程，来 B 站看我的 AI 作品吧。**

# [🚀观看我的哔哩哔哩视频](https://www.bilibili.com/video/BV1T7DYYMESA/)

# VideoFinder

# 作者微信：stoeng

[English](#english) | [中文](#中文)



# English

## video:https://youtu.be/t5q4fT4rKK4

## 🔍 About VideoFinder
VideoFinder is an intelligent video analysis tool that leverages multimodal AI models to detect and locate specific objects or people in videos. Built with FastAPI and integrated with the Llama Vision model, it provides a user-friendly web interface for video analysis tasks.

## ✨ Features
- Upload and analyze videos through an intuitive web interface
- Real-time frame-by-frame analysis using multimodal AI
- Natural language object description support
- Visual results display with confidence scores
- Image preprocessing for better detection accuracy
- Streaming response for real-time analysis feedback

## 🚀 Getting Started

### Prerequisites
- Python 3.8+
- Ollama with Llama Vision model installed
- OpenCV

### Installation For Source Code

1. Clone the repository
```bash
git clone https://github.com/win4r/VideoFinder-Llama3.2-vision-Ollama.git
cd VideoFinder
```

2. Install dependencies
```bash
pip install -r requirements.txt
```

3. Start the application
```bash
python main.py
```

4. Access the web interface at `http://localhost:8000`

### Installation For Docker
1. Build Docker Image
```bash
docker build video_finder-llama3.2-vision-ollama:latest .
```
2. Run Image
```bash
docker run -d --name VideoFinder-LLama3.2-vision-Ollama -it -p 8000:8000 -v {UPLOAD_DIR}:/app/uploads -v {FRAMES_DIR}:/app/frames -e OLLAMA_HOST="http://{ip}:{port}" video_finder-llama3.2-vision-ollama:latest
```
3. Access the web interface at `http://localhost:8000`

### Make sure Ollama is running with Llama Vision model
```bash
ollama run llama3.2-vision
```

## 🛠️ Usage
1. Open the web interface
2. Upload a video file
3. Enter a description of the object/person you want to find
4. Click "Start Analysis"
5. View results as they appear in real-time

## 📦 Dependencies
- FastAPI
- OpenCV
- Ollama
- Jinja2
- uvicorn

# 中文

## 演示视频:https://youtu.be/t5q4fT4rKK4

## 🔍 关于 VideoFinder
VideoFinder 是一个智能视频分析工具，利用多模态AI模型来检测和定位视频中的特定物体或人物。该工具基于 FastAPI 构建，集成了 Llama Vision 模型，提供了友好的 Web 界面进行视频分析任务。

## ✨ 特性
- 通过直观的网页界面上传和分析视频
- 使用多模态 AI 进行实时逐帧分析
- 支持自然语言目标描述
- 可视化结果显示与置信度评分
- 图像预处理以提高检测准确率
- 流式响应实现实时分析反馈

## 🚀 快速开始

### 环境要求
- Python 3.8+
- 安装了 Llama Vision 模型的 Ollama
- OpenCV

### 源码安装步骤

1. 克隆仓库
```bash
git clone https://github.com/win4r/VideoFinder-Llama3.2-vision-Ollama.git
cd VideoFinder
```

2. 安装依赖
```bash
pip install -r requirements.txt
```

3. 启动应用
```bash
python main.py
```

4. 访问 `http://localhost:8000` 打开 Web 界面

### Docker安装步骤
1. 编译镜像
```bash
docker build video_finder-llama3.2-vision-ollama:latest .
```
2. 启动镜像
```bash
docker run -d --name VideoFinder-LLama3.2-vision-Ollama -it -p 8000:8000 -v {UPLOAD_DIR}:/app/uploads -v {FRAMES_DIR}:/app/frames -e OLLAMA_HOST="http://{ip}:{port}" video_finder-llama3.2-vision-ollama:latest
```
3. 访问 `http://localhost:8000` 打开 Web 界面

### 确保 Ollama 已运行并加载 Llama Vision 模型
```bash
ollama run llama3.2-vision
```

## 🛠️ 使用方法
1. 打开 Web 界面
2. 上传视频文件
3. 输入要查找的目标描述
4. 点击"开始分析"
5. 实时查看分析结果

## 📦 依赖项
- FastAPI
- OpenCV
- Ollama
- Jinja2
- uvicorn
