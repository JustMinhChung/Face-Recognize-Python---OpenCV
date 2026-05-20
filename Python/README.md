# Python Project

Nhận diện khuôn mặt với các tính năng quản lý kho dữ liệu cơ bản.
Thêm tính năng nhận diện qua camera

## Features

- Thêm gương mặt vào kho dữ liệu bằng cách import ảnh và đặt tên.
- Camera (webcam) nhận diện khuôn mặt theo dữ liệu đã huấn luyện.
- Nhập ảnh để nhận diện nhiều khuôn mặt cùng lúc.
- Hiển thị ô vuông màu xanh lá cho khuôn mặt đã có trong kho và màu đỏ cho khuôn mặt chưa nhận diện được.

## Setup

1. Create a virtual environment:
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```
2. Install dependencies:
   ```powershell
   python -m pip install -U pip
   python -m pip install -r requirements.txt
   ```
3. Run the app:
   ```powershell
   python -m src.app.main
   ```
4. Run tests:
   ```powershell
   pip install pytest
   pytest
   ```

