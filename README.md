# Mô hình quán cafe 3D

Công cụ dựng mô hình quán cafe dạng 3D ngay trên trình duyệt. Bạn tải bản vẽ tay làm nền, đặt bàn ghế, quầy, cầu thang, đồ decor lên từng tầng rồi xoay và xem mô hình từ nhiều góc. Không cần cài đặt, không cần máy chủ.

## Tính năng

- **Chia tầng**: Tầng 1, Tầng 2 và Mái, mỗi tầng có mặt bằng và vật thể riêng. Có thể ẩn các tầng phía trên để nhìn rõ tầng đang làm.
- **Bản vẽ tay làm nền**: tải ảnh bản vẽ lên từng tầng, chỉnh độ mờ để đặt vật thể theo đúng bố cục.
- **Thư viện vật thể có sẵn**: khối cơ bản, cầu thang, bàn, ghế, quầy và thiết bị, tường, cửa, kính, đồ trang trí (danh sách bên dưới).
- **Gán ảnh lên vật thể**: dùng ảnh chụp thật của quầy line, đồ decor... phủ lên các hình khối.
- **Chỉnh sửa trực tiếp**: kéo vật thể trên sàn để di chuyển, chỉnh kích thước, độ cao, độ nâng, góc xoay, màu, độ trong suốt, lật gương, nhân đôi, xóa.
- **Tự động lưu** trong trình duyệt, mở lại trang là còn.

## Chạy thử

1. Tải về file `index.html`.
2. Mở bằng trình duyệt (Chrome, Edge, Safari, Firefox).

Cần có Internet vì trang tải thư viện Three.js và phông chữ từ CDN.

## Đưa lên GitHub Pages

1. Tạo repository mới trên GitHub, tải lên `index.html` và `README.md`.
2. Vào **Settings → Pages**.
3. Ở mục **Build and deployment**, chọn **Deploy from a branch**, chọn nhánh `main` và thư mục `/ (root)`, rồi lưu.
4. Sau ít phút, trang chạy tại `https://<tên-tài-khoản>.github.io/<tên-repository>/`.

## Cách dùng

1. **Chọn tầng** bằng ba tab phía trên mô hình.
2. **Đặt kích thước mặt bằng** (dài × rộng, đơn vị mét) và tải bản vẽ tay làm nền nếu có. Khi tải bản vẽ, chiều rộng tầng tự khớp tỉ lệ ảnh. Hãy nhập chiều dài thật để đúng kích thước.
3. **Thêm vật thể** từ mục "Thêm vật thể vào tầng này".
4. **Kéo vật thể** trên sàn để di chuyển. Kéo vào nền để xoay mô hình, cuộn hoặc chụm hai ngón để phóng to.
5. **Chỉnh chi tiết** ở mục "Vật thể đang chọn": tên, hình khối, màu, kích thước, độ nâng, góc xoay, độ trong, lật gương.
6. **Gán ảnh** bằng nút "Gán ảnh lên vật thể". Nên dùng ảnh chụp thẳng, nền đơn giản vì ảnh được phủ lên toàn bộ các mặt của khối.

Một tầng cao 3,2 m. Cầu thang mặc định cao 3,2 m để nối hai tầng. Muốn đặt vật nhỏ lên quầy, dùng thanh "Nâng lên" (quầy line cao 1,05 m).

## Thư viện vật thể

| Nhóm | Vật thể |
| --- | --- |
| Khối cơ bản | Hộp chữ nhật, trụ tròn, cầu, nón |
| Cầu thang | Thang thẳng, chữ L, xoắn ốc (tròn) |
| Bàn | Bàn tròn, bàn vuông, bàn dài, bàn cao kiểu bar |
| Ghế | Ghế có tựa lưng, ghế đẩu, sofa đôi, ghế bành |
| Quầy và thiết bị | Quầy line, quầy chữ L, quầy chữ U, máy pha cà phê, máy xay, tủ bánh, tủ lạnh, tủ trưng bày, xe đẩy, bảng menu |
| Tường, cửa, kính, lan can | Tường, cửa gỗ, cửa kính khung, cửa sổ khung, vách kính, cột, lan can |
| Trang trí | Cây cảnh, đèn thả, dù che nắng, kệ, thảm tròn |

Mọi vật thể đều đổi được sang hình khối khác bằng ô "Hình khối", và có thanh "Độ trong" để làm kính hoặc vách mờ.

## Thông tin kỹ thuật

- Một file HTML duy nhất, không cần build.
- Dùng [Three.js](https://threejs.org/) 0.128.0 (kèm OrbitControls) tải qua jsDelivr, phông chữ Be Vietnam Pro từ Google Fonts.
- Dữ liệu (vật thể, bản vẽ nền, ảnh đã gán) lưu trong `localStorage` của trình duyệt. Ảnh được thu nhỏ còn tối đa 1280 px để nhẹ dung lượng.

## Hạn chế hiện tại

- Dữ liệu chỉ lưu trên đúng trình duyệt và thiết bị đang dùng. Xóa dữ liệu trình duyệt thì mất. Chưa có nút xuất hoặc nhập file dự án.
- Chưa có nút xuất ảnh hoặc video của mô hình.
- Các hình ghép như cầu thang, ghế co giãn theo kích thước, nên độ dày chân hoặc bậc đổi theo. Nên đặt kích thước thực tế thay vì kéo giãn quá nhiều.
- Lan can chỉ có dạng thẳng, chưa nghiêng theo độ dốc cầu thang.
- Chưa có tường tự động quanh mặt bằng. Tường, cửa dựng bằng các vật thể có sẵn.
