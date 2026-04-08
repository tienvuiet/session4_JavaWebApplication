Bản thiết kế I/O 
Sơ đồ tổng quát:
URL -> Controller -> ModelMap  -> View 

Chi tiết luồng dữ liệu:

Dữ liệu vào từ URL:

category (Ví dụ: "chay")

limit (Ví dụ: 10)

Controller đẩy vào ModelMap:

Giá trị category -> Đẩy vào Key: "category"

Giá trị limit -> Đẩy vào Key: "limit"

Giá trị thông báo -> Đẩy vào Key: "message"

File View (JSP):

Tên file: productList.jsp

Cơ chế hiển thị: Dùng biểu thức ${key} để lấy dữ liệu từ ModelMap và in ra HTML