# Chess Piece Classification and Segmentation

Dự án này xây dựng một ứng dụng web bằng Streamlit để nhận diện và phân đoạn quân cờ trên ảnh sử dụng hai mô hình học sâu:

- Phân loại quân cờ bằng ResNet50
- Phân đoạn vùng quân cờ bằng Mask R-CNN

Ứng dụng cho phép người dùng tải ảnh lên, xem kết quả phân loại cùng độ tin cậy và xem mask nhị phân của các quân cờ được phát hiện.

---

## Tổng quan

- Ứng dụng Computer Vision trong nhận diện vật thể
- Mô hình phân loại hình ảnh bằng Transfer Learning
- Mô hình segmentation với Mask R-CNN
- Xây dựng giao diện web bằng Streamlit

---

## Tính năng chính

- Tải ảnh lên từ máy tính
- Phân loại loại quân cờ chính trong ảnh
- Hiển thị độ tin cậy của dự đoán
- Phân đoạn quân cờ và tạo mask nhị phân
- Điều chỉnh ngưỡng tin cậy cho kết quả segmentation
- Giao diện đơn giản, dễ dùng trên trình duyệt

---

## Mô hình sử dụng

- Phân loại: ResNet50 fine-tuned
- Phân đoạn: Mask R-CNN (ResNet50-FPN)
- Mục tiêu hiện tại: phân biệt quân cờ với nền, đồng thời dự đoán loại quân cờ chính trong ảnh

---

## Cấu trúc thư mục

```text
Chess-Pieces-Classification-main/
├── app.py                     # Ứng dụng Streamlit chính
├── requirements.txt           # Danh sách thư viện cần cài đặt
├── README.md                  # Tài liệu dự án
├── ChessPieces_Dataset/       # Dữ liệu huấn luyện và kiểm thử
├── dataset_split/             # Dữ liệu đã chia tập train/val/test
├── images/                    # Ảnh minh họa
├── masks/                     # Mask minh họa
├── *.ipynb                    # Notebook huấn luyện và thử nghiệm
└── weight/                    # Thư mục chứa file trọng số mô hình (bị ignore khi push)
```

---

## Yêu cầu môi trường

- Python 3.10 hoặc 3.11
- pip đã được cài đặt
- CUDA hỗ trợ nếu bạn muốn chạy trên GPU (tùy chọn)

---

## Cài đặt

### 1. Clone repository

```bash
git clone https://github.com/PhucBaogithub/Chess_Piece_Classification_and_Segmentation.git
cd your-repository
```

### 2. Tạo môi trường ảo

Windows:

```bash
python -m venv .venv
.venv\Scripts\activate
```

Linux/macOS:

```bash
python -m venv .venv
source .venv/bin/activate
```

### 3. Cài đặt thư viện

```bash
pip install -r requirements.txt
```

> Nếu môi trường của bạn gặp lỗi liên quan đến PyTorch hoặc Detectron2, hãy kiểm tra lại phiên bản Python và cài đặt theo hướng dẫn chính thức của PyTorch.

---

## Chạy ứng dụng

### 4. Tạo thư mục trọng số

Tạo thư mục weight/ và đặt các file trọng số vào đó:

```text
weight/
├── chess_classifier_resnet_finetuned.pth
└── chess_segmentation_rcnn_finetuned.pth
```

### 5. Khởi động Streamlit

```bash
streamlit run app.py
```

Sau đó mở trình duyệt và truy cập địa chỉ được Streamlit hiển thị, thường là:

```text
http://localhost:8501
```

---

## Cách sử dụng

1. Tải lên một ảnh có quân cờ hoặc bàn cờ
2. Xem kết quả phân loại ở bên trái
3. Xem kết quả segmentation ở bên phải dưới dạng mask đen trắng
4. Điều chỉnh thanh trượt ngưỡng để thay đổi mức độ phát hiện

---

## Hạn chế hiện tại

- Phân loại dựa trên toàn bộ ảnh có thể không chính xác nếu ảnh chứa nhiều quân cờ
- Mô hình segmentation hiện đang phát hiện vùng quân cờ chứ chưa phân biệt đầy đủ từng loại quân cờ như lớp riêng biệt
- Phân đoạn đang chạy trên CPU trong ứng dụng này, nên tốc độ có thể chậm hơn khi dùng GPU

---

## Notebook liên quan

Các file notebook trong thư mục gốc có thể giúp bạn hiểu quy trình huấn luyện và thử nghiệm:

- chess-pieces-classification_resnet50.ipynb
- chess_segmentation_rcnn.ipynb
- chess-segmentation-unet-resnet50.ipynb
- resnet50_custom_chess_classification.ipynb

---

## Đóng góp

Nếu bạn muốn cải thiện dự án, hãy fork repository, tạo branch mới và mở Pull Request.

---

# Tài liệu tham khảo

## ResNet50

He, K., Zhang, X., Ren, S., & Sun, J. (2016). Deep Residual Learning for Image Recognition.

https://arxiv.org/abs/1512.05525

## Mask R-CNN

He, K., Gkioxari, G., Dollár, P., & Girshick, R. (2017). Mask R-CNN.

https://arxiv.org/abs/1703.06870

## PyTorch torchvision

PyTorch torchvision documentation

https://pytorch.org/vision/stable/index.html

## Streamlit

Streamlit official documentation

https://docs.streamlit.io/

## OpenCV

OpenCV documentation

https://docs.opencv.org/

---

## Tác giả

**Phúc Bảo**

Đồ án xây dựng hệ thống phân loại và phân đoạn sử dụng mô hình Deep Learning ResNet50 và Mask R-CNN.
