# VietnameseToneRecognition

Khung thư mục đồ án nhận dạng sáu thanh điệu, âm tiết đơn và liên tục. Các module Python và notebook là khung chưa triển khai; CSV chưa có dữ liệu. Mô hình và ảnh kết quả chỉ được tạo sau thực nghiệm.

## Cài đặt (PowerShell)
Kích hoạt môi trường ảo: ```.\.venv\Scripts\Activate.ps1```
Cài đặt thư viện: ```python -m pip install --upgrade pip``` & ```python -m pip install -r requirements.txt```

Chọn Python Interpreter trong VS Code
- Nhấn Ctrl + Shift + P.
- Tìm Python: ```Select Interpreter```
- Chọn ```Enter interpreter path```
- Chọn file ```.venv\Scripts\python.exe``` trong thư mục đồ án.

## Hướng triển khai

Thu âm → tiền xử lý → phân đoạn → F0/MFCC/RMS/ZCR → chia theo người nói → KNN/Decision Tree/Random Forest/SVM RBF → validation → test → Streamlit.
# VietnameseToneRecognition
