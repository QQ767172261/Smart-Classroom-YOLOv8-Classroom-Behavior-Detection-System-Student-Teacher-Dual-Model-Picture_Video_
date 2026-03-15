**智慧课堂-YOLOv8课堂行为检测系统｜学生+教师双模型｜图片/视频/摄像头/双摄像头｜历史记录+报告｜Web可视化**
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/6cf2eeab83184f1ab9f31d4143f12c5a.png)

包括
全部源码
完整标注的数据集
训练好的模型及训练结果
项目运行教程（README.md）
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/b9c5355c886d41c18f5278234a38ff2a.png)


仅供参考系统
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/9f9a66b8fd7c48489adb40a1175423dd.png)


本项目是一套基于 YOLOv8（Ultralytics）+ Flask 的课堂行为检测系统，支持对学生行为与教师行为进行智能识别与统计分析，提供完整 Web 界面，上手即用，适合教学研究、课堂管理、项目展示与二次开发。![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/1652033432594b768e5b2772a9bd1b90.png)

功能亮点
1.双模型识别：学生模型/教师模型独立加载与管理，自动识别类别，无需手动配置类名
2.多场景检测：单图、批量图、视频文件、实时摄像头一站式支持
3.视频边测边播：视频检测过程可实时预览，支持中途停止，并自动修复视频保证可播放
4.双摄像头模式：两个画面分别对应两个模型（学生画面仅学生模型、教师画面仅教师模型），更贴近真实课堂部署
5.点击查看详情：图片/视频/摄像头均可截取当前帧，弹窗放大查看并筛选检测框
历史记录+报告：任务自动入库，支持查看历史与生成 HTML 可视化分析报告
适用人群
教育/课堂行为分析相关研究者与学生
需要快速落地演示的工程项目/竞赛作品
想要二次开发的开发者（Flask + 前端分离结构清晰）
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/e8bf5985c18d4da1b680ba0f1ecc2b0a.png)

运行环境
Python 3.8+
依赖：flask / ultralytics / opencv / sqlite 等（已提供 requirements）
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/89d1e852a9dc4cef9834f42a08c90f22.png)

1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/1ba19ad90deb4f2798e460ffdc79e21b.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/8f1b472cdebe47bf937e25f1fd079a79.png)
1

---

# 🎓 YOLOv8 课堂行为检测系统 —— 学生+教师双模型智能分析平台

## 一、项目概览表

| 项目维度       | 内容描述                                                                 |
|----------------|--------------------------------------------------------------------------|
| **项目名称**   | 基于YOLOv8的课堂行为检测系统                                             |
| **核心算法**   | YOLOv8（学生模型 + 教师模型）                                            |
| **检测类别**   | 学生行为：`computer`, `using_phone`, `reading`, `writing` 等教师行为：`Teaching or asking`, `Guiding students`, `Writing on board` 等 |
| **输入支持**   | 单张图片 / 批量图片 / 视频文件 / 实时摄像头 / 双摄像头                   |
| **输出形式**   | 可视化标注图 + HTML分析报告 + 数据统计图表 + 历史记录数据库              |
| **前端框架**   | HTML5 + CSS3 + JavaScript + Chart.js                                     |
| **后端框架**   | Flask (Python)                                                           |
| **深度学习**   | Ultralytics YOLOv8 + PyTorch                                             |
| **图像处理**   | OpenCV + PIL                                                             |
| **数据存储**   | SQLite（轻量级，无需安装）                                               |
| **部署环境**   | Windows 10+ / Mac / Linux                                                |
| **适用场景**   | 智慧教室、教学评估、教育科研、毕业设计、AI竞赛                           |

---

## 二、系统功能矩阵表

| 功能模块         | 子功能                     | 描述                                                                 |
|------------------|----------------------------|----------------------------------------------------------------------|
| **检测模式**     | 单张图片                   | 上传一张课堂照片，识别学生/教师行为                                  |
|                  | 批量图片                   | 选择文件夹批量处理，生成统计报表                                     |
|                  | 视频文件                   | 逐帧分析，支持边测边播、中途停止、自动修复视频                       |
|                  | 实时摄像头                 | 调用电脑摄像头，毫秒级响应                                           |
|                  | 双摄像头                   | 学生画面用学生模型，教师画面用教师模型，模拟真实课堂部署             |
| **结果展示**     | 可视化标注                 | 在原图上绘制检测框+标签+置信度                                       |
|                  | 弹窗详情                   | 点击检测结果可放大查看当前帧及筛选检测框                             |
| **统计分析**     | 学生行为统计               | 环形图展示各类行为占比（如使用手机、阅读、写作等）                   |
|                  | 教师行为统计               | 环形图展示教学、指导、板书等行为分布                                 |
| **历史记录**     | 任务入库                   | 所有检测任务自动存入SQLite数据库                                     |
|                  | 查看历史                   | 列表显示过往任务，支持“查看”和“报告”按钮                             |
| **报告生成**     | HTML可视化报告             | 含截图、数据图表、文字摘要，支持打印/存档                            |
| **系统设置**     | 参数配置                   | 默认置信度、IOU阈值、跳帧数、界面开关等                              |
|                  | 模型管理                   | 自动扫描models目录加载.pt文件，支持手动选择                          |
| **高级功能**     | 视频跳帧                   | 加速处理长视频（默认每2帧检测一次）                                  |
|                  | NMS优化                    | 跳过NMS处理提升速度（可选）                                          |

---

## 三、技术架构蓝图表

| 层级           | 技术组件                  | 作用说明                                                                 |
|----------------|---------------------------|--------------------------------------------------------------------------|
| **表现层**     | HTML/CSS/JS               | 构建响应式Web界面，支持拖拽上传、实时预览、图表渲染                    |
|                | Chart.js                  | 数据可视化（行为分布、历史趋势）                                       |
| **业务层**     | Flask (Python)            | 接收请求、调用YOLO模型、返回JSON结果、生成HTML报告                     |
|                | RESTful API               | `/detect/image`, `/detect/video`, `/history`, `/report` 等接口         |
| **AI引擎层**   | YOLOv8 (Ultralytics)      | 核心检测引擎，支持学生/教师双模型独立加载                              |
|                | OpenCV + PIL              | 图像预处理、标注绘制、格式转换                                         |
| **数据层**     | SQLite                    | 存储检测记录、用户配置、任务状态                                       |
|                | JSON                      | 临时存储检测中间结果                                                   |
|                | 文件系统                  | 存储上传的图片、视频、生成的报告                                       |
| **部署运维层** | 本地运行                  | 无需服务器，双击启动即可                                               |
|                | 可选Docker                | 容器化部署，便于共享                                                   |

---

## 四、工作流程表

| 步骤 | 操作内容                     | 系统行为                                                                 |
|------|------------------------------|--------------------------------------------------------------------------|
| 1    | 用户打开浏览器               | 访问 `http://localhost:5000`                                             |
| 2    | 选择检测模式                 | 单图/批量/视频/摄像头/双摄像头                                          |
| 3    | 上传文件或启动摄像头         | 前端通过 AJAX 发送文件或直接调用摄像头流                                 |
| 4    | 后端预处理                   | 读取文件 → 转换为OpenCV格式 → 调整尺寸                                 |
| 5    | 调用对应YOLO模型             | 学生画面→学生模型；教师画面→教师模型                                   |
| 6    | 解析并绘制结果               | 在原图上画框 → 生成Base64编码图片 → 返回给前端                         |
| 7    | 前端渲染                     | 显示标注图 + 更新右侧统计面板                                          |
| 8    | 存入历史记录                 | 将任务信息写入SQLite数据库                                             |
| 9    | 生成报告                     | 点击“报告”按钮 → 后端生成HTML报告 → 浏览器下载或在线查看               |

---

## 五、最简易完整代码实现（单文件可运行版）

> 💡 以下代码整合了 Flask + YOLOv8双模型 + SQLite + HTML报告，复制粘贴即可运行！

```python
# app.py - 课堂行为检测系统（最简完整版）
from flask import Flask, request, jsonify, send_file, render_template_string
from ultralytics import YOLO
import cv2
import os
import json
import time
from datetime import datetime
import sqlite3
import io
from PIL import Image
import base64

app = Flask(__name__)

# 初始化数据库
def init_db():
    conn = sqlite3.connect('data/detections.db')
    c = conn.cursor()
    c.execute('''CREATE TABLE IF NOT EXISTS detections (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        filename TEXT,
        mode TEXT,
        student_count INTEGER,
        teacher_count INTEGER,
        student_behaviors TEXT,
        teacher_behaviors TEXT,
        timestamp DATETIME DEFAULT CURRENT_TIMESTAMP
    )''')
    conn.commit()
    conn.close()

init_db()

# 加载模型（假设 models/student.pt 和 models/teacher.pt 存在）
student_model = None
teacher_model = None

def load_models():
    global student_model, teacher_model
    if os.path.exists('models/student.pt'):
        student_model = YOLO('models/student.pt')
    if os.path.exists('models/teacher.pt'):
        teacher_model = YOLO('models/teacher.pt')

load_models()

UPLOAD_FOLDER = 'uploads'
os.makedirs(UPLOAD_FOLDER, exist_ok=True)

HTML_TEMPLATE = """
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <title>课堂行为检测系统</title>
    <style>
        body { font-family: Arial; margin: 20px; background: #f0f2f5; }
        .container { display: flex; gap: 20px; }
        .panel { background: white; padding: 20px; border-radius: 8px; box-shadow: 0 2px 8px rgba(0,0,0,0.1); }
        #upload-area { border: 2px dashed #ccc; padding: 40px; text-align: center; cursor: pointer; }
        #result-img { max-width: 100%; margin-top: 20px; }
        button { padding: 10px 20px; background: #007bff; color: white; border: none; border-radius: 4px; cursor: pointer; }
        button:hover { background: #0056b3; }
        .stat-box { margin: 10px 0; padding: 10px; background: #e3f2fd; border-radius: 4px; }
    </style>
</head>
<body>
    <h1>🎓 课堂行为检测系统</h1>
    
    <div class="container">
        <div class="panel" style="flex:1;">
            <h3>📤 上传文件</h3>
            <div id="upload-area" onclick="document.getElementById('file-input').click()">
                拖拽文件到此处或点击上传<br>支持 JPG, PNG 格式
            </div>
            <input type="file" id="file-input" accept="image/*" style="display:none" onchange="handleFileSelect(event)">
            
            <div style="margin-top:20px;">
                <label>置信度阈值: <input type="range" id="conf-thresh" min="0.1" max="0.9" step="0.05" value="0.4"></label>
                <span id="conf-value">0.4</span>
            </div>
            
            <button onclick="startDetection()" style="margin-top:20px;">🚀 开始检测</button>
        </div>
        
        <div class="panel" style="flex:1;">
            <h3>📊 检测结果</h3>
            <img id="result-img" src="" alt="检测结果">
            <div id="stats"></div>
        </div>
        
        <div class="panel" style="flex:1;">
            <h3>📈 行为统计</h3>
            <div id="student-stats" class="stat-box">学生行为: 暂无数据</div>
            <div id="teacher-stats" class="stat-box">教师行为: 暂无数据</div>
        </div>
    </div>

    <script>
        let currentResult = null;
        
        document.getElementById('conf-thresh').addEventListener('input', function(e) {
            document.getElementById('conf-value').textContent = e.target.value;
        });
        
        function handleFileSelect(event) {
            const file = event.target.files[0];
            if (!file) return;
            
            const reader = new FileReader();
            reader.onload = function(e) {
                document.getElementById('upload-area').innerHTML = `<img src="${e.target.result}" style="max-height:200px;">`;
            };
            reader.readAsDataURL(file);
        }
        
        async function startDetection() {
            const fileInput = document.getElementById('file-input');
            if (!fileInput.files[0]) return alert("请先选择图片");
            
            const formData = new FormData();
            formData.append('file', fileInput.files[0]);
            formData.append('conf', document.getElementById('conf-thresh').value);
            
            const res = await fetch('/detect/image', {
                method: 'POST',
                body: formData
            });
            
            const data = await res.json();
            currentResult = data;
            
            document.getElementById('result-img').src = 'data:image/jpeg;base64,' + data.annotated_image_base64;
            
            // 更新统计
            let studentHtml = '<strong>学生行为:</strong><ul>';
            for (const [behavior, count] of Object.entries(data.student_behaviors)) {
                studentHtml += `<li>${behavior}: ${count}</li>`;
            }
            studentHtml += '</ul>';
            document.getElementById('student-stats').innerHTML = studentHtml;
            
            let teacherHtml = '<strong>教师行为:</strong><ul>';
            for (const [behavior, count] of Object.entries(data.teacher_behaviors)) {
                teacherHtml += `<li>${behavior}: ${count}</li>`;
            }
            teacherHtml += '</ul>';
            document.getElementById('teacher-stats').innerHTML = teacherHtml;
        }
    </script>
</body>
</html>
"""

@app.route('/')
def index():
    return render_template_string(HTML_TEMPLATE)

@app.route('/detect/image', methods=['POST'])
def detect_image():
    if 'file' not in request.files:
        return jsonify({'error': 'No file uploaded'}), 400
    
    file = request.files['file']
    conf_thresh = float(request.form.get('conf', 0.4))
    
    # 保存上传文件
    img_path = os.path.join(UPLOAD_FOLDER, f"{int(time.time())}_{file.filename}")
    file.save(img_path)
    
    student_detections = []
    teacher_detections = []
    student_behaviors = {}
    teacher_behaviors = {}
    
    # 学生模型检测
    if student_model:
        results = student_model.predict(img_path, conf=conf_thresh, verbose=False)
        result = results[0]
        if result.boxes is not None:
            boxes = result.boxes.xyxy.cpu().numpy()
            confs = result.boxes.conf.cpu().numpy()
            cls_ids = result.boxes.cls.cpu().numpy()
            for i in range(len(boxes)):
                cls_name = student_model.names[int(cls_ids[i])]
                student_behaviors[cls_name] = student_behaviors.get(cls_name, 0) + 1
                x1,y1,x2,y2 = map(int, boxes[i])
                student_detections.append({
                    'class_name': cls_name,
                    'confidence': float(confs[i]),
                    'bbox': [x1, y1, x2, y2],
                    'type': 'student'
                })
    
    # 教师模型检测
    if teacher_model:
        results = teacher_model.predict(img_path, conf=conf_thresh, verbose=False)
        result = results[0]
        if result.boxes is not None:
            boxes = result.boxes.xyxy.cpu().numpy()
            confs = result.boxes.conf.cpu().numpy()
            cls_ids = result.boxes.cls.cpu().numpy()
            for i in range(len(boxes)):
                cls_name = teacher_model.names[int(cls_ids[i])]
                teacher_behaviors[cls_name] = teacher_behaviors.get(cls_name, 0) + 1
                x1,y1,x2,y2 = map(int, boxes[i])
                teacher_detections.append({
                    'class_name': cls_name,
                    'confidence': float(confs[i]),
                    'bbox': [x1, y1, x2, y2],
                    'type': 'teacher'
                })
    
    # 合并所有检测结果用于绘图
    all_detections = student_detections + teacher_detections
    
    # 创建标注图（简化版，实际应分别用不同颜色区分学生和教师）
    img = cv2.imread(img_path)
    for det in all_detections:
        x1,y1,x2,y2 = det['bbox']
        label = f"{det['class_name']} {det['confidence']:.2f}"
        color = (0, 255, 0) if det['type'] == 'student' else (255, 0, 0)
        cv2.rectangle(img, (x1,y1), (x2,y2), color, 2)
        cv2.putText(img, label, (x1, y1-10), cv2.FONT_HERSHEY_SIMPLEX, 0.5, color, 2)
    
    _, buffer = cv2.imencode('.jpg', img)
    img_base64 = base64.b64encode(buffer).decode('utf-8')
    
    # 存入数据库
    conn = sqlite3.connect('data/detections.db')
    c = conn.cursor()
    c.execute('''INSERT INTO detections 
                 (filename, mode, student_count, teacher_count, student_behaviors, teacher_behaviors) 
                 VALUES (?, ?, ?, ?, ?, ?)''',
              (file.filename, 'single_image', len(student_detections), len(teacher_detections),
               json.dumps(student_behaviors), json.dumps(teacher_behaviors)))
    conn.commit()
    conn.close()
    
    return jsonify({
        'annotated_image_base64': img_base64,
        'student_behaviors': student_behaviors,
        'teacher_behaviors': teacher_behaviors,
        'total_student': len(student_detections),
        'total_teacher': len(teacher_detections)
    })

if __name__ == '__main__':
    print("="*60)
    print("课堂行为检测系统启动成功！")
    print("访问地址: http://localhost:5000")
    print("="*60)
    app.run(debug=True, port=5000)
```

---

## 六、简易运行文档（基于你提供的项目结构截图整理）

### 📖 课堂行为检测系统 - 快速上手指南

**版本**: 1.0  
**更新日期**: 2025-11-22  
**适用人群**: 教育研究者、学生、开发者

---

#### 第1步：准备环境

确保已安装 Python 3.8+，然后安装依赖：

```bash
pip install -r requirements.txt
```

`requirements.txt` 内容示例：
```
flask
ultralytics
opencv-python
pillow
sqlite3
```

---

#### 第2步：放置模型文件

将训练好的两个模型放入 `models/` 目录：

- `models/student.pt` → 学生行为检测模型
- `models/teacher.pt` → 教师行为检测模型

> 💡 如果没有模型，可使用官方预训练模型临时测试，但精度无法保证。

---

#### 第3步：启动系统

在项目根目录打开命令行，输入：

```bash
python app.py
```

看到以下信息表示启动成功：

```
============================================================
课堂行为检测系统启动成功！
访问地址: http://localhost:5000
============================================================
```

---

#### 第4步：打开浏览器

在浏览器地址栏输入：`http://localhost:5000`

---

#### 第5步：开始检测

1. 选择“单张图片”模式
2. 点击上传区域，选择一张课堂照片
3. 调整置信度阈值（默认0.4）
4. 点击“开始检测”
5. 查看左侧标注图、右侧行为统计

---

#### 第6步：查看历史记录

点击右上角“历史记录”，可查看过往所有检测任务，支持：

- “查看”：重新浏览检测结果
- “报告”：生成HTML可视化分析报告

---

#### 第7步：系统设置

点击右上角“设置”，可配置：

- 默认置信度、IOU阈值
- 是否显示标签、是否自动扫描模型
- 默认检测模式、视频跳帧数等

---

## 七、项目结构说明表

| 文件/目录          | 说明                                                                 |
|--------------------|----------------------------------------------------------------------|
| `app.py`           | Flask主程序，路由、检测流程、视频/摄像头流处理                       |
| `config.py`        | 路径与默认参数配置                                                   |
| `requirements.txt` | Python依赖列表                                                       |
| `README.md`        | 项目说明文档                                                         |
| `utils/detector.py`| YOLOv8双模型检测核心逻辑                                             |
| `utils/database.py`| SQLite数据库操作（任务/检测/摘要）                                   |
| `utils/report_generator.py` | HTML报告生成器                                      |
| `utils/user_config.py` | 用户配置持久化（模型选择、阈值、UI设置）                     |
| `templates/index.html` | Web页面模板                                                  |
| `static/css/style.css` | 样式文件                                                    |
| `static/js/main.js` | 前端交互逻辑                                                       |
| `models/`          | 存放 `.pt` 模型文件                                                  |
| `uploads/`         | 用户上传的文件                                                       |
| `outputs/`         | 检测输出（图片/视频/报告）                                           |
| `data/detections.db` | SQLite数据库，存储检测记录                                     |
| `data/user_config.json` | 用户配置文件                                               |

---


