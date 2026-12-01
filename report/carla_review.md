# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Bối cảnh ngã tư rộng ở Town03 lúc chập tối, ánh sáng tổng thể hơi sáng phẳng (độ sáng trung bình cao so với yêu cầu "đêm mưa"). Không thấy vệt mưa rơi hay vũng nước, chỉ có mặt đường bóng loáng. Xe buýt đặt chắn ngang gần vuông góc đè qua vạch vàng đôi và vạch đứt, lốp trước tạo cảm giác hơi lơ lửng không bám chặt mặt đường. Chỉ có duy nhất 1 người đi bộ (mẫu mặc đồ kaki) đi song song ngay sát thân xe buýt, không có người khuất sau xe và không có xe con nào khác (khác với yêu cầu mật độ tối đa 40 xe, 20 người và 1 xe con phía trước của S-01).
- Nhận xét nhãn: Gồm 2 vật thể hiển thị (`bus #1` 579×242 px, vis=0.99; `person #3` 42×128 px, vis=1.00) và 14 vật thể khuất hoàn toàn (`null`). Mask và box đều sát biên hình học, không sót vật thể rõ nào; tuy nhiên box `bus #1` bị kéo rộng sang phải do gương chiếu hậu lồi dài tạo khoảng nền trống ở góc trên phải. Cả 2 nhãn đều rõ nét, nên giữ.
- Cần cải thiện kịch bản: Đổi góc đặt xe buýt sang đỗ dọc lề đường hoặc đang rẽ góc chéo thực tế (yaw 15°–35° thay vì vuông góc ~90°), hạ `sun_altitude_angle` xuống −12° đến −15° kết hợp tăng `precipitation` lên 65–80 và `precipitation_deposits` lên 50–70 để thấy rõ mưa và vũng nước; bổ sung thêm xe lưu thông và người ló ra từ sau đầu/đuôi xe buýt.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đoạn đường dọc tường chắn bê tông bên phải và dải phân cách bên trái, ánh sáng đèn đường khá gắt, mặt đường chỉ bóng nhẹ chứ không thấy mưa rơi rõ rệt. Lỗi vật lý nghiêm trọng: xe buýt spawn ngang đường nên thân sau bị **cây xanh mọc xuyên thẳng qua nóc và khoang xe**, lốp sau đè/lún sát mép dải phân cách còn đầu xe gần chạm tường chắn bê tông. Vẫn là cùng một mẫu người mặc đồ kaki đi ngay trước bánh trước, không thấy xe hay người nào khác (39 đối tượng trong metadata đều bị che khuất hoàn toàn).
- Nhận xét nhãn: `bus #1` (659×271 px, vis=0.94) bị tán lá và thân cây cắt thủng mask ở góc trên trái nhưng box vẫn bao sát tổng thể; `person #3` (48×145 px, vis=1.00) sát và chuẩn. Tuy nhiên do lỗi xuyên vật thể (clipping) quá giả giữa cây và xe buýt, frame này nên loại khỏi tập train để tránh mô hình học đặc trưng sai.
- Cần cải thiện kịch bản: Thêm bước kiểm tra va chạm (collision/bounding-box clearance check) với vật tĩnh (cây, tường, dải phân cách) trước khi chấp nhận điểm spawn xe buýt; không đặt xe buýt chắn ngang đoạn đường hẹp sát tường chắn.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Giao lộ có đèn tín hiệu và cột đèn cao áp hai bên, ánh sáng nền còn khá sáng như hoàng hôn có mây chứ chưa ra không khí đêm mưa. Chỉ thấy vài vệt mưa rất mờ ở góc trái, mặt đường bóng mờ thiếu độ tương phản. Xe buýt tiếp tục đỗ chắn ngang vạch vàng đôi giữa giao lộ một cách phi thực tế; người đi bộ vẫn là cùng 1 mẫu mặc đồ kaki bước ngang ở giữa thân xe, hoàn toàn lộ diện. Giao lộ rộng nhưng trống trơn, không có phương tiện nào khác.
- Nhận xét nhãn: Có 2 vật thể hiển thị (`bus #1` 569×240 px, vis=0.99; `person #3` 40×120 px, vis=1.00), box và mask rất sát thân vật thể, không thiếu nhãn vật thể nào trong tầm nhìn. Cả hai đối tượng đều đủ lớn và rõ, có thể giữ lại nhưng độ khó về che khuất gần như bằng 0.
- Cần cải thiện kịch bản: Đưa người đi bộ ra vị trí mới ló 30%–70% cơ thể từ mép đầu hoặc đuôi xe buýt thay vì đứng trọn 100% trước mặt xe; sinh thêm 3–5 xe đang chờ đèn đỏ ở các nhánh giao lộ và đa dạng hóa mẫu người đi bộ (quần áo tối/sáng, cầm ô, trẻ em).

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Lặp lại đúng đoạn đường có tường chắn bê tông và dải phân cách như ảnh 02, chỉ lùi vị trí camera một chút. Ánh sáng tối hơn ảnh 01–03 nhưng mưa vẫn hầu như không nhìn thấy. Đuôi xe buýt bị thân cây ở tiền cảnh bên trái che nhẹ và bánh sau gác sát mép vỉa dải phân cách; người đi bộ (vẫn cùng mẫu kaki) đứng ngay trên dải phân cách sát bánh sau. Điểm cộng so với các ảnh trước là có thêm 1 xe con màu đỏ sẫm bật đèn đang chạy trên nhánh đường bên phải, gần sát yêu cầu "có xe khác" của S-01 hơn.
- Nhận xét nhãn: Gồm 3 vật thể (`bus #1` 533×230 px, vis=0.93 do bị thân/tán cây bên trái che nhẹ; `person #3` 44×123 px, vis=1.00; `car #16` 129×39 px, vis=1.00). Tất cả mask và box đều khít chính xác, kể cả phần tán lá che góc trên trái xe buýt; không bỏ sót vật thể nào. Nên giữ cả 3 nhãn.
- Cần cải thiện kịch bản: Tăng khoảng cách tối thiểu giữa các vị trí chụp trên cùng một tuyến đường để tránh lặp nền cảnh tường chắn; đặt xe buýt nằm gọn trong làn đường thay vì lấn lên dải phân cách, và bổ sung người đi bộ khuất một phần sau đầu xe buýt.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Đoạn đường cạnh quảng trường lát gạch có các bồn hoa lớn bên phải. Xe buýt đặt quá gần camera (dưới 10 m, chiếm hơn 74% chiều rộng ảnh) và chắn ngang hoàn toàn lòng đường; bánh trước **cắt lún vào mép vỉa hè lát gạch** và mũi xe gần chạm chậu hoa, rất thiếu tự nhiên. Ánh sáng đều, gần như không thấy mưa rơi. Người đi bộ vẫn lặp lại đúng mẫu kaki cũ đi ngay trước giữa xe buýt.
- Nhận xét nhãn: `bus #1` (713×316 px, vis=0.99) và `person #3` (46×156 px, vis=1.00) có mask và box chuẩn. Tuy nhiên xuất hiện nhãn lỗi nghiêm trọng **`car #4` (77×5 px, vis=0.012, chỉ 55 pixel)** là một dải mỏng xíu dưới gầm xe buýt của chiếc xe con bị che gần như hoàn toàn phía sau — mắt người không thể nhận ra đây là ô tô. Bắt buộc phải lọc bỏ `car #4` bằng ngưỡng `min_visible` (ví dụ ≥ 0.15–0.20) và `min_area_px2`.
- Cần cải thiện kịch bản: Giữ khoảng cách camera–xe buýt đúng dải 10–14 m và cấm spawn xe buýt giao cắt mép vỉa hè; áp dụng bộ lọc hậu xử lý loại bỏ nhãn có `visibility < 0.15` hoặc chiều cao box `< 16 px` khỏi tập train.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Đoạn đường cong có tường chắn bê tông bên trái và nhà dân, hàng rào thấp bên phải. Độ sáng tương đối tối và có chút sương mờ ở nền xa (đúng tinh thần chập tối hơn), nhưng vẫn không thấy hạt mưa rơi hay phản chiếu mạnh của mặt đường ướt. Xe buýt đỗ chắn ngang gần chạm hàng rào bên phải; người đi bộ (vẫn cùng mẫu kaki) đi sang phải gần bánh trước xe buýt, không bị che khuất. Đường hoàn toàn vắng bóng phương tiện và người khác dù S-01 yêu cầu mật độ đến 40 xe và 20 người.
- Nhận xét nhãn: 2 vật thể hiển thị (`bus #1` 628×255 px, vis=0.98; `person #3` 44×138 px, vis=1.00), box và mask bám rất sát, không bỏ sót đối tượng nào. Phần gương chiếu hậu phải của xe buýt kéo box `bus #1` rộng thêm khoảng 30 px sang phải nhưng vẫn chấp nhận được. Cả 2 nhãn đạt chất lượng tốt để giữ.
- Cần cải thiện kịch bản: Đặt xe buýt chạy hoặc dừng theo đúng hướng làn đường cong thay vì cắt ngang vào hàng rào; tăng tỷ lệ xe nền (`num_vehicles` hoạt động gần vùng camera) và tăng hiệu ứng mưa rơi + giọt nước/đèn pha chói trên mặt đường ướt.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đoạn đường hai làn có dải phân cách cao bên trái và tòa nhà gạch đỏ bên phải. Ánh sáng đèn đường phản xạ nhẹ trên mặt đường ẩm nhưng vẫn không thấy mưa rơi rõ. Đuôi xe buýt vắt ngang qua dải phân cách trái. Bên trái có 1 xe sedan tối màu đang đi qua ngã tư khá tự nhiên; phía sau xe buýt có 1 xe con khác chỉ lộ phần gầm, đèn biển số trắng và ánh đèn hậu đỏ phản chiếu xuống mặt đường. Người đi bộ vẫn là cùng mẫu kaki đứng giữa làn, không bị xe buýt che.
- Nhận xét nhãn: `bus #1` (554×228 px, vis=0.99), `person #3` (38×119 px, vis=1.00) và `car #12` (207×71 px, vis=0.94, bị cắt nhẹ ở mép trái khung hình) đều có mask và box chính xác, nên giữ. Riêng **`car #7` (82×18 px, vis=0.183)** chỉ lộ dải gầm và vệt sáng dưới bụng xe buýt, hình dạng ô tô rất mơ hồ và nằm chồng vào chân `person #3` — nên lọc bỏ (ngưỡng `min_visible >= 0.20` hoặc chiều cao `< 20 px`) để tránh gây nhiễu detector.
- Cần cải thiện kịch bản: Chỉnh vị trí xe con phía sau xe buýt lệch sang trái/phải 2–4 m để nó ló ra một phần thân rõ ràng (vis 0.35–0.70) thay vì bị giấu hẳn dưới gầm xe buýt; tránh đặt đuôi xe buýt trèo lên dải phân cách.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: **Sai hoàn toàn bối cảnh thời tiết của kịch bản S-01**: toàn bộ cảnh diễn ra **bên trong hầm chui có mái che** với đèn huỳnh quang sáng mạnh (luma=98.2), tường gạch men trắng bên phải và cột trụ bê tông bên trái. Xe buýt bị chèn ngang lọt thỏm giữa cột trụ và tường hầm — tình huống không thể xảy ra ngoài thực tế. Mặt đường trong hầm lại bóng loáng như ngoài trời mưa, tạo cảm giác giả. Người đi bộ vẫn là cùng mẫu kaki đi bên trái sát bánh sau, còn phía sau gầm xe buýt có ánh đèn hậu đỏ hắt lên cột trụ.
- Nhận xét nhãn: `bus #1` (606×260 px, vis=0.99) và `person #3` (49×138 px, vis=1.00) có box/mask chuẩn xác. Tuy nhiên **`car #2` (38×9 px, vis=0.031, 185 px)** chỉ là một vệt xám cực mảnh dưới đuôi xe buýt, chồng vào chân `person #3` và không thể nhận diện bằng mắt thường — bắt buộc phải lọc bỏ.
- Cần cải thiện kịch bản: Loại bỏ các waypoint nằm trong hầm chui (`tunnel` / có mái che phía trên) khỏi danh sách điểm sinh kịch bản trời mưa S-01; đặt ngưỡng `min_visible >= 0.20` để tự động loại bỏ các dải xe gầm như `car #2`.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Khu phố cạnh tòa nhà ốp gạch trắng có nhiều cục nóng điều hòa bên phải, khung cảnh rất sáng (luma=100.3, gần như không còn cảm giác đêm mưa). Không có vệt mưa, mặt đường chỉ hơi phản xạ đều. Xe buýt đặt chắn ngang lòng đường với **bánh trước trèo hẳn lên vỉa hè** sát tòa nhà, đầu xe hướng thẳng vào tường. Người đi bộ vẫn là mẫu kaki quen thuộc đi ngay trên vạch kẻ trắng bên phải, không có xe hay người nào khác trên đường.
- Nhận xét nhãn: Chỉ có 2 vật thể (`bus #1` 614×275 px, vis=0.99; `person #3` 43×133 px, vis=1.00). Mask và box bám sát vật thể, không bỏ sót ai; nhãn sạch nhưng kịch bản quá đơn giản và trùng lặp cấu trúc (1 buýt ngang + 1 người 100% lộ diện).
- Cần cải thiện kịch bản: Ràng buộc toàn bộ 4 bánh xe buýt phải nằm trong vùng `Driving` lane (không lấn `Sidewalk`), giảm độ sáng đèn môi trường/độ cao mặt trời để đạt ánh sáng đêm thực sự, đồng thời thêm phương tiện nền và người đi bộ khác.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đoạn đường cong khu dân cư ít đèn (luma=68.0) với thảm cỏ và nhà gỗ hai bên. Lỗi vị trí rõ rệt: xe buýt đỗ ngang khúc cua và **bánh trước lún/cắt xuyên xuống thảm cỏ vỉa hè bên phải**, đuôi xe vươn ra giữa đường. Bề mặt nhựa đường ở góc dưới trái xuất hiện **vân đa giác/tam giác tối sáng bất thường** (artifact đồ họa), và vẫn không thấy mưa rơi. Đầu của người đi bộ (vẫn cùng mẫu kaki) nằm đè đúng dải đen chứa chữ "CARLA" trên thân xe nên tương phản đầu rất thấp. Không có xe nào khác.
- Nhận xét nhãn: 2 đối tượng (`bus #1` 604×255 px, vis=0.98; `person #3` 45×129 px, vis=1.00) đều có mask và box khít chính xác, không sót nhãn. Dữ liệu nhãn dùng được cho ca người độ tương phản thấp trước nền tối, nhưng lỗi bánh xe lún cỏ làm giảm tính chân thực.
- Cần cải thiện kịch bản: Kiểm tra loại lane của cả 4 góc footprint xe buýt để ngăn xe trèo lên cỏ/vỉa hè; khắc phục shader mặt đường ướt ở góc gần để tránh vệt tam giác loang lổ và đổi trang phục người đi bộ đa dạng hơn.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đoạn đường thẳng có tường gạch đỏ, dải cỏ và cây lá vàng bên phải. Mặt đường ở tiền cảnh góc dưới trái lộ rõ **lỗi lát ô vuông lặp lại (checkerboard/tiling reflection artifact)** rất giả của shader đường ướt, trong khi trên trời hoàn toàn không thấy hạt mưa. Xe buýt đặt chắn ngang cả hai làn, đầu xe gần sát gốc cây trên dải cỏ bên phải. Người đi bộ vẫn là cùng 1 mẫu kaki bước ngay giữa thân xe; toàn khung hình không có chiếc ô tô hay người nào khác (chỉ còn 1 vật thể `null` trong cả cảnh).
- Nhận xét nhãn: `bus #1` (544×239 px, vis=0.99) và `person #3` (38×115 px, vis=1.00) có box và mask chính xác, không bỏ sót vật thể nào. Tuy nhiên mật độ đối tượng quá nghèo nàn và gần như giống hệt ảnh 01, 03, 09.
- Cần cải thiện kịch bản: Cải thiện texture độ nhám mặt đường để xóa vệt ô vuông lặp; sinh thêm xe chạy ngược/cùng chiều xung quanh ego-vehicle (trong bán kính 15–50 m thay vì rải quá xa khắp bản đồ) để đạt mật độ thực tế như S-01 đặt ra.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Tuyến phố trước tòa chung cư màu be có cửa gara cuốn bên phải, độ sáng nền quá cao (luma=100.1) không giống ban đêm. Mưa chỉ thoáng rất mờ ở góc phải, gần như không nhận ra trời đang mưa. Xe buýt nằm khá gần camera (chiếm 680×302 px) và chắn vuông góc qua vạch vàng đôi; đáy lốp trước hơi bị bẹt/lún nhẹ xuống mặt nhựa đường. Người đi bộ (vẫn cùng mẫu kaki) đi ngay trước bánh sau, đầu hơi hòa vào mảng đen logo CARLA; không có xe hay người nào khác thấy được dù metadata có tới 34 vật thể bị che/ngoài khung.
- Nhận xét nhãn: 2 vật thể (`bus #1` 680×302 px, vis=0.98; `person #3` 52×146 px, vis=1.00) có mask và box chuẩn, không sót nhãn. Cả hai đều rõ và đủ lớn, có thể giữ, nhưng bị trùng gần như hoàn toàn góc phố với ảnh 28.
- Cần cải thiện kịch bản: Tăng độ tối ban đêm (hạ sun altitude, giảm cường độ đèn môi trường), thay đổi hướng và khoảng cách xe buýt linh hoạt hơn (8–20 m), và chọn các góc đường cách nhau xa hơn để tránh lặp cùng tòa nhà.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Tiếp tục lặp lại hành lang tường chắn bê tông bên phải như ảnh 02 và 04. Xe buýt đặt vuông góc sát tường đến mức **đèn pha chiếu một quầng sáng tròn cực chói trực diện vào tường cách chỉ vài chục cm**, còn đuôi xe nhô sang dải phân cách trái — cực kỳ phi logic. Có thể thấy mũi một xe con tối màu ló ra bên trái đuôi xe buýt với đèn pha bật sáng, cùng ánh đèn hậu đỏ dưới gầm sau xe buýt. Người đi bộ vẫn là cùng mẫu kaki đứng giữa mũi tên rẽ trái trên mặt đường; không thấy mưa rơi rõ rệt.
- Nhận xét nhãn: Có 4 vật thể: `bus #1` (533×216 px, vis=0.99) và `person #3` (36×113 px, vis=1.00) chính xác, nên giữ; **`car #17` (23×29 px, vis=0.265)** là mũi xe ló ra bên trái xe buýt, hơi nhỏ và bị che 73% nhưng vẫn nhìn ra đèn pha và đầu xe nên có thể cân nhắc giữ làm ca che khuất khó (hoặc lọc nếu đặt ngưỡng diện tích > 700 px²); riêng **`car #2` (80×6 px, vis=0.028, 144 px)** chỉ là khe mỏng dưới gầm đuôi xe buýt, bắt buộc phải lọc bỏ.
- Cần cải thiện kịch bản: Cấm đặt xe buýt xoay đầu trực diện vào tường chắn ở khoảng cách < 3 m; lọc bỏ các nhãn `visibility < 0.15` trong pipeline xuất nhãn; giãn cách vị trí chụp để không lặp hành lang tường chắn tới 6 lần trong lô 30 ảnh.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: **Trùng lặp gần như nguyên xi bối cảnh và diễn biến của ảnh 04 (`1ec8b76a.png`)** — cùng tường chắn bê tông, cùng dải phân cách trái, cùng chiếc coupe thể thao màu đỏ sẫm chạy lên dốc bên phải, chỉ dịch camera lên một chút (mất cái cây tiền cảnh, thay bằng cột đèn) và người đi bộ dịch vào giữa đường hơn. Ánh sáng tối vừa phải, mặt đường ẩm nhưng vẫn thiếu vệt mưa rơi. Đuôi xe buýt vẫn chờm lên dải phân cách trái.
- Nhận xét nhãn: 3 vật thể (`bus #1` 615×263 px, vis=0.99; `person #3` 48×140 px, vis=1.00; `car #14` 181×59 px, vis=0.97, bị cắt nhẹ ở mép phải khung hình). Tất cả box và mask đều sát, rõ nét, không thiếu nhãn nào. Tuy nhãn sạch nhưng ảnh bị gần-trùng (near-duplicate) với ảnh 04, dễ gây rò rỉ dữ liệu nếu chia train/val ngẫu nhiên.
- Cần cải thiện kịch bản: Khi lấy mẫu frame từ chuỗi mô phỏng, bổ sung bước khử trùng lặp (chỉ lấy 1 frame cho mỗi vị trí/kịch bản hoặc yêu cầu thay đổi góc quay, thời tiết, phương tiện khác hẳn) và chia split theo cảnh (scene-level split).

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Lần thứ 4 xuất hiện đúng tuyến đường tường chắn bê tông bên phải và dải phân cách trái (lặp với ảnh 02, 04, 13, 14). Lỗi va chạm địa hình rất rõ: **bánh sau của xe buýt bị cắt phẳng và lún sâu vào khối dải phân cách**, trong khi đầu xe sát rạt tường bê tông. Người đi bộ vẫn là cùng mẫu kaki đứng sát bánh trước bên phải; không thấy bất kỳ ô tô hay người nào khác dù metadata ghi nhận tới 41 đối tượng `null`. Mặt đường bóng mờ, không thấy mưa rơi.
- Nhận xét nhãn: 2 vật thể (`bus #1` 564×230 px, vis=0.98; `person #3` 38×122 px, vis=1.00). Mask `bus #1` bị vát phẳng ở đáy bánh sau đúng theo vết lún vào dải phân cách; box và lớp đều chuẩn so với hình render, không sót đối tượng, nhưng hình ảnh sai vật lý do lỗi lún lốp.
- Cần cải thiện kịch bản: Sửa logic tính cao độ `z` và kiểm tra va chạm với `curb/median` khi spawn xe buýt; giảm số lần lấy mẫu trên đoạn đường tường chắn này của Town03 và chuyển sang nhiều tuyến phố khác nhau.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Đường khu dân cư hẹp hai làn có nhà đá bên trái và vỉa hè, ghế công viên, thùng rác bên phải. Điểm sáng hiếm hoi của lô là **xuất hiện người đi bộ thứ hai khác mẫu** (nữ mặc áo xanh lá, quần đen đứng trên vỉa hè bên phải) — tuy nhiên tư thế đứng cứng đờ, nhìn vô hồn ngay sát mũi xe buýt đang chắn ngang đường nên trông vẫn khá "game". Xe buýt quá dài so với lòng đường hẹp nên đuôi xe vắt sang vỉa hè trái còn mũi xe gần đụng người trên vỉa hè phải. Mưa vẫn không thấy rõ, ánh sáng khá sáng (luma=93.3).
- Nhận xét nhãn: 3 vật thể (`bus #1` 629×271 px, vis=0.98; `person #3` 48×145 px, vis=1.00; `person #7` 53×187 px, vis=1.00). Cả 3 mask và box đều rất sát, không bỏ sót ai; lưu ý góc trên phải box `bus #1` (do gương chiếu hậu vươn ra) hơi chồng nhẹ lên đầu `person #7`. Cả 3 nhãn đều có giá trị cao, nên giữ.
- Cần cải thiện kịch bản: Tăng mạnh tỷ lệ cảnh có từ 2–5 người đi bộ với trang phục, dáng đi, độ tuổi đa dạng (không chỉ đứng tĩnh trên vỉa hè mà có người đang bước xuống lòng đường hoặc bị xe buýt che một phần); không đặt xe buýt ngang toàn bộ đường hẹp.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Đoạn đường rộng cạnh tường gạch đỏ bên phải và cầu vượt ở xa phía trái (tương tự khu vực ảnh 11). Ánh sáng chập tối trung bình, không thấy hạt mưa rơi; phần đường nhựa ở dưới giữa lộ rõ các mảng phản chiếu hình vuông thô (tiling artifact). Xe buýt lại ở khá gần (656×298 px) đỗ chắn ngang vạch vàng đôi và chạm lề phải. Người đi bộ vẫn là cùng mẫu kaki đi sát bánh sau, phần đầu tối hòa vào nền dải đen trên thân xe buýt. Hoàn toàn không có xe khác.
- Nhận xét nhãn: 2 vật thể (`bus #1` 656×298 px, vis=0.98; `person #3` 53×148 px, vis=1.00). Box và mask đều sát, không bỏ sót đối tượng nào. Tuy nhiên ảnh quá đơn điệu so với các ảnh 01, 11, 12 và không có ca che khuất nào cho `person`.
- Cần cải thiện kịch bản: Đổi mẫu xe buýt/màu sơn (để tránh mô hình học vẹt mỗi chiếc Fuso trắng-xanh có chữ CARLA), thêm xe con và người đi bộ ló từ sau đuôi xe buýt, đồng thời tăng cường hiệu ứng mưa rơi thực tế.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đoạn đường hai làn có vỉa hè rộng bên trái và hàng rào gỗ trắng cùng bụi cây bên phải. Xe buýt đặt rất gần camera (726×292 px, chiếm hơn 75% bề ngang ảnh) chắn kín ngang đường: đuôi xe chờm hẳn qua vỉa hè trái, còn đầu xe sát rạt hàng rào trắng bên phải. Mặt đường bóng sáng đều (luma=94.2), hầu như không thấy mưa hay sương mù. Vẫn duy nhất người đi bộ mặc đồ kaki đi ở giữa xe, lộ diện 100%, không có phương tiện nào khác.
- Nhận xét nhãn: 2 vật thể (`bus #1` 726×292 px, vis=0.99; `person #3` 52×163 px, vis=1.00). Mask và box rất khít, không sót đối tượng, nhưng 26 vật thể khác trong metadata đều bị xe buýt che kín hoặc nằm ngoài khung nên ảnh thiếu tính đa dạng đối tượng.
- Cần cải thiện kịch bản: Tăng khoảng cách đặt xe buýt lên 12–18 m và đặt song song/chéo làn đường thay vì chắn kín toàn bộ khung hình ở cự ly quá gần (giúp nhìn thấy cả giao thông phía sau và tạo được tình huống người ló ra từ sau xe).

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư có đèn tín hiệu ở trung tâm phố, hai bên có nhà gạch với cửa sổ sáng đèn khá có không khí buổi tối (luma=71.1); xuyên qua cửa kính xe buýt còn thấy chấm đèn tín hiệu xanh phía sau. Tuy nhiên mặt đường vẫn chỉ bóng nhẹ chứ không thấy hạt mưa rơi. Xe buýt đỗ vuông góc ngay trên vạch dừng ngã tư, còn người đi bộ mẫu kaki đứng nghiêng người khá mảnh (chỉ rộng 27 px) ở giữa đường. Dù là ngã tư lớn nhưng không hề có xe cộ hay người qua lại nào khác.
- Nhận xét nhãn: 2 vật thể (`bus #1` 582×237 px, vis=0.99; `person #3` 27×126 px, vis=1.00). Box và mask bám sát chính xác (kể cả dáng đứng nghiêng hẹp của `person #3`), không thiếu nhãn nào. Có thể giữ nhãn nhưng giá trị học thêm thấp vì trùng bố cục với nhiều ảnh trước.
- Cần cải thiện kịch bản: Với bối cảnh ngã tư có đèn đỏ, cần cho xe con dừng chờ ở làn bên cạnh và đối diện, thêm người đi bộ qua vạch kẻ đường theo nhóm 2–4 người, đồng thời tăng `precipitation` và bật hiệu ứng giọt mưa trên kính camera.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Đoạn đường chạy ngay dưới gầm cầu vượt đường sắt bằng thép rỉ vàng. Ánh sáng đèn gầm cầu khá sáng (luma=88.2), hầu như không thấy mưa rơi. Lỗi bố trí phi thực tế: xe buýt chắn ngang cả hai làn vạch vàng đôi, còn **đầu xe gần như đâm thẳng vào trụ cầu bê tông lớn bên phải** (gương chiếu hậu vắt sát mặt trụ cầu). Vẫn chỉ có duy nhất người đi bộ mẫu kaki bước gần bánh trước, không có xe nền nào khác.
- Nhận xét nhãn: 2 vật thể (`bus #1` 594×258 px, vis=0.99; `person #3` 41×128 px, vis=1.00). Mask và box bám chuẩn; riêng ở mép phải box `bus #1` bao trùm luôn một phần trụ cầu bê tông vì cần gương chiếu hậu nhô ra trước trụ cầu. Nên cân nhắc giữ hoặc thay thế bằng cảnh xe buýt không áp sát trụ cầu.
- Cần cải thiện kịch bản: Kiểm tra khoảng cách an toàn tối thiểu (≥ 2 m) tới các trụ cầu/vật cản trước mũi và sau đuôi xe buýt khi spawn; bổ sung xe lưu thông dưới gầm cầu và làm tối ánh sáng phù hợp kịch bản đêm mưa.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Ngã tư rộng có cầu vượt chạy ngang nền xa và cột đèn tín hiệu bên phải. Ánh sáng vẫn hơi sáng phẳng (luma=92.4), mưa không rõ. Xe buýt tiếp tục chắn ngang toàn bộ ngã tư, người đi bộ mẫu kaki đi trước bánh sau. Điểm tích cực là bên trái sau đuôi xe buýt có 1 xe sedan xanh đen bật đèn pha chiếu sáng xuống mặt đường ướt đang tiến tới (bị xe buýt che gần một nửa thân) — đây là tình huống che khuất tự nhiên, có ích cho huấn luyện.
- Nhận xét nhãn: `bus #1` (687×271 px, vis=0.98), `person #3` (54×154 px, vis=1.00) và `car #4` (129×77 px, vis=0.58) có mask và box rất chính xác, đặc biệt `car #4` là mẫu xe bị che một nửa rất tốt cần giữ. Tuy nhiên xuất hiện **nhãn rác siêu nhỏ `car #2` (6×2 px, vis=0.001, chỉ 9 pixel)** nằm sát lốp sau xe buýt, hoàn toàn vô hình trên ảnh RGB — bắt buộc phải lọc bỏ.
- Cần cải thiện kịch bản: Áp dụng ngay bộ lọc hậu xử lý loại bỏ các đối tượng có `area < 400 px²` hoặc `visibility < 0.15` để diệt triệt để nhãn rác kiểu `car #2`; bổ sung thêm người đi bộ bị che một phần tương tự `car #4`.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: **Lặp lại lỗi bối cảnh trong hầm chui** như ảnh 08 (cùng tường gạch trắng, trần bê tông, đèn tuýp và trụ lớn bên trái), hoàn toàn trái với kịch bản "đêm mưa" ngoài trời. Xe buýt bị ép ngang lòng hầm; cột trụ bê tông lớn ở tiền cảnh trái che khuất toàn bộ phần đuôi xe buýt và tạo cảm giác đuôi xe cắm sát vào sau trụ, còn mũi xe gần chạm tường phải. Không thấy mưa, không có xe khác, vẫn chỉ có mẫu người đi bộ kaki đi trước bánh trước.
- Nhận xét nhãn: `bus #1` (552×249 px, vis=0.86) bị cột trụ che gọn phần đuôi nên box và mask cắt sắc nét theo mép trụ, chính xác về mặt toán học; `person #3` (44×137 px, vis=1.00) chuẩn xác. Dù nhãn không lỗi kỹ thuật, toàn bộ frame lệch domain thời tiết mưa ngoài trời và bố trí xe buýt ngang hầm là phi thực tế.
- Cần cải thiện kịch bản: Lọc bỏ toàn bộ khu vực hầm chui (tunnel) khỏi tập waypoint của S-01; nếu muốn giữ bài toán che khuất bởi cột trụ thì dùng cột cầu vượt hoặc trạm chờ xe buýt ngoài trời có mưa thật.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: **Ảnh sáng nhất cả lô (luma=110.4)**, trông giống buổi chiều râm mát dưới gầm cầu vượt hơn hẳn kịch bản "đêm mưa" mặt trời −8°. Bối cảnh dưới gầm cầu sắt vàng (gần giống ảnh 20 và 26), bên trái có ghế công viên, bên phải là mặt tiền cửa hàng. Lỗi vật lý rõ: xe buýt đỗ chắn ngang cả hai làn và **lốp trước bị cắt lún vào vỉa hè bê tông cao bên phải**. Không thấy giọt mưa nào, đường vắng tanh chỉ có mỗi người đi bộ mẫu kaki ở giữa.
- Nhận xét nhãn: 2 vật thể (`bus #1` 683×282 px, vis=0.98; `person #3` 49×153 px, vis=1.00). Mask và box bám sát biên hình render (đáy lốp trước cũng bị cắt thẳng theo mép vỉa hè), không sót vật thể nào. Tuy nhiên do ánh sáng quá sáng sai kịch bản và lỗi bánh xe lún vỉa hè, ảnh kém chất lượng về mặt mô phỏng.
- Cần cải thiện kịch bản: Điều chỉnh lại exposure/auto-exposure của camera cảm biến (tắt auto-exposure quá mạnh dưới đèn đường) để giữ đúng độ tối ban đêm; ràng buộc vị trí spawn xe buýt không vượt quá mép bó vỉa.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: **Lỗi mô phỏng nặng nhất cả lô**: tiếp tục ở trong hầm chui (sai kịch bản mưa) và **xe buýt bị spawn xuyên thẳng qua một trụ bê tông khổng lồ**, trụ cầu chẻ đôi thân xe và nuốt trọn bánh sau vào bên trong! Đồng thời, người đi bộ mẫu kaki đứng ngay sát mặt tối của trụ bê tông (luma ảnh chỉ 49.1) nên gần như chìm hẳn vào bóng đen, mắt thường rất khó thấy nếu không nhìn overlay. Đường cong trong hầm hoàn toàn không có xe khác.
- Nhận xét nhãn: `bus #1` (628×274 px, vis=0.66) có **mask bị xẻ làm 2 mảnh rời nhau** ở hai bên trụ cầu, khiến 1 bounding box duy nhất phải ôm trọn cả mảng trụ bê tông khổng lồ ở giữa (~34% diện tích box là cột bê tông); `person #3` (53×150 px, vis=1.00) có mask/box đúng vị trí nhưng quá tối. **Bắt buộc loại bỏ cả frame này** khỏi tập dữ liệu vì lỗi xuyên vật thể phi vật lý và box bị nhiễu nền trụ cầu nặng.
- Cần cải thiện kịch bản: Bắt buộc bật kiểm tra va chạm (spawn collision check) và loại bỏ hầm chui khỏi bản đồ sinh S-01; thêm quy tắc tự động loại frame nếu một đối tượng bị cắt thành nhiều thành phần rời bởi vật cản tĩnh đâm xuyên thân.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Một trong số rất ít ảnh **đạt đúng không khí ban đêm tối thật (luma=40.0)** và có vạch kẻ người đi bộ (zebra crossing) hợp lý trước mặt xe buýt tại một nút giao khu dân cư. Bên phải phía sau mũi xe buýt có 1 xe con màu đỏ bật đèn pha chiếu sáng mặt đường ẩm đang ló ra khá chân thực; người đi bộ mẫu kaki bước ngay trên vạch sang đường (độ tương phản thấp do tối, tạo ca huấn luyện đêm thực tế tốt). Điểm trừ là vẫn chưa thấy hạt mưa rơi rõ và xe buýt vẫn nằm chắn ngang ngay sau vạch kẻ.
- Nhận xét nhãn: `bus #1` (547×248 px, vis=0.99), `person #3` (33×117 px, vis=1.00) và **`car #6` (57×36 px, vis=0.46)** đều có mask và box chuẩn; riêng `car #6` là ca xe bị che khuất một nửa ở ban đêm rất đáng giữ. Tuy nhiên có **nhãn rác siêu nhỏ `car #2` (3×3 px, vis=0.002, chỉ 7 pixel)** nằm sát trước lốp sau xe buýt (chỉ thấy chút ánh đỏ hắt dưới đường), bắt buộc phải lọc bỏ.
- Cần cải thiện kịch bản: Lấy độ phơi sáng/tối như ảnh này làm chuẩn cho kịch bản đêm, nhưng bổ sung thêm vệt mưa rơi dày hơn và đèn hậu/đèn xi-nhan xe buýt; lọc bỏ hoàn toàn các nhãn dưới ngưỡng `min_area_px2` (ví dụ < 400 px²) và `min_visible < 0.15`.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Lặp lại tuyến đường chạy dưới gầm cầu sắt vàng (rất giống ảnh 20 và 23), ánh sáng tổng thể sáng đều (luma=94.9) không giống đêm mưa. Mặt đường tiền cảnh lộ rõ vân ô vuông phản chiếu lặp lại giả tạo. Xe buýt nằm chắn ngang vạch vàng đôi, đầu xe chạm lề phải ngay sát trụ điện; người đi bộ mẫu kaki bước giữa đường. Xa tít phía trái dưới gầm cầu có 1 xe con rất xa gần như chỉ là chấm xám mờ.
- Nhận xét nhãn: `bus #1` (654×279 px, vis=0.99) và `person #3` (48×146 px, vis=1.00) chính xác, nên giữ. Đáng chú ý nhất là **`car #4` (9×4 px, diện tích 36 px², chỉ 27 pixel) nhưng lại có `vis=1.00`** — đây là minh họa điển hình cho thấy chỉ lọc theo `visibility` là chưa đủ, bắt buộc phải lọc thêm theo diện tích/kích thước tối thiểu (bỏ vật dưới ~20×20 px) vì `car #4` quá bé, hoàn toàn không có đặc trưng hình dạng ô tô.
- Cần cải thiện kịch bản: Áp dụng đồng thời ngưỡng `min_area_px2 >= 400` (hoặc `min_side >= 16–20 px`) bên cạnh `min_visible`; hạn chế lấy lặp đoạn gầm cầu vượt này và tăng độ tối + mật độ mưa thực tế.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: **Ảnh tối nhất cả lô (luma=30.7)** tại lối ra/vào đường dẫn hầm có hai bức tường bê tông cao kẹp hai bên. Lỗi va chạm nghiêm trọng: **phần đuôi xe buýt (~20% thân xe) bị cắm/cắt thẳng vào bức tường tối lớn bên trái**, còn mũi xe áp sát tường bên phải với ánh đèn pha hắt sáng mảng tường. Người đi bộ mẫu kaki đứng sát bức tường tối và bánh sau xe buýt, gần như đen hoàn toàn chỉ lộ chút ánh sáng phản chiếu dưới chân — cực khó phát hiện bằng mắt thường. Không thấy mưa rơi và không có xe khác.
- Nhận xét nhãn: `bus #1` (492×243 px, vis=0.80) bị tường bên trái cắt thẳng đuôi nên mask/box khớp với phần còn lộ; `person #3` (29×131 px, vis=1.00) có box đúng vị trí nhưng ảnh quá tối đến mức mất hầu hết chi tiết người. Do xe buýt cắm thẳng vào tường bê tông rất phi vật lý, nên loại frame này khỏi tập train.
- Cần cải thiện kịch bản: Loại bỏ các đoạn đường dẫn hầm hẹp có tường cao sát làn đường khỏi danh sách spawn xe buýt ngang; bổ sung kiểm tra va chạm với tường chắn và bật đèn pha của xe gắn camera (ego-vehicle) để chiếu sáng tự nhiên hơn cho người đi bộ trong đêm tối.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Lặp lại đúng góc tòa chung cư màu be có cửa gara như ảnh 12 (`6274601d.png`), độ sáng vẫn quá cao (luma=93.5) và không thấy mưa rơi rõ rệt. Xe buýt nằm chắn ngang vạch vàng đôi, đáy lốp trước trông hơi bẹt vào mặt đường. Điểm cộng hiếm hoi (tương tự ảnh 16) là có thêm **người đi bộ thứ hai (`person #29`)** — nam mặc áo sơ mi ca-rô và quần jean đứng trên vỉa hè bên phải quay lưng lại, tạo thêm đa dạng mẫu người. Tuy nhiên người đi bộ chính vẫn là cùng mẫu kaki đứng ngay trước bánh trước và lộ diện hoàn toàn. Không thấy xe con nào (35 vật thể `null`).
- Nhận xét nhãn: 3 vật thể hiển thị (`bus #1` 670×274 px, vis=0.98; `person #3` 53×152 px, vis=1.00; `person #29` 40×92 px, vis=1.00). Tất cả mask và box đều rất gọn, chính xác, không bị chồng lấn hay bỏ sót ai; nhãn sạch, nên giữ (nhưng cần lưu ý tránh để chung ảnh 12 và ảnh 28 vào hai tập train/val khác nhau).
- Cần cải thiện kịch bản: Đa dạng hóa tư thế và hướng di chuyển của người đi bộ phụ (băng qua đường, bước từ vỉa hè xuống, mang ba lô/ô thay vì đứng quay mặt vào tường), giảm độ sáng đêm và tránh lặp cùng vị trí tòa nhà.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư có đèn tín hiệu và đảo phân cách bo tròn bên trái. Ánh sáng mặt đường sáng đều (luma=84.4), mặt đường ẩm bóng nhưng không có hạt mưa rơi. Xe buýt đặt chắn ngang ngay trước vạch dừng, **bánh trước đè sát bó vỉa và mũi xe chỉ cách cột đèn tín hiệu bên phải vài centimet**. Dưới gầm đuôi xe buýt có vệt sáng đỏ của đèn hậu một chiếc xe con bị che khuất hoàn toàn phía sau. Người đi bộ vẫn là cùng mẫu kaki bước trước bánh sau; không có xe nào khác nhìn thấy được.
- Nhận xét nhãn: 2 vật thể hiển thị (`bus #1` 598×245 px, vis=0.98; `person #3` 40×131 px, vis=1.00), chiếc xe phía sau bị che 100% (`null`) đã được ẩn đúng, không gây nhãn rác như các ảnh 05, 08, 21. Mask và box rất sát, không bỏ sót đối tượng rõ nào, nên giữ.
- Cần cải thiện kịch bản: Giữ khoảng cách an toàn giữa mũi xe buýt với cột đèn tín hiệu/vỉa hè; dịch vị trí xe con phía sau và bổ sung người đi bộ băng ngang có mức che khuất 30%–70% để khớp đúng mục tiêu huấn luyện ca nguy hiểm của S-01.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: **Lần thứ 6 lặp lại chính xác đoạn đường tường chắn bê tông bên phải** (trùng tuyến với các ảnh 02, 04, 13, 14, 15). Xe buýt tiếp tục đỗ vuông góc sát tường bê tông với đèn pha chiếu lóa thành vòng tròn trắng ngay mặt tường, đuôi xe chạm mép dải phân cách trái. Mặt đường có một vài vệt phản chiếu mờ, vẫn không thấy mưa rơi rõ ràng. Người đi bộ mẫu kaki đi qua gần bánh trước bên phải; phía sau đuôi xe buýt có 1 xe con bị che gần hết, chỉ thò hai phần đáy bánh xe nhỏ và vệt đèn hậu đỏ mờ dưới gầm.
- Nhận xét nhãn: `bus #1` (539×226 px, vis=0.98) và `person #3` (38×117 px, vis=1.00) có mask/box chính xác, nên giữ. Riêng **`car #2` (81×11 px, vis=0.094, 428 px)** chỉ lộ 2 mẩu lốp đen xíu dưới gầm đuôi xe buýt, chiều cao chỉ 11 px và bị che hơn 90% — rất dễ gây false positive nếu đem train, cần lọc bỏ bằng ngưỡng `min_visible >= 0.15–0.20` và chiều cao tối thiểu.
- Cần cải thiện kịch bản: Áp dụng bộ lọc `min_visible` + `min_area_px2`, sửa thuật toán chọn điểm spawn tránh lặp cùng một tuyến đường tường chắn và kiểm tra khoảng trống phía trước đầu xe buýt để không đâm thẳng vào tường.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất:
  1. **Đặt xe buýt phi thực tế và lỗi va chạm vật lý (clipping):** 30/30 ảnh đều đặt cùng 1 mẫu xe buýt Mitsubishi Fuso Rosa trắng-xanh chắn ngang vuông góc gần 90° giữa lòng đường theo đúng 1 hướng (đầu quay phải). Hậu quả là hàng loạt lỗi va chạm nặng: cây đâm xuyên thân xe (`02`), trụ hầm chẻ đôi thân xe (`24`), đuôi xe cắm vào tường (`27`), xe kẹt ngang trong hầm chui (`08`, `22`, `24`), bánh xe lún/trèo lên vỉa hè, dải phân cách hoặc bãi cỏ (`02`, `04`, `05`, `09`, `10`, `15`, `23`, `29`), và đầu xe chiếu pha trực diện sát tường bê tông (`13`, `30`).
  2. **Thiếu đa dạng nghiêm trọng về đối tượng, góc cảnh và mật độ (lệch kịch bản S-01):** Tất cả 30/30 ảnh chỉ lặp lại **đúng 1 mẫu người đi bộ chính (`person #3` mặc đồ kaki)** và luôn lộ diện 100% (`vis = 1.00`) đi ngay phía trước thân xe buýt — hoàn toàn không có frame nào thể hiện đúng tình huống nguy hiểm cốt lõi là người đi bộ bị xe buýt che một phần rồi bất ngờ ló ra. Chỉ có 2/30 ảnh có thêm người đi bộ thứ hai (nhưng đứng yên trên vỉa hè ở ảnh `16`, `28`), và 20/30 ảnh không có chiếc ô tô nào khác hiển thị rõ dù S-01 đặt tối đa 40 xe và 20 người. Nền cảnh cũng lặp dày đặc (riêng hành lang tường chắn bê tông lặp 6/30 ảnh, gầm cầu vượt lặp 3 ảnh, hầm chui lặp 3 ảnh, chung cư be lặp 2 ảnh).
  3. **Sai lệch điều kiện thời tiết/ánh sáng "đêm mưa" và nhiễu nhãn kích thước siêu nhỏ/che khuất cực nặng:** Hầu hết khung hình quá sáng phẳng (luma 85–110, thậm chí 3 ảnh chụp trong hầm chui có mái che không thể có mưa), hầu như không thấy hạt mưa rơi, sương mù hay vũng nước, trong khi mặt đường ướt lộ rõ lỗi ô vuông phản chiếu lặp lại (`10`, `11`, `17`, `26`). Về nhãn tự sinh, tuy mask/box bám sát hình học 3D nhưng xuất hiện **8 nhãn ô tô rác** có `visibility` cực thấp (0.001–0.183, chỉ lộ dải gầm 2–18 px dưới bụng xe buýt ở ảnh `05`, `07`, `08`, `13`, `21`, `25`, `30`) hoặc quá bé ở xa (`26`: 9×4 px dù `vis = 1.00`), cần lọc bỏ trước khi huấn luyện.

- Tình huống còn thiếu:
  - **Ca che khuất thực sự với người đi bộ:** Người lớn và đặc biệt là **trẻ em** (thấp hơn, dễ bị đầu/đuôi xe buýt che khuất hoàn toàn đến giây cuối) đang bước ló ra 20%–70% cơ thể từ phía sau một chiếc xe buýt **đỗ dọc lề đường đúng luật**.
  - **Điều kiện thời tiết khắc nghiệt đúng nghĩa:** Đêm tối mưa rào nặng hạt (có vệt mưa, giọt nước bám kính lái, phản chiếu đèn xe/đèn đường chói lòa trên mặt đường ngập nước), sương mù dày làm giảm tầm nhìn xa, và ngược sáng đèn pha/nắng chiều.
  - **Bối cảnh và giao thông Việt Nam thực tế:** Toàn bộ lô CARLA dùng bản đồ Town03 kiểu phương Tây đường rộng, vắng xe; thiếu hẳn đường phố đông đúc giờ tan tầm, ngõ/hẻm hẹp có nhiều xe đỗ ven đường và người đi bộ len lỏi, xe máy/người đi xe hai bánh dày đặc, biển hiệu và hạ tầng giao thông Việt Nam.
  - **Đa dạng phương tiện và người đi bộ:** Thiếu đa dạng chủng loại/màu sắc xe buýt (buýt đô thị vàng/xanh/đỏ, xe khách cỡ lớn), góc nhìn xe buýt (đỗ dọc, chéo, hướng từ trước/sau, xa/gần), và thiếu người đi bộ đa dạng độ tuổi, trang phục (áo mưa, áo khoác tối màu, cầm ô, đi theo nhóm).

- Đề xuất kịch bản cho lần chạy sau:
  - **Sửa hình học và kiểm tra va chạm (Spawn & Geometry):** Đặt xe buýt đỗ song song sát lề đường hoặc đang nhập làn/rẽ góc tự nhiên (yaw chênh 0°–30° so với làn, toàn bộ 4 bánh nằm trong `Driving` lane); bật kiểm tra va chạm với cây, cột, tường, vỉa hè và loại bỏ hoàn toàn các waypoint nằm trong hầm chui (`tunnel`). Không chọn các điểm chụp cách nhau dưới 50 m trên cùng đoạn đường, và mở rộng sang nhiều bản đồ (`Town01`, `Town02`, `Town05`, `Town10HD`) với nhiều seed khác nhau.
  - **Tái thiết kế ca nguy hiểm cốt lõi:** Tạo chuỗi frame liên tiếp (burst 5–8 frame/tình huống) khi người đi bộ (ngẫu nhiên hóa nhiều blueprint: trẻ em, người lớn, đồ tối/sáng, tốc độ đi bộ/chạy) bước ra từ phía sau mũi hoặc đuôi xe buýt đang đỗ dọc lề, đảm bảo thu được các mức `visibility` 0.25–0.85 thay vì luôn 1.00.
  - **Chỉnh ánh sáng, thời tiết và mật độ giao thông:** Hạ `sun_altitude_angle` xuống −12° đến −18°, cố định/giới hạn auto-exposure của camera để ảnh đạt độ tối ban đêm thật (và bật đèn pha xe ego); tăng `precipitation` lên 65–85, `precipitation_deposits` lên 60–80, `fog_density` lên 25–45 (và thêm kịch bản sương mù dày 60–80); sinh xe nền và người đi bộ tập trung trong bán kính 10–60 m quanh xe ego (thay vì rải loãng toàn bản đồ) để mật độ hiển thị đạt 4–12 xe và 3–8 người/khung hình.
  - **Bổ sung bộ lọc hậu xử lý nhãn:** Thiết lập `min_area_px2 = 400` (tương đương ≥ 20×20 px ở 960×540) và `min_visible = 0.20` cho `car`/`bus`, `0.15` cho `person`, đồng thời loại tự động các frame có đối tượng chính bị vật cản tĩnh cắt rời hoặc xuyên thân (clipping check).
