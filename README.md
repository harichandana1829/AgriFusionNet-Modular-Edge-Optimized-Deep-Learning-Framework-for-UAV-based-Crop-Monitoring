# AgriFusionNet-Modular-Edge-Optimized-Deep-Learning-Framework-for-UAV-based-Crop-Monitoring
AgriFusionNet is an open-source framework designed for precision agriculture applications, integrating UAV-based leaf detection, segmentation, and disease/nutrient deficiency classification into a single pipeline. It is optimized for both real-time mobile/edge deployment and offline GPU processing.
Installation Dependencies
Python 3.10+

PyTorch >= 2.0

Ultralytics YOLOv8

OpenCV >= 4.5

NumPy, Pandas, Matplotlib

TensorFlow Lite (for mobile deployment)

FastAPI (optional, for server-based inference)

Install requirements:

pip install -r requirements.txt

Training YOLOv8 Detector

python train_detector.py --data data/bottle_gourd.yaml --epochs 100 --img 640

Running Inference

python detect.py --source test_images/ --weights best.pt --save

Leaf Health Classification

python classify.py --source segmented_leaves/ --weights mobilenetv2_best.pth

Citation
@article{YourName2025AgriFusionNet,
  title={AgriFusionNet: A Modular, Edge-Optimized Deep Learning Framework for UAV-Based Crop Monitoring},
  author={Hari Chandana Pichhika, Priyambada Subudhi, Raja Vara Prasad Yerra},
  journal={The Visual Computer},
  year={2025},
  doi={10.xxxx/zenodo.xxxxx}
}
