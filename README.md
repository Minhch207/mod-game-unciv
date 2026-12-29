# Thanh Van Tong — Tu Tiên (Unciv base ruleset mod)

Mod ruleset nền cho **Unciv** (Gods & Kings), thêm nền văn minh **Thanh Van Tong** theo hướng tu tiên: một đơn vị `Tien Nhan` duy nhất với 6 cảnh giới Tu Vi, hệ thống Tu Tâm cho phàm nhân, công trình hộ pháp và vũ khí `Dai Nhan Am`.

![Preview](preview.jpg)

**Tương thích:** Unciv **5.0.11** (bản phát hành mới nhất) và 5.0.7 — đã kiểm tra bằng Ruleset Validator và chạy thử headless.
**Base ruleset:** Gods & Kings (`isBaseRuleset: true`). Các nền văn minh gốc giữ nguyên cơ chế và cây nâng cấp G&K.

## Cài đặt

### Qua GitHub (khuyến nghị)

1. Đưa toàn bộ thư mục này lên một repository GitHub (giữ nguyên cấu trúc thư mục).
2. Trong Unciv, mở **Mods** → **Download mod from URL** và dán URL repository.
3. Bật mod **Thanh Van Tong**, chọn làm **Base ruleset**, sau đó tạo game mới và chọn nền văn minh Thanh Van Tong.

### Thủ công

1. Chép thư mục mod vào thư mục mods của Unciv.
2. Trong menu Mods, bật mod **Thanh Van Tong** và chọn làm **Base ruleset**.
3. Tạo game mới và chọn nền văn minh Thanh Van Tong.

## Nội dung chính

### 1. Tu Vi — 6 cảnh giới trên 1 đơn vị `Tien Nhan`

| Cảnh giới | Strength | Move | Range | Anti-Air |
|---|---:|---:|---:|---|
| Luyen Khi | 30 | 3 | 1 | 0% |
| Truc Co | 50 | 3 | 1 | 0% |
| Kim Dan | 65 | 5 | 3 | 20% / 0 ô |
| Nguyen Anh | 100 | 9 | 6 | 50% / 2 ô |
| Hoa Than | 150 | 11 | 10 | 100% / 10 ô |
| Hop The | 250 | 14 | 12 | 100% / 10 ô |

- `Tien Nhan` là đơn vị ranged nhưng vẫn chiếm được thành phố (không phá thành).
- Mỗi lần lên cảnh giới mới hồi 50 HP.
- Kim Đan trở lên đi trên nước không cần embark; Nguyên Anh trở lên bỏ chi phí địa hình; Luyện Khí không tốn movement khi lên bờ.
- Chỉ civ Thanh Van Tong sản xuất được `Tien Nhan` (Luyện Khí từ Renaissance, Trúc Cơ miễn phí từ Atomic). Các cảnh giới cao hơn chỉ lên bằng XP.
- Tự động nhận XP mỗi lượt (70% cơ hội): 12/25/22/16/20/20 XP theo cảnh giới, chỉ bắt đầu từ Renaissance.
- Lúc lập quốc được tặng 1 `Tien Nhan` cấp Nguyên Anh.

### 2. Tu Tâm — con đường phàm nhân

9 đơn vị phàm nhân của Thanh Van Tong (`Vo Si`, `Thuong Binh`, `Kiem Si`, `Thich Binh`, `Dai Kiem Si`, `Cung Thu`, `Lien Cung Thu`, `No Thu`, `Trinh Sat`) dùng chung cây Tu Tâm gồm 6 cấp mua bằng XP:

`Tam luu → Nhi luu → Nhat luu → Tuyet dinh → Tam hoa tu dinh → Ngu khi trieu nguyen`

- Tổng cộng +38 Strength; Tam hoa tu dinh +1 Movement.
- Tự nhận XP mỗi lượt (70% cơ hội): 6/6/12/11/8/10/10 XP.
- Phàm nhân đạt `Ngu khi trieu nguyen` có thể nâng cấp thành `Tien Nhan` khi đã có tech `Tu Vi` (giữ nguyên Tu Tâm khi đắc đạo).

### 3. Công trình

- `Dai Tran Ho Phap Nguyen Anh` — thay Arsenal: +30 HP, +0 CS, cần Castle.
- `Dai Tran Ho Phap Tong Mon` — thay Military Base: +25 HP, +0 CS, cần công trình trên; giảm 80% tổn thất dân số khi bị nuke.
- `Chap Phap Quan` — thay Constabulary; giảm 40% hiệu quả gián điệp địch trong thành phố. Civ Thanh Van Tong không xây được Police Station.

### 4. `Dai Nhan Am` — thay Atomic Bomb

- Cost 600, tech Nuclear Fission, sức mạnh nuke 1, bán kính nổ 2, không cần Manhattan Project.
- Chỉ civ Thanh Van Tong sở hữu; civ khác vẫn dùng Atomic Bomb gốc.

## Cấu trúc thư mục

```text
.
├── jsons/            # Dữ liệu ruleset (Units, Buildings, Nations, ...)
├── Images/           # Icon unit, công trình, nền văn minh, promotion
├── game.atlas        # Atlas sprite
├── game.png          # Ảnh atlas
├── preview.jpg       # Ảnh preview cho GitHub / Unciv
├── README.md
├── Credits.md
└── LICENSE
```

## Giới hạn đã biết (không thể tránh bằng dữ liệu Unciv)

- **Fallout:** `Dai Nhan Am` dùng cơ chế nuke thật của game nên vẫn để lại Fallout; Unciv không có unique tắt fallout.
- **Giảm tổn thất dân số khi nuke:** hiệu lực với đòn nuke có sức mạnh ≤ 2. Đòn mạnh hơn có thể phá hủy thành phố trước khi tính tổn thất dân số (thành thủ đô được bảo vệ khỏi bị phá hủy).
- **Gián điệp:** `[-40]% enemy spy effectiveness` giảm cả hiệu quả lẫn tốc độ ăn cắp công nghệ của gián điệp địch, không chỉ riêng tốc độ.
- **Chi phí promotion:** Unciv cố định giá promotion theo số thứ tự (N×10 XP) và chỉ cho phép modifier ở cấp nền văn minh, nên giá được xấp xỉ bằng 2 unique: trước Renaissance +20%, từ Renaissance +200%. Hệ quả: Tu Tâm tốn 12/24/36/48/60/72 XP; Tu Vi tốn 30/60/90/120/150/180 XP. Mọi promotion khác của civ này từ Renaissance cũng chịu hệ số ×3.
- **Promotion miễn phí:** không tăng `numberOfPromotions`, nên `Tien Nhan` mua cảnh giới đầu tiên với giá của cấp #1; phàm nhân sau khi đắc đạo (đã mua 6 cấp Tu Tâm) tốn 210 XP cho cảnh giới Tu Vi đầu tiên.
- **Auto-XP của Tiên Nhân** chỉ bắt đầu từ Renaissance để tránh việc đơn vị khởi đầu mua cảnh giới cao với hệ số XP rẻ trước Renaissance. XP kiếm từ chiến đấu trước Renaissance vẫn có thể dùng để mua cảnh giới.
- **Đi biển:** Unciv không có cơ chế tàu chở unit đường bộ; "cần thuyền" được mô phỏng bằng tech hàng hải (mở Ocean) và phí disembark.
- **Temple of Artemis:** bonus sản xuất cung thủ của G&K không áp dụng cho 3 đơn vị cung thủ `Pham Nhan` vì khác `unitType`.
- **Đơn vị hiện đại:** chỉ civ Thanh Van Tong bị cấm xây; các civ khác và thành bang vẫn dùng bình thường. Các file JSON G&K được chép nguyên bản (có comment/trailing comma) — Unciv đọc bình thường.

## Đóng góp & giấy phép

Xem [Credits.md](Credits.md) để biết nguồn art và giấy phép từng thành phần. Mã nguồn và dữ liệu mod phát hành theo [LICENSE](LICENSE) (MIT).
