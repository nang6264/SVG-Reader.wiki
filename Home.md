# ## ### # # # Welcome to the SVG-Reader wiki!

Assign roles and responsibilities:

Member 1: Build SVG Parser 

 - viết lớp SVG Parser với nhiệm vụ là đọc và phân tích dữ liệu từ file .
 - Trích xuất các thẻ SVG: <circle>, <rect>, <line>, <polygon>, <path>,...
 - Lưu thông tin thuộc tính (cx, cy, r, fill, stroke,...)
 - Kiểm tra tính hợp lệ của file SVG (đóng/mở thẻ, cú pháp, lỗi file...).

Member 2: Build Renderer 

 - Xây dựng lớp SVGRenderer dùng để vẽ các đối tượng SVGElement ra cửa sổ.
 - Cài đặt hàm draw() tương ứng cho từng lớp con (Circle, Rect,...).
 - Xử lý màu (fill, stroke), độ dày, kích thước, tỷ lệ khung hình.
 - Viết hàm test hiển thị thử file SVG mẫu.
 - zoom in/out , rotate. 

Member 3: 

 - Thiết kế lớp trừu tượng SVGElement và các lớp con: Circle, Rect, Line, Polygon, Path
 - Cài đặt kế thừa & đa hình: Mỗi lớp con override hàm draw(SVGRenderer&) riêng.
 - Viết comment rõ ràng cho từng class.
 - Tạo constructor đọc thuộc tính từ std::map<std::string, std::string>.

Member 4: 

 -  Vẽ  UML class diagram
 - Gọi SVGParser để đọc file .svg.
 - Lưu danh sách các SVGElement.
 - Truyền chúng cho SVGRenderer để hiển thị.
 - Lắng nghe input người dùng (zoom, rotate, mở file khác, thoát,...).
 - viết main.cpp

