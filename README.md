# labmanager-25S1020005
Chương trình Python quản lý việc mượn, trả thiết bị của Phòng Lab Khoa Tin học. Hỗ trợ mượn thiết bị, xem danh sách thiết bị đang được mượn và trả thiết bị có tính tiền phạt khi giữ quá hạn.
# lab-manager-[MSSV]

- Họ tên: DANG PHUONG ANH 
- Mã sinh viên: 25S1020005
- Lớp: [Lớp]


## Tính năng
1. **Mượn thiết bị** (`muon_thiet_bi`): lưu người mượn và số ngày mượn. Trả về `False` nếu thiết bị không tồn tại hoặc đang có người mượn.
2. **Xem thiết bị đang mượn** (`xem_dang_muon`): in danh sách các thiết bị đang được mượn và trả về số lượng.
3. **Trả thiết bị** (`tra_thiet_bi`): tính tiền phạt theo số ngày giữ quá hạn (`MUC_PHAT` mỗi ngày). Trả về `0` nếu không quá hạn, `-1` nếu thiết bị không tồn tại hoặc chưa được mượn.

## Cách chạy
python app.py