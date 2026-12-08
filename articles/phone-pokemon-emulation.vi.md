# Chíi trò cíi Pokémon trong giiệ xin thoh xi ci xi b long: So sánh m Chớ i cá nhân tich i wh c lầmn

**Ngôn ngữ**: [中文](phone-pokemon-emulation.md) | [English](phone-pokemon-emulation.en.md) | [日本語](phone-pokemon-emulation.ja.md) | **Tiếng Việt** | [More languages](../README.md#languages)

Một tập hợp và so sánh các tùy chọn hiện thời cho trò chơi Pokémon (Gerations 1–5) trên điện thoại. Được tổ chức như: nền   danh sách các chương trình giả lập   bốn cách để chơi   dẫn giải quyết vấn đề cụ thể  BAR .

**Languages**: [中文](phone-pokemon-emulation.md) ** Anh ngữ ** QX1XQZ  QX2XXQZ

## Nội dung

- [1. Phạm vi: trò chơi nào chạy trên điện thoại](#1-phạm-vi-trò-chơi-nào-chạy-trên-điện-thoại)
- [Nền](#nền)
- [3. Trình giả lập người máy](#3-trình-giả-lập-người-máy)
- [4. iOS giả lập](#4-ios-giả-lập)
- [Trò chơi nền tảng trình duyệt 5.](#trò-chơi-nền-tảng-trình-duyệt-5-)
- [6 Truyền từ máy tính](#6-truyền-từ-máy-tính)
- [7 Điều khiển và phụ lục](#7-điều-khiển-và-phụ-lục)
- [Vấn đề riêng 8 Pokémon](#vấn-đề-riêng-8-pokémon)
- [9 So sánh và đề nghị](#9-so-sánh-và-đề-nghị)
- [10.](#10-)
- [11. Ghi chú pháp lý](#11-ghi-chú-pháp-lý)

## 1. Phạm vi: trò chơi nào chạy trên điện thoại

| Thế hệ | Chuỗi chính | Nền tảng gốc | Điện thoại không đủ khả năng? |
|---|---|---|---|
| 1 | Đỏ / Xanh lá / vàng | Trò chơi Chàng trai | Phải, không đáng kể. |
| 2 | Vàng / bạc / tinh thể | Màu Trò chơi Chàng trai | Phải, không đáng kể. |
| 3 | Ruby / Sapphire / FireRed / Leave Green | Game Boy tiến bộ | Phải, không đáng kể. |
| 4 | Kim cương / Ngọc trai / Trái tim Vàng / Linh hồn Sillver | Nintendo DS | Phải, cần một thiết bị tốt. |
| 5 | Đen / trắng / đen / trắng 2 / 2 | Nintendo DS | Phải, cần một thiết bị tốt. |
| 6 Tiếp tục | X/Y, ORAS, Sun/Moon, kiếm/Sield, BDP, Scarlet/Violet | 3DS / chuyển đổi | Không có tùy chọn khả thi |

Trong thực tế, các thế hệ điện thoại được chơi bìa 1 đến 5, bao gồm những mục được nhớ đến một cách dễ dàng nhất. Thế hệ thứ 6 và sau này không có đường dẫn thực tế trên điện thoại: dự án Citra ban đầu bị tắt vì lý do pháp lý, và những cái nĩa của nó không được sử dụng nhiều cho phần cứng di động. Mua phần cứng thật hoặc sử dụng các kênh chính thức cho những thứ đó.

## Nền

### Trình giả lập đứng vững 2. 1 chống lại lõi

- **Pataone giả lập** mỗi người bao gồm một hệ thống (v.G. Con trai tôi! chỉ làm GBA).
- **Frontend + cccture lõi**, tiên phong bởi RetroArch, tách phần mềm từ mã mô phỏng. Cores (tự động) cắm vào mỗi hệ thống: mGBA for GBA, MlonDS for NDS, v.v...

### 2. 2 ROM, lưu và BIS

- **ROMs**: hình ảnh trò chơi theo nền tảng — `.gb` / `.gbc` cho GB/GBC, `.gba` cho GBA, `.nds` (nhiều bộ giả lập đọc trực tiếp)
- ** Trong trò chơi tiết kiệm**: được viết bằng chính trò chơi, tập tin nhị phân bình thường. GB dùng 8KB / 32KB (Gold/Sver với RTC) dùng biến thể 32KB, GBA thường 64KB / 128KB (Emerd dùng 128KB flash), NDS thay đổi mỗi trò chơi. Standalones như ZQ0QXZ; Retroach sử dụng ZQ1QZ. Hai phiên dịch trong đa số các trường hợp (đủ; đủ lớn; công cụ chuyển đổi kích cỡ sai.
- ** Tiết kiệm các tiểu bang**: chụp toàn bộ máy (S BR + CPU + V BR) tại bất cứ thời điểm nào. Chúng thuộc về một lõi giả lập và không được di chuyển qua lõi.
- **BIS**: Trình mô phỏng GB/GBC/GBA thường vận chuyển một nguồn thay thế mã nguồn mở hoặc hoạt động không có nguồn riêng. Một số cơ quan mật mã NDS yêu cầu một máy BIS chính thức (tải nó từ bàn điều khiển của bạn).

### 2. 3 tính năng chung

- **Fast- forward**: 2×–16× vận tốc để bỏ qua đối thoại, ấp trứng và xay.
- ** Mã Cheasery**: GameShark, Action Replay, and CodeSeter định dạng, tất cả được hỗ trợ rộng rãi. Mã số được gắn với bản sửa đổi chính xác trò chơi — Nhật Bản, Mỹ, và vá/ tin nhắn được phát hành mỗi khi cần mã riêng.
- **Shaders / bộ lọc**: số nguyên phóng to cho điểm ảnh mỏng; mạng LCD và CTmaters tái tạo hình dạng chu kỳ.
- ** Bản đồ input**: bố trí nút ảo, kích cỡ và độ mờ là tùy chỉnh; bộ điều khiển vật lý cho bất kỳ nút nào.

## 3. Trình giả lập người máy

Robot có hệ thống giả lập sâu nhất, sự lựa chọn thông thường trên mỗi nền tảng:

### 3. 1 GB / GBC

| Trình giả lập | Kiểu | Ghi chú |
|---|---|---|
| Pizza Boy GBC | Đứng yên | Tùy chọn thích hợp tốt nhất và lọc; phiên bản tự do là hoàn tất, trả thêm bộ lọc đánh giá cao |
| Name | Giao diện | libretro dựa trên, bao gồm GB/GBC/GBA/NDS, miễn phí và quảng cáo với thiết lập 0 |
| RtroArch | Giao diện | Gimbette và các lõi của cậu bé là chính xác nhất; nhiều thiết lập, phù hợp với thợ hàn |
| GBC.emu / Con trai già của tôi! | Đứng yên | Tùy chọn lương dài hạn, không quảng cáo |

### 3. 2 GBA

| Trình giả lập | Kiểu | Ghi chú |
|---|---|---|
| Con trai tôi! | Đứng yên | Trình giả lập GBA được sử dụng rộng rãi nhất; miễn phí với quảng cáo, được trả lương từ quảng cáo và mở khóa tất cả mọi thứ |
| Pizza Boy GBA | Đứng yên | Ứng dụng sơ cho Pizza Boy GBC, các lựa chọn video phong phú |
| GBA.emu | Đứng yên | Tùy chọn trả tiền đáng tin cậy cũ |
| Name | Giao diện | Giống như 3.1 |
| RtroArch | Giao diện | Cores: mGBA (cccuracy), gpS ( speed), VBA-M |

### 3. 3 NDS

| Trình giả lập | Kiểu | Ghi chú |
|---|---|---|
| DraStic | Đứng yên | Tiêu chuẩn thực tế cho NDS trên điện thoại; ứng dụng trả giá rẻ, năm cập nhật đều đặn, khung tối ưu cao cao |
| Name | Giao diện | Bundles DeSmuME / MelonDS lõi; sự lựa chọn tự do, nhưng yêu cầu các Soc |
| RtroArch | Giao diện | lõi của MlonDS hỗ trợ mô phỏng Wi-Fi, mặc dù thiết lập trên điện thoại có liên quan |

NDS có hai màn hình; giữ điện thoại trong bản đồ chân dung tự nhiên đến "trên màn hình + chạm màn hình dưới", phù hợp với màn hình thực đơn dưới. Chế độ nằm ngang vẽ màn hình cảm ứng tới nút hoặc vùng cảm ứng nổi.

### 3. 4 Frontends và quản lý thư viện

Đối với các bộ sưu tập lớn hơn, giao diện điều khiển tổ chức các thư viện ROM với các trang bìa nghệ thuật:

- **Daijish**: giao diện đánh bóng, tự động siêu dữ liệu huýt sáo.
- **Pegsus**: mã nguồn mở, linh hoạt chúng.
- **DIG**: Giao diện điều khiển cựu chiến binh với thư mục tự động-scan.
- **Lemuero**: tàu với tầm nhìn thư viện riêng của nó; mặc định là phòng chống thấp.

### 3.5 sức mạnh và điểm yếu

Độ mạnh: tắt hoàn toàn; tính năng tương thích và tính năng tốt nhất; lưu là tập tin thường di chuyển ở bất cứ nơi nào; hỗ trợ khả năng điều khiển tốt.

Yếu kém: bạn tự cung cấp ROM; nhiều thế hệ có nghĩa là một hoặc hai ứng dụng; phiên bản miễn phí mang quảng cáo hoặc mua kèm theo.

## 4. iOS giả lập

iOS mô phỏng trải qua ba giai đoạn: thời kỳ kinh doanh đầu (các bản nhạc bị thu hồi ngẫu nhiên), giải trí chính sách sau 2024 mang lại cho App Store, và EU nạp phụ. Ngày nay phiên bản cửa hàng là chính sách chính và phụ tải các hậu quả; có sẵn tùy theo vùng, vì vậy kiểm tra trước cửa hàng địa phương.

### Tùy chọn Lưu 4. 1

| Trình giả lập | Ghi chú |
|---|---|
| Delta | Tiêu chuẩn iOS, xuống từ GBA4iOS. Một ứng dụng bao gồm GB / GBC / GBA / GBA / NDS, với hỗ trợ điều khiển, nhiều số khác nhau tiết kiệm các trạng thái, da và tua nhanh |
| RtroArch | Trình khách libretro chính thức; cùng hàng lõi với máy tính |
| Ứng dụng đứng vững khác | Xuất hiện ở các cửa hàng khu vực; đánh giá |

### 4. 2 Nạp bên (cho vùng không có quyền lưu)

Đang nạp phần mềm bên ngoài App Store. Ba tuyến phổ biến:

- **AltStore / SideStore**: proper-Gre; chứng nhận trong 7 ngày qua, với tự động ký lại (SideStore re-vice).
- **Xdect ký**: ký với ID Apple của riêng bạn thông qua Mac; phương pháp theo đúng sách.
- **TrollStore-tiểu hiện vĩnh viễn: dựa vào khai thác trong phiên bản hệ điều hành cụ thể, áp dụng hẹp, và nằm ngoài phạm vi ở đây.

Thiết lập lần đầu mất khoảng nửa tiếng đồng hồ, sử dụng hàng ngày không bị ảnh hưởng.

### 4.3 điểm mạnh và điểm yếu

Sức mạnh: chỉ riêng Delta bao phủ mọi hệ thống mục tiêu; điều khiển cặp ngay lập tức; không cần bảo trì chữ ký.

Yếu đuối: thay đổi định dạng cửa hàng với chính sách; thiết bị tiền chế NDS chạy kém; khả năng nhập khẩu ROM qua tờ chia sẻ của tập tin và được co thắt hơn an- rô; chứng nhận nạp phụ cần được giữ lại.

## Trò chơi nền tảng trình duyệt 5.

Không có gì cần cài đặt: mở trang và chơi. Về mặt kỹ thuật, trình giả lập web Assembly-comiled lõi (hầu hết giả lậpJS, gói thư viện libretro) chạy cục bộ trong trình duyệt trong khi tập tin trò chơi chảy vào; lưu lại ở trong địa phương hay trong đám mây.

Trong số các trang web như thế này, thư viện hoàn chỉnh nhất và kinh nghiệm là [PlayRetroHub](https://playretrohub.com):

- Hàng chục ngàn trò chơi được xây dựng sẵn sàng để chơi, các thế hệ 1–5 về cơ bản đã hoàn thành, trong nhiều ngôn ngữ, với ROM Trung Quốc sẵn sàng để đi
- Không tải về hay cài đặt; làm việc trên iOS, A- ao- rô-bốt, PC và máy tính bảng trong các trình duyệt chính
- Lưu các trạng thái mạng cộng với việc lưu vào trò chơi, đồng bộ đám mây dưới tài khoản, và lưu xuất khẩu
- Điều khiển cảm ứng, điều khiển kết nối kết nối, bàn phím, cộng với màn hình đồng thời chế độ nóng hai người chơi
- Trang trò chơi chứa mô tả, phát hành thông tin và bao gồm nghệ thuật duyệt

### Sức mạnh và điểm yếu

Độ mạnh: 0 cài đặt và không cấu hình; sử dụng tối thiểu lưu trữ; kết nối chéo nhau liên tục; một liên kết là tất cả những gì cần để chia sẻ với một người bạn.

Yếu kém: yêu cầu một kết nối mạng bền bỉ; phụ thuộc vào hoạt động tiếp tục của nơi Mạng, vì vậy xuất khẩu tiết kiệm thường xuyên; tùy chỉnh nông (những lần gian lận thường ngày và các đắp vá đặc biệt) so với sự mô phỏng cục bộ; tính năng nghe dễ dàng hơn một chút so với việc giả lập bản địa (không thể nhận ra được trong trò chơi bắn pháo quay).

## 6 Truyền từ máy tính

Điện thoại hoạt động như màn hình và nhập trong khi máy tính hoạt động. Cho người dùng hợp lệ đã có thiết lập mô phỏng máy tính.

- **LAN chag**: Ánh dương (máy phục vụ nguồn mở, PC) + Moonlight (máy khách mở (máy khách nguồn mở, điện thoại). Trên mạng nội bộ, độ mở ở khoảng 10ms với giá 60 fps khiêm tốn.
- **Remote chaving**: mạng bọc (ZeroTier, loopration, và tương tự) đặt cả hai thiết bị vào một mạng ảo LAN, sau đó ánh trăng kết nối trên nó. Chất lượng phụ thuộc vào cả hai đầu kết nối; giảm độ phân giải và độ lệch khi cần thiết.

Truyền dữ liệu cũng bao gồm toàn bộ thư viện trò chơi máy tính, Pokémon sang một bên. Mô phỏng biểu đồ điện tử bên máy tính là khả năng nhất (có khả năng phân giải cao nhất, bóng mát, hệ thống định vị Wi-Fi), và truyền tải tất cả đến điện thoại.

Yếu kém: máy tính phải hoạt động và hoạt động; chất lượng từ xa phụ thuộc vào mạng lưới; thiết lập nhiều nhất trong bốn tuyến.

## 7 Điều khiển và phụ lục

- **Telescopic Controls**: kẹp điện thoại ở giữa, tiếp cận một yếu tố hình thức cầm tay. Cảm giác tốt nhất cho RPG; các tùy chọn có khả năng bắt đầu xung quanh giá trị nhập.
- ** Bộ điều khiển răng xanh dương**: Xbox / PlayStation / Change pads with cả iOS và ADS, được nhận diện tự động bởi các giả lập.
- **Touch tối ưu**: mỗi trình giả lập chính thống hỗ trợ bố trí, kích cỡ và độ mờ cho nút ảo. Bản năng điều khiển chuyển đổi một tay là các bộ quần áo chơi nền của Pokémon.

## Vấn đề riêng 8 Pokémon

### 8. 1 Lưu di trú và hỗ trợ

- Trong trò chơi tiết kiệm (ZQ0XQZ / `.srm`) là tập tin chuẩn: sao chép chúng giữa các giả lập, xuất chúng từ các nơi dựa trên trình duyệt, và thường xuyên sao lưu chúng vào kho đám mây.
- `.sav`  vội `.srm`: thường cùng một tập tin với một phần mở rộng khác; kích cỡ không tương ứng (v. d. GBA 64KB tương ứng với 128KB) gọi cho công cụ chuyển đổi.
- Cấp cao: phần cứng tồn tại để ghi ZQ0XQZ trở lại các hộp đạn thật (cần thiết bị nhấp nháy và một xe đẩy tương thích), bật trao đổi giữa mô phỏng và phần cứng thật.
- Chuyển đổi qua thế hệ thứ 3 liên kết Gen 4 (Công viên bán chính) hoạt động trong các thiết lập hai màn hình bằng tính năng nạp GBA của NDS (MlonDS hỗ trợ điều này).

### Đồng hồ chấp nhận giờ giấc 8.2

Vàng / Bạc / Crystal và viện trợ các sự kiện đồng hồ (sinh trưởng bằng đèn đỏ, thủy triều, anh em ngày trong tuần). Giả lập cần RTC (đồng hồ thời gian ngược) được bật với dữ liệu đồng hồ trong lưu. Trình giả lập chính hỗ trợ hỗ trợ khả năng này; các tiến trình ROM đã vá (v. d. các tiến trình lỗi thời có thể hoạt động khác nhau.

### 8,3 Trao đổi và đấu tranh

Liên kết yếu nhất của mô phỏng, trên một nền tảng:

- **GB / GBC**: ít cần thiết (chỉ một số ít của Gen 1 tiến hóa giao dịch); không có giải pháp điện thoại thực tế, mặc dù trình giả lập BGB kết nối qua LAN trên PC.
- **GBA**: Cậu bé của tôi! hỗ trợ trò chơi kết nối kết nối kết nối kết nối kết nối kết nối kết nối kết nối kết nối kết nối kết nối với kết nối Wi-Fi và có thể hoàn thành việc trao đổi sự tiến hóa; ứng dụng màn hình nền mGBA cũng liên kết.
- **NDS**: MelonDS cung cấp sự mô phỏng Wi-Fi trên màn hình nền, có liên quan đến thiết lập điện thoại. Gen 4/ 5 đang dựa vào dịch vụ mạng của Nintendo; việc mô phỏng không dây cục bộ vẫn còn khó khăn.
- **Browser trang web**: một số cung cấp các phòng máy chủ-máy chơi đa người chơi, đơn giản hơn việc mô phỏng và phụ thuộc vào việc thực hiện trang web.
- **Lời khuyên thực tế**: nếu giao dịch và chiến đấu là điểm, một bàn giao tiếp dùng cộng với một xe tải flash là câu trả lời hoàn chỉnh nhất. Chạy lẻ có thể bỏ qua phần này.

### 8.4 Buổi lễ và sự phân phối

Pokémon (Mew, sự kiện tinh thể Lugia, Jirachi, và tương tự) phụ thuộc vào sự phân phối vật lý hoặc ngoại biên đặc biệt (người đọc e- bạn bè). Sự mô phỏng có thể tái tạo chúng qua việc phân phối các bản sao ROM và tiết kiệm thuốc tiêm. Hỗ trợ sự khác nhau của mô phỏng; công cụ màn hình nền là người lớn nhất, với điện thoại chơi bất cứ thứ gì có thể tiết kiệm ra.

### Các bản dịch và ROM hack

- ** Brabical China**: Pokémon chỉ có tiếng Trung Quốc từ thế hệ 7 (Sun/Moon). Thế hệ 1–5 tồn tại như bản dịch tiếng Hoa. ROM tiếng Hoa được nạp trước trên trang web được đề cập ở trên; việc sử dụng địa phương đòi hỏi chính quyền.
- ** Những vụ hack đáng chú ý**: đứng ngoài Trung Quốc gồm iRImate và iBynite Black; Anh-language heavys bao gồm Ropeical Red, Unboundd, và Glazed. Gần như tất cả đều được xây dựng trên FireRed / Leped / Rump / imecid và chạy trực tiếp trong chương trình giả lập GBA.
- **Patching**: hack tàu như PS / UPS được áp dụng cho một ROM sạch với một công cụ như Flips. Lưu hack là độc lập với các mã nguồn của trò chơi, và mã gian lận phải đến từ danh sách mã của hack.

### 8,6 Định dạng và phiên bản gian lận

- Định dạng: GameShark (GS), Action Rep (AR), CodeSBer (CB); trình giả lập chính thống chấp nhận cả ba.
- Tổ hợp phiên bản: mã khớp với vùng chơi này. Dùng mã tương ứng với phiên bản nào được dựa trên; mã sai không làm gì hoặc lưu bị hỏng.
- Thói quen: lùi lại trước khi bật mã số; mã các loài theo thứ tự nội bộ của mỗi trò chơi.

## 9 So sánh và đề nghị

| Kích thước | An- ga- ri cục bộ | iOS cục bộ | Bộ duyệt | Stencils |
|---|---|---|---|---|
| Thiết lập nỗ lực | Cài đặt 1–2 ứng dụng | Cài đặt 1 ứng dụng (hoặc tải phụ) | Không có | Cao nhất; cấu hình PC-side |
| Cần mạng | Không | Không | Liên tục | LAN hoặc mạng phủ |
| Dùng ngoại tuyến | Vâng | Vâng | Không | Vâng trên LAN |
| Lưu tính năng cổng | Đầy đủ | Đầy đủ | Có thể xuất khẩu, phụ thuộc nơi Mạng | Theo trình giả lập máy tính |
| Trần nhà đặc trưng | Cao (cheat, bóng râm, liên kết) | Cao (Daelta làm tất cả) | Vừa (bao phủ) | Cao nhất (sức mạnh máy tính đầy đủ) |
| Yêu cầu hiệu suất | Vừa | Vừa (NDS thích những con chip mới) | Thấp | Thấp (PC làm việc) |
| Tốt nhất cho | Người máy chơi trong suốt thời gian dài | Người dùng iPhone | Quay lại bình thường, thiết bị mượn, chuyển đổi đa năng | Thiết lập máy tính tồn tại |

## 10.

**Có hợp pháp không?
Trình giả lập hợp pháp. ROM và BIS được bảo vệ bằng bản quyền; chỉ sử dụng tập tin bị bỏ từ bản sao của bạn.

**Làm thế nào mà NDS Pokémon lại có điện thoại?
Hướng chân dung tái tạo bố trí màn hình kép và màn hình dưới có thể cảm thấy bản quyền; HeartGold/SoulSilver là mục nhập đứng của Gen 4 trên điện thoại di động. Gen 5 nghiêng ít hơn trên màn hình cảm ứng và cũng chạy tốt. chip tàu bè giữ tỷ lệ toàn bộ khung trong suốt; giữa tầm chip ưu tiên DraStic hay thấp hơn.

**Có thể lưu đồng bộ giữa an-nô, iPhone và PC?**
Vâng. Ghi lưu trong trò chơi là tập tin chuẩn được mọi trình giả lập đọc được. Chỉ mục tiết kiệm của mỗi thiết bị vào một thư mục có tính năng đám mây, và tránh chạy hai thiết bị cùng một lúc.

**Browser chơi với sự phân loại địa phương: cái nào trông đẹp hơn?
Các lõi Web Assembly là chính xác điểm ảnh, các trò chơi điện tử có thể cho thấy không có sự khác biệt rõ ràng trong hình ảnh.

**Touch kiểm soát cảm thấy tồi tệ — giờ thì sao?
Các trò chơi bắn súng bắn tỉa dựa trên lượt đòi hỏi hầu như không có gì từ điều khiển, và các nút ảo tốn kém ít để học. Nếu nó vẫn còn làm phiền bạn, một bộ điều khiển từ xa ở mức độ vào sẽ loại bỏ hoàn toàn vấn đề.

## 11. Ghi chú pháp lý

- Phần mềm giả lập là hợp pháp; bài này không cho thấy nguồn ROM.
- Loại bỏ trò chơi của bạn ra khỏi các bản sao hợp pháp của bạn.
- Các đắp vá hack thường bị mất (chỉ tài sản bản địa) và chỉ chứa dữ liệu sửa đổi — áp dụng chúng vào ROM sạch của riêng bạn.
- Mua phiên bản giả lập được trả tiền qua các kênh chính thức để hỗ trợ phát triển.

---

Bài này được duy trì theo thời gian, không có gì cần phải có những đề tài và quảng cáo với những lựa chọn mới, sự phát triển giả lập hoặc sửa chữa.
