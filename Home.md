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

****Giai Đoạn 2: ****

Member 1:

 Bổ sung và hiện thực hóa thuộc tính transform cho tất cả các đối tượng hình học. Xây dựng hệ thống ma trận biến đổi và tích hợp nó vào quá trình hiển thị.
Nhiệm vụ Cụ thể:

-Thiết kế Lớp Ma trận: Tạo lớp hoặc cấu trúc TransformMatrix để lưu trữ ma trận biến đổi đồng nhất 
-Toán học Biến đổi: Triển khai các hàm tạo ma trận cho ba phép biến hình:
    + translate(x, y) (tịnh tiến).
    + rotate(d) (xoay theo độ).
    + scale(d) hoặc scale(x, y) (thay đổi tỉ lệ).
- Phân tích Cú pháp transform: Viết hàm để phân tích chuỗi thuộc tính transform (ví dụ: "translate(-100, 200)" ). Hàm này phải xử lý việc nhân tích lũy các ma trận theo đúng thứ tự khai báo.
- Tích hợp Hiển thị: Cập nhật lớp cơ sở SVGElement và phương thức Render() để áp dụng ma trận biến đổi tổng hợp lên tất cả các tọa độ của hình trước khi vẽ.

Member 2:

Thành viên này tập trung vào việc bổ sung cấu trúc phức hợp Group (<g>)  bằng cách sử dụng Composite Pattern, xử lý việc kế thừa và áp dụng thuộc tính chung.

Nhiệm vụ Cụ thể:

- Triển khai Lớp Group: Tạo lớp Group kế thừa từ lớp cơ sở SVGElement và chứa một danh sách các đối tượng đồ họa con (SVGElement*).
- Xử lý Cấu trúc Cây: Viết logic phân tích cú pháp để nhận dạng và đính kèm các đối tượng con (kể cả <g> lồng nhau ) vào đối tượng Group này.
- Kế thừa Thuộc tính: Thiết lập cơ chế xử lý các thuộc tính chung của g (như stroke, fill, transform, v.v. ). Logic phải đảm bảo thuộc tính của group được áp dụng cho các đối tượng con, và thuộc tính riêng của con sẽ ghi đè thuộc tính của group.
- Áp dụng transform Tích lũy: Đảm bảo khi hiển thị, ma trận transform của Group được nhân với ma trận transform của đối tượng con để tạo hiệu ứng biến hình lồng nhau.

Member 3: 

Thành viên này chịu trách nhiệm bổ sung đối tượng Path  và thuật toán vẽ đường cong.

Nhiệm vụ Cụ thể:

- Thiết kế Lớp Lệnh: Thiết lập lớp trừu tượng PathCommand và các lớp con cụ thể để đại diện cho các lệnh đường dẫn (M, L, C, Z, v.v.).
- Phân tích Chuỗi d="...": Viết module phân tích cú pháp để chuyển chuỗi d  thành một danh sách các đối tượng PathCommand.
- Triển khai Lệnh Đường thẳng:
     + MoveTo (M): Đi đến một điểm và thiết lập Điểm Hiện tại.
     + LineTo (L, H, V): Vẽ đường thẳng từ Điểm Hiện tại đến điểm đích.
     + ClosePath (Z): Vẽ đường thẳng nối điểm cuối đến điểm đầu tiên của Path.
- Thuật toán Bezier: Triển khai lệnh CurveTo (C). Viết thuật toán tính toán và vẽ Đường cong Bezier bậc 3 dựa trên Điểm Hiện tại và 3 điểm input.

Member 4: 
Thành viên này có trách nhiệm đảm bảo chất lượng và tính tương thích của cả ba mô-đun mở rộng.
Nhiệm vụ Cụ thể:

- Kiểm thử Đơn vị (transform): Viết các bài kiểm tra xác minh tính chính xác của phép nhân ma trận và các hàm tạo ma trận cơ bản (translate, rotate, scale).
- Kiểm thử Đơn vị (Path): Tạo các mẫu d="..." phức tạp (bao gồm cả Bezier) để xác minh rằng các lệnh được phân tích cú pháp và hiển thị đúng.
- Kiểm thử Tích hợp (Group): Tạo các file SVG mẫu có cấu trúc lồng nhau (Group lồng Group)  và các trường hợp thử nghiệm việc kế thừa/ghi đè thuộc tính (stroke, fill) và tích lũy transform.
- viết báo cáo.


****Giai Đoạn 3: ****

Member 1: Xử lý Linear Gradient

phụ trách: Đào Ngọc Hưng -24120325

nhiệm vụ chính: Đọc và parse thẻ <linearGradient> và các thẻ <stop> bên trong từ file SVG.

Xử lý các thuộc tính: x1, y1, x2, y2, offset, stop-color.

Áp dụng thuật toán tô màu chuyển sắc (gradient) lên các hình cơ bản (rect, circle, path).