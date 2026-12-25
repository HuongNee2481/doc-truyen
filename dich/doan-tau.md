# Quy ước dịch — Đoàn Tàu Cầu Sinh: Bàn Tay Vàng Của Tôi Là Bình Tà Hắc Hoa

Nguyên tác: 列車求生：我的金手指是瓶邪黑花 · Tác giả: Biến Tích Thiên Nhai (遍跡天涯).
Tác giả đã ủy quyền cho chủ repo dịch. Bản gốc do chủ repo dán vào chat; không tự lấy từ web.

## File

- Chương 69–117: `truyen/Đoàn Tàu Cầu Sinh_ Bàn Tay Vàng Của Tôi Là Bình Tà Hắc Hoa.html` (bản gốc của chủ repo, không sửa).
- Chương 118 trở đi: `truyen/doan-tau-dot-2.html`.
- Thêm chương: viết JSON `[{ "n", "title", "lines": [...] }]` ra file tạm, rồi
  `node scripts/add-chapters.js "truyen/Đoàn Tàu Cầu Sinh_ Bàn Tay Vàng Của Tôi Là Bình Tà Hắc Hoa.html" truyen/doan-tau-dot-2.html <file.json>`
  → `node scripts/build.js` (kiểm tra) → commit → push. GitHub Actions tự deploy sau ~1 phút.

## Định dạng dòng

- Mỗi đoạn văn là một phần tử của `lines`. Bỏ các dòng quảng cáo của trang nguồn (溫馨提示…).
- Bảng hệ thống `【…】`: gộp các dòng của một bảng vào một phần tử, xuống dòng bằng `<br>`.
- Tin nhắn chat trong app/kênh: `【…】` hoặc `Tên: 【…】`. Ngắt cảnh: `……`.
- Chú thích: `{{từ (原文): giải thích}}` cho món ăn, tiếng lóng, điển cố, nhân vật Đạo Mộ Bút Ký.
- Tiêu đề chương viết hoa chữ cái đầu mỗi từ: "Phó Bản Cấp D".

## Xưng hô

- Lời kể: Vân Tịch là **nàng**; các nam là **hắn** (Hắc Hạt Tử, Trương Khởi Linh) / **y** (Giải Vũ Thần, Ngô Tà).
- Thoại: các nam nói với Vân Tịch xưng **ta**, gọi nàng là **muội** ("bọn ta"/"chúng ta"). Vân Tịch gọi họ là **huynh**, tự xưng **ta**. Các nam nói với nhau xưng "ta", gọi "huynh"/"cậu"/tên. (Chốt ngày 2026-11-19, đã sửa lại toàn bộ 1–190; trước đó từng dùng tôi–em.)
- Thuật ngữ "module", "tàu viên" trong chương người dùng tự dịch: giữ nguyên, không chuẩn hóa.
- Hắc Hạt Tử đôi khi tự xưng "Hạt Tử ta"; gọi Vân Tịch là "tiểu cường giả" (小強者).

## Tên riêng / thuật ngữ

| Gốc | Dịch |
|---|---|
| 沈雲汐 / 汐汐 | Thẩm Vân Tịch / Tịch Tịch |
| 解雨臣 / 花兒爺 | Giải Vũ Thần / Hoa gia |
| 吳邪 | Ngô Tà |
| 張起靈 / 小哥 / 啞巴 | Trương Khởi Linh / Tiểu Ca / Á Ba |
| 黑瞎子 / 瞎子 / 黑眼鏡 / 瞎瞎 | Hắc Hạt Tử / Hạt Tử / Hắc Nhãn Kính / Hạt Hạt |
| 神秘強者 | Kẻ Mạnh Thần Bí (biệt danh của Vân Tịch) |
| 老司機求生 | Lão Tài Xế Cầu Sinh |
| 統統 | Thống Thống (AI đoàn tàu) |
| 列車長 / 列車幣 / 積分 | trưởng tàu / xu tàu / điểm |
| 站台預報器 | loa dự báo sân ga |
| 隱秘站台 / 神秘車票 / 車票碎片 | sân ga ẩn / Vé Xe Thần Bí / mảnh vé xe |
| 醫療艙, 醫療車廂 | khoang y tế |
| 工坊車廂 / 衛浴車廂 / 餐車 | toa xưởng / toa tắm rửa (nhà vệ sinh) / toa ăn |
| 擴容模塊 | mô-đun mở rộng |
| 感應區 / 操作台 / 光屏 | vùng cảm ứng / bàn thao tác / màn hình sáng |
| 空間背包 | ba lô không gian |
| 灰霧晶核 / 炎晶 / 冰晶 / 雷晶 | Hôi Vụ Tinh Hạch / Viêm Tinh / Băng Tinh / Lôi Tinh |
| 灰霧長刀 | trường đao Hôi Vụ |
| 黑匣子 | hộp đen |
| 時之砂 | Cát Thời Gian |
| 生命感知 / 治癒術 | cảm tri sinh mệnh / trị liệu thuật |
| 能量手槍 / 能量強弩 / 狙擊槍 | súng lục năng lượng / nỏ năng lượng / súng bắn tỉa |
| 恆溫外套 / 防護服 | áo khoác giữ nhiệt / đồ bảo hộ |
| 單片眼鏡 | kính một mắt |
| 火蜥王 / 炎獄熔窟 | Hỏa Tích Vương / Viêm Ngục Dung Quật |
| 寒霜站 | Trạm Hàn Sương |
| 時隙站 / 時之鐘樓 | Trạm Thời Khích / Thời Chi Chung Lâu |
| 小三爺 | Tiểu Tam gia (Ngô Tà) |
| 熔岩核心 | lõi dung nham |
| 雪橇車 | xe trượt tuyết |
| 木箱 / 青銅箱 / 精鐵箱 / 白銀箱 | rương gỗ / rương đồng xanh / rương tinh thiết / rương bạc |
| 能源結晶 / 高級能量結晶 | kết tinh năng lượng / tinh thể năng lượng cao cấp |
| 輔助系統 / 末日庇護所 | hệ thống phụ trợ / nơi trú ẩn tận thế |
| 製作台 / 模塊 / 圖紙 | bàn chế tạo / mô-đun / bản vẽ |
| 便攜庇護所 / 移動庇護所 | nơi trú ẩn di động |
| 雪狐 / 冰甲熊 / 雪豹 | cáo tuyết / gấu giáp băng / báo tuyết |
| 野怪 / 精英怪 | quái hoang / quái tinh anh |
| 火蜥斷尾替身 | thế thân Đuôi Đứt Hỏa Tích |
| 霍玲 | Hoắc Linh |
| 末日安全堡壘系統 / 堡壘 | Hệ thống Pháo đài An toàn Tận thế / pháo đài |
| 寒潮 / 獸潮 | đợt rét / thú triều |
| 白熊首領 / 首領 | gấu trắng đầu lĩnh / đầu lĩnh |
| 編製 | biên chế |
| 全息面板 | bảng toàn ký |
| 冰封站 | Trạm Băng Phong |
| 保溫核心 / 醫療核心 | lõi giữ nhiệt / lõi y tế |
| 熔岩穿山甲 / 雪狼 | tê tê dung nham / sói tuyết |
| 自動熔爐 / 防禦塔 | lò luyện tự động / tháp phòng ngự |
| 虛空共鳴聖鏈 | Thánh Liên Cộng Hưởng Hư Không |
| 周洋 | Chu Dương |
| 車冢站 / 荒原斗場 | Trạm Xa Trủng / Đấu Trường Hoang Nguyên |
| 列車長身份卡 / 列車員 | Thẻ Thân Phận Trưởng Tàu / nhân viên tàu |
| 大型競技場 / 基地塔 | Đại Đấu Trường / tháp căn cứ |
| 灰霧長刀・覺醒 / 灰霧斬 | Trường đao Hôi Vụ · Thức Tỉnh / Hôi Vụ Trảm |
| 回能劑 / 緊急修復液 | thuốc hồi năng / dung dịch sửa chữa khẩn cấp |
| 端水 | bưng bát nước cho bằng (không thiên vị) |
| 鏡城站 / 鏡花水月 | Trạm Kính Thành / Kính Hoa Thủy Nguyệt |
| 隨身擂台 / 斗者體魄 | lôi đài tùy thân / Thể Phách Đấu Giả |
| 荒野之牙 / 蝶影戰術護甲 | Nanh Hoang Dã / giáp chiến thuật Điệp Ảnh |
| 守鍾人單片眼鏡 | kính một mắt Thủ Chung Nhân |
| 萬能存錢罐 | heo đất vạn năng |
| 雙生同啟 / 照骨池 | Song Sinh Đồng Khải / Chiếu Cốt Trì |
| 複製體 | bản sao |
| 文明脈絡碎片 / 資源星 | Mảnh Văn Minh Mạch Lạc / tinh cầu tài nguyên |
| 翠嶺站 | Trạm Thúy Lĩnh |
| 海洋求生 / 資源島地圖殘卷 | Cầu Sinh Trên Biển / tàn quyển bản đồ đảo tài nguyên |
| 智淵塔 / 百鍊熔爐 | Tháp Trí Uyên / lò nung Bách Luyện |
| 虛空之匣 / 虛實之鏡 | Hư Không Chi Hạp / Hư Thực Chi Kính |
| 發丘指 | ngón tay Phát Khâu |
| 真我鏡像 / 小官 | Chân Ngã Kính Tượng / Tiểu Quan (tên mẹ gọi Tiểu Ca) |
| 雨林雜貨鋪 | Tiệm Tạp Hóa Rừng Mưa |
| 平安站 / 白樺站 / 冰原站 | Trạm Bình An / Trạm Bạch Hoa / Trạm Băng Nguyên |
| 世界頻道 / 交易行 / 玩家面板 | kênh thế giới / sàn giao dịch / bảng người chơi |
| 新手禮包 / 基礎生存車廂 | gói quà tân thủ / toa sinh tồn cơ bản |
| 黑爺 / 小花 | Hắc gia / Tiểu Hoa |
| 空間膠囊 / 虛空水晶 | Không Gian Giao Nang / Hư Không Thủy Tinh |
| 車廂守衛戰 / 模塊升級卡 | Trận Chiến Bảo Vệ Toa Tàu / Thẻ Nâng Cấp Mô-đun |
| 冰系異能 / 能量感知 | dị năng hệ băng / cảm tri năng lượng |
| 冰狼 / 頭狼 / 蟲母 | băng lang / sói đầu đàn / trùng mẫu |
| 灰噬 / 燃彈槍 / 黑金匕首 | Hôi Phệ / súng đạn cháy / dao găm Hắc Kim |
| 灰霧稻 | lúa Hôi Vụ |
| 喪屍 / 晶核 / 異能者 | tang thi / tinh hạch / dị năng giả |
| 品質: 稀有 / 精良 / 史詩 / 珍稀 | Hiếm / Tinh lương / Sử thi / Trân hiếm |
| 優良 | Ưu Lương |
| 疲勞值 / 魚餌 / 假餌 | độ mệt mỏi / mồi câu / mồi giả |
| 初級木屋圖紙 / 初級衛浴模塊 | bản vẽ nhà gỗ sơ cấp / mô-đun phòng tắm sơ cấp |
| 簡易製作台 / 簡易海水過濾器 / 基礎航流指針 | bàn chế tạo đơn giản / máy lọc nước biển đơn giản / kim chỉ hải lưu cơ bản |
| 熔爐圖紙 / 打火石 | bản vẽ lò nung / đá đánh lửa |
| 海怪 / D級海獸肉 / 海獸皮革 | hải quái / thịt hải thú cấp D / da thuộc hải thú |
| 骸骨誓約長矛 / 白銀級 | Trường Mâu Hài Cốt Thệ Ước / cấp Bạc |
| 邪門門主 | môn chủ Tà Môn (môn thứ mười, đùa Ngô Tà) |
| 黃金寶箱 / 修復錘 / 引獸燈 | rương báu vàng / búa sửa chữa / đèn dẫn thú |
| 隨機武器重鑄石 / 詞條 | đá trùng luyện vũ khí ngẫu nhiên / dòng thuộc tính |
| D級浮力套裝 / 合金錠 / 帆布 | bộ trang phục nổi cấp D / thỏi hợp kim / vải buồm |
| 帶帆木筏 / 資源島地圖 | bè gỗ có buồm / bản đồ đảo tài nguyên |
| 熔爐 / 海水過濾器 / 木炭 | lò nung / máy lọc nước biển / than củi |
| 精鐵魚叉 / 逆流沙漏 | xiên cá tinh thiết / đồng hồ cát nghịch lưu |
| 柿柿如意 | Thị Thị Như Ý (đồ trang trí hình quả hồng trong phòng Tiểu Ca) |
| 蜃珠 / 海蓬菜 / 蟶子 | Thận Châu / rau hải bồng / ốc móng tay |
| 變異獸 / 異獸皮革 / 硬甲殼 | dị thú / da thuộc dị thú / vỏ giáp cứng |
| 漁網圖紙 / 高級魚竿 / 傳送浮標 / 蜂巢蜜 | bản vẽ lưới đánh cá / cần câu cao cấp / phao truyền tống / mật ong nguyên tổ |
| 二級木筏 / 帶帆木筏 / 三級船隻藍圖 / 簡易舵輪 | bè gỗ cấp hai / bè gỗ có buồm / bản thiết kế thuyền cấp ba / bánh lái đơn giản |
| 海上石油點地圖 / 引航羅盤 / 自動尋路 | bản đồ điểm dầu mỏ trên biển / la bàn dẫn đường / tự động tìm đường |
| 領主令(碎片) / 摺疊儲物箱 | (mảnh) Lệnh Lãnh Chúa / rương chứa đồ gấp gọn |
| 二級木屋 / 初級餐廚模塊 | nhà gỗ cấp hai / mô-đun bếp ăn sơ cấp |
| 風暴瓶 / 交易天平 | Bình Bão Tố / Cân Giao Dịch |
| 海神烙印戰弓 / 海神烙印 / 黃金級 | Chiến Cung Hải Thần Lạc Ấn / Hải Thần Lạc Ấn / cấp Vàng |
| 室內種植模塊 / 攀爬爪 / 海水析鹽器 | mô-đun trồng trọt trong nhà / móc leo / máy tách muối nước biển |
| 海灘度假套裝 / 釣魚傘 | bộ đồ nghỉ dưỡng bãi biển / ô câu cá |
| 規則類武器 / 冷藏箱 / 金槍魚 / 海貨 | vũ khí loại quy tắc / thùng giữ lạnh / cá ngừ / hải sản |
| 新手保護期 / 極熱氣候 / 海上風暴 | thời gian bảo hộ tân thủ / khí hậu cực nóng / bão biển |
| 電蟹 / 電鰻 / 電能核心 / 旗魚 / 石斑 | cua điện / lươn điện / lõi điện năng / cá cờ / cá mú |
| 野外海島 / 三級船隻 / 船艙 / 四級游輪 / 動力中樞 | đảo hoang / thuyền cấp ba / khoang thuyền / du thuyền cấp bốn / trung khu động lực |
| 海神的祝福 / 系統空間 | Lời Chúc Phúc Của Hải Thần / không gian hệ thống (10 ô, thời gian ngưng đọng) |
| 小日子 | gã Nhật / tên Nhật (người chơi Nhật ở ch.209–210) |
| 煙霧彈 / 壽喜鍋 | bom khói / lẩu sukiyaki |
| 沉船洞窟 / 探索對抗類副本 | Hang Động Tàu Đắm / phó bản loại khám phá đối kháng |
| 獅子魚 / 刺鰭魚 / 魚槍 / 小型冷櫃 | cá sư tử / cá vây gai / súng bắn cá / tủ đông cỡ nhỏ |
| 中級海水淡化模塊 / 淡水膠囊 / 基礎生存物資圖紙 | mô-đun lọc nước biển cỡ trung / viên nang nước ngọt / bản vẽ vật tư sinh tồn cơ bản |
| 武器升級卡 / 潮汐共振長刀 / 共振 / 同頻 | Thẻ Nâng Cấp Vũ Khí / Trường Đao Cộng Hưởng Thủy Triều / Cộng Hưởng / Đồng Tần |
| 獵魂骨弩 / 神秘鑰匙 / 海底寶庫 | Nỏ Xương Săn Hồn / Chìa Khóa Thần Bí / kho báu dưới đáy biển |
| 海獸鞍座 / 馴化憑證 | yên cưỡi hải thú / bằng chứng thuần hóa |
| 中級養殖模塊 / 初級急救模塊 / 耐久修復膏 | mô-đun chăn nuôi cỡ trung / mô-đun cấp cứu sơ cấp / cao sửa chữa độ bền |
| 藏寶圖殘卷 / 破舊的海圖 / 活點海圖 | tàn quyển bản đồ kho báu / hải đồ cũ nát / hải đồ sống |
| 耐壓防水密封包 / 簡易海獸誘捕陷阱 / 海霧遮蔽藥劑 | túi kín chống nước chịu áp / bẫy bắt hải thú đơn giản / thuốc che phủ sương biển |

## Đã dịch

118–215. Số chương đã đánh lại liền mạch 1–191 (bản gốc từng nhảy 176→179; nay khớp số trên trang nguồn). 181–190 lấy từ bản dịch người dùng gửi (giữ nguyên chữ, chỉ đổi ngoặc kép). ch.196: vào phó bản vé xe Cầu Sinh Trên Biển (60 ngày, chế độ thi đấu, cấm dị năng, chỉ có bè gỗ và cần câu); câu được rương, Vân Tịch mở ra tàn quyển bản đồ đảo tài nguyên 1/3. ch.197–198: bè mở rộng 6x6 → 7x7, câu cá tăng độ mệt mỏi (tối đa 80); Ngô Tà câu được rương bạc (Trường Mâu Hài Cốt Thệ Ước, mô-đun phòng tắm, mảnh bản đồ thứ hai); ch.199–202: giết bạch tuộc, rương vàng, ghép đủ bản đồ đảo tài nguyên (đảo tồn tại 8 tiếng), xây nhà gỗ, giới hạn 10 lần câu/ngày; lên đảo tài nguyên, ch.202 dừng ở rương bạc có vải buồm. ch.203–204: bè lên cấp hai (8x10, có buồm), Vân Tịch nhận thưởng người đầu tiên; mở Cân Giao Dịch; nhà gỗ lên cấp hai. ch.205: ngày câu 48 rương, có bản thiết kế thuyền cấp ba và Chiến Cung Hải Thần Lạc Ấn. ch.206: câu cá ngừ, bạch tuộc; mô-đun trồng trọt cần nhà gỗ cấp ba; lên thuyền cấp ba chỉ còn thiếu bánh lái. ch.207–208: hết bảo hộ tân thủ, khí hậu cực nóng; câu rương ra nhiều rác; bè 10x12; gặp đảo hoang. ch.209–210: lên đảo hoang (24 giờ), nhặt bánh lái, lên thuyền cấp ba, thưởng không gian hệ thống; Hắc Hạt Tử dùng cung Hải Thần giết gã người chơi Nhật. ch.211–215: Giải Vũ Thần – Vân Tịch đêm trên đảo; phó bản Hang Động Tàu Đắm (đội A thắng); đao Tiểu Ca lên bạc; giao dịch trên kênh thế giới. Từ ch.209 bản gốc lấy từ novel543.com theo yêu cầu chủ repo. Đã bỏ lời tác giả ở đầu ch.200 (hỏi nhóm fan) và đầu ch.208 (hai dòng).
Chương cũ (dịch bằng subagent) nằm trong `truyen/doan-tau-dot-0.html`. Đủ 1–117. Với người chơi khác, Vân Tịch xưng "tôi", gọi "anh/cô".
