### **Base URL:** `http://localhost:8080`

---

| Endpoint | Method | Mô tả | Request body mẫu | Response body mẫu (Thành công) | Status codes |
| --- | --- | --- | --- | --- | --- |
| **/products** | GET | Lấy tất cả sản phẩm | *Không có* | [\n  {\n    "id": 1,\n    "name": "Bút",\n    "price": 5000\n  }\n] | 200, 500 |
| **/products/{id}** | GET | Lấy sản phẩm theo ID | *Không có* | {\n  "id": 1,\n  "name": "Bút",\n  "price": 5000\n} | 200, 404 |
| **/products** | POST | Tạo mới sản phẩm | {\n  "name": "Sách",\n  "price": 30000\n} | {\n  "id": 2,\n  "name": "Sách",\n  "price": 30000\n} | 201, 400 |
| **/products/{id}** | PUT | Cập nhật toàn bộ sản phẩm | {\n  "name": "Sách Update",\n  "price": 40000\n} | {\n  "id": 2,\n  "name": "Sách Update",\n  "price": 40000\n} | 200, 400, 404 |
| **/products/{id}** | PATCH | Cập nhật một phần sản phẩm | {\n  "price": 99999\n} | {\n  "id": 2,\n  "name": "Sách Update",\n  "price": 99999\n} | 200, 404 |
| **/products/{id}** | DELETE | Xóa sản phẩm theo ID | *Không có* | *Không có body* | 204, 404 |

---