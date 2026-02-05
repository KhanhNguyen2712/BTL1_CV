# BTL1 - Lọc ảnh trong miền không gian và miền tần số

Bài tập lớn môn Thị giác máy tính. Nội dung chính là khảo sát các kỹ thuật lọc ảnh
low-pass và high-pass trong miền không gian, cùng Gaussian low-pass/high-pass trong
miền tần số (FFT). Thực nghiệm trên nhiều ảnh màu và ảnh xám, so sánh kết quả.

## Nội dung chính
- Low-pass (miền không gian): Mean filter, Gaussian filter.
- High-pass (miền không gian): Laplacian, Sobel (magnitude).
- Lọc miền tần số: Gaussian LPF/HPF dựa trên khoảng cách tới tâm phổ.
- Đánh giá trực quan trên nhiều ảnh đầu vào (1–4.jpg).

## Cấu trúc thư mục
- `img_filtering.ipynb`: Notebook chính cho các bộ lọc low-pass/high-pass và lọc miền tần số.
- `gray_rgb_processing.ipynb`: Notebook tiền xử lý ảnh (chuyển xám, xử lý kênh màu).
- `BTL1_CV252.pdf`: Báo cáo PDF.

## Yêu cầu môi trường
- Python 3.x
- OpenCV (`cv2`)
- NumPy
- Jupyter Notebook (hoặc Google Colab)

Cài nhanh:
```bash
pip install opencv-python numpy
```

## Cách chạy
1. Mở `img_filtering.ipynb` hoặc `gray_rgb_processing.ipynb` bằng Jupyter/Colab.
2. Chạy lần lượt các cell để tạo kết quả lọc ảnh.
3. Kết quả được hiển thị trực tiếp trên notebook.

## Ghi chú
- Notebook có dùng `cv2_imshow` (Google Colab). Nếu chạy local, có thể thay bằng
  `cv2.imshow` hoặc `matplotlib`.
- Lọc miền tần số đang thực hiện trên ảnh xám; nếu cần giữ màu, có thể áp dụng theo
  từng kênh màu rồi ghép lại.

## Link notebook trên Colab
- [img_filtering.ipynb](https://colab.research.google.com/drive/1ZNSSMcQhEOyl0pVJ1S2ZzQD5g7zQ6k9S?usp=sharing)
- [gray_rgb_processing.ipynb](https://colab.research.google.com/drive/135c4DN1i-9N9sAoTAILMELQG_fLunNi0?usp=sharing)
