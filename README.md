# Yolov8 Object Tracking (Video, Iamge & Webcam)

This project implements real-time object detection and tracking using YOLOv8 (You Only Look Once version 8), one of the most advanced and efficient object detection models available. The system can track multiple objects across video frames, images, and live webcam feeds, making it suitable for various computer vision applications such as surveillance, traffic monitoring, and automated analysis.

**Key Features:**
- Real-time object detection and tracking using YOLOv8
- Support for multiple input sources: video files, images, webcam, and external cameras
- Multi-object tracking with unique ID assignment
- Easy-to-use command-line interface
- Customizable model selection (YOLOv8s, YOLOv8m, etc.)

### Steps to run Code

- Install the required pakages
```bash
pip install -r requirements.txt
```

- Do tracking with the mentioned command below
```bash
#video file
python yolo\v8\detect\detect_and_trk.py model=yolov8s.pt source="test.mp4" show=True

#imagefile
python yolo\v8\detect\detect_and_trk.py model=yolov8m.pt source="path to image"

#Webcam
python yolo\v8\detect\detect_and_trk.py model=yolov8m.pt source=0 show=True

#External Camera
python yolo\v8\detect\detect_and_trk.py model=yolov8m.pt source=1 show=True
```

- Output file will be created in the `runs/detect/train` with the original filename


### Results
<table>
  <tr>
    <td>YOLOv8s Object Tracking</td>
  </tr>
  <tr>
    <td><img src="runs\detect\train9\Highways.jpg"></td>
  </tr>
 </table>

