# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Chập tối, đèn đủ để thấy rõ vật chính; đường chỉ hơi ẩm, không thấy hạt mưa. Xe buýt nằm ngang giữa đường, nền là nhà đỏ nhiều tầng bên trái và nhà nhỏ bên phải. Một người đi trước nửa đầu xe, thấy toàn thân. Đúng S-01 về bố cục; lệch vì không có xe con, không có người thứ hai.
- Nhận xét nhãn: Mask người (vis 1,00, box 42×128) ôm sát đầu đến chân. Box xe buýt (vis 0,99) khớp thân xe, mép phải nới ra để chứa gương chiếu hậu. Không thấy vật thuộc ba lớp nào bị thiếu nhãn; cả hai vật đều nên giữ.
- Cần cải thiện kịch bản: Tăng mưa 42 → 70 kèm vũng nước; thêm một xe con phía trước và người đứng ở vỉa hè phải để tăng mật độ.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Tối vừa, một đèn đường chói phía trên, tường đá bên phải. Tán cây che góc trên trái xe buýt, thân cây hiện cả dưới gầm và sau cửa kính, trông như cây xuyên qua xe. Bánh sau nằm trên vỉa hè. Người đi trước bánh trước. Mặt đường có phản chiếu nhưng không thấy mưa rơi.
- Nhận xét nhãn: Xe buýt vis 0,94 do tán cây; mask đã chừa phần lá che phía trước, đúng. Người (48×145, vis 1,00) box sát. Giữ cả hai, nhưng nên đánh dấu ảnh này vì lỗi dựng cảnh.
- Cần cải thiện kịch bản: Thêm kiểm tra va chạm khi đặt xe buýt để không chồng lên cây và vỉa hè; dời vị trí spawn khoảng vài mét ra lòng đường.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Chập tối khá sáng, ngã tư thoáng có cột đèn, đèn giao thông và nhà trắng phía xa. Đường bóng nhẹ, mưa không rõ. Xe buýt ngang đường, người băng qua trước giữa thân xe, không bị che. Không có xe con hay người khác.
- Nhận xét nhãn: Box người 40×120 vis 1,00 sát, kể cả phần chân. Box xe buýt vis 0,99 hợp lý. Không thấy vật thiếu nhãn.
- Cần cải thiện kịch bản: Cảnh ngã tư rộng phù hợp để thêm xe chạy tự do ở hai nhánh và 3–5 người đi bộ; tăng mưa lên khoảng 70.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Tối hơn các ảnh đầu, tường có đèn hắt phía sau. Thân cây lớn đứng trước đuôi xe buýt. Người đứng trên vỉa hè sát đuôi xe, nền sau lưng tối nên hơi khó tách. Có một xe con đỏ bên phải phía sau. Chưa đúng ý băng ngang trước xe buýt vì người còn trên vỉa hè.
- Nhận xét nhãn: Xe buýt vis 0,93 do cây che; mask chừa thân cây và lá. Người 44×123 vis 1,00 box sát. Car #16 (129×39, vis 1,00) nhỏ và tối nhưng vẫn nhận ra, nên giữ.
- Cần cải thiện kịch bản: Giữ làm ca tương phản thấp. Thêm vài frame người bước từ vỉa hè xuống lòng đường và một frame người nấp sau thân cây, ló một nửa.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Trời tối, đèn đường đủ sáng để thấy rõ vật chính. Mặt đường hơi bóng nhưng không thấy hạt mưa. Xe buýt chiếm phần lớn khung hình, một người đi trước xe, thấy toàn thân; nền là dãy nhà cao và chậu hoa bên phải. Điểm không thật: bánh xe như lơ lửng, bánh phải chờm lên vỉa hè. Không thấy rõ xe con phía trước, mật độ thấp hơn S-01.
- Nhận xét nhãn: Người (vis 1,00) box sát. Box xe buýt (vis 0,99) bao cả gương nên rộng hơn thân xe. Car #4 chỉ 77×5 px, 55 pixel, vis 0,01, không nhận ra là xe nên lọc. Vật màu đỏ sau chậu hoa trông giống quầy hàng hơn là xe, không thấy thiếu nhãn rõ ràng.
- Cần cải thiện kịch bản: Tăng mưa 42 → 70; đặt xe buýt để bốn bánh nằm trên lòng đường; thêm xe con phía trước và frame có người ló ra từ đầu hoặc đuôi xe.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Tối, đường cong có vạch đứt, nhà mái đỏ và tường bên cạnh. Đường sẫm, ít phản chiếu, không thấy mưa. Người đi trước nửa đầu xe, có bóng đổ rõ nên đứng chân thật hơn nhiều ảnh khác. Không có xe con hay người khác.
- Nhận xét nhãn: Người 44×138 vis 1,00 sát. Xe buýt vis 0,98, box chứa gương phải. Không thấy thiếu nhãn.
- Cần cải thiện kịch bản: Nền đường cong là biến thể tốt; thêm một xe đi tới từ khúc cua có bật đèn pha và tăng mật độ mặt đường ướt.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Tối, nhà gạch đỏ bên phải, cây bên trái, có ánh đỏ phản chiếu trên đường ướt. Người đi trước xe buýt. Một xe con xanh đậm bên trái thấy gần đủ; một xe khác chỉ lộ chút dưới gầm xe buýt. Gần S-01 hơn nhờ có xe khác, nhưng vẫn không thấy mưa rơi.
- Nhận xét nhãn: Car #12 (207×71, vis 0,94) mask sát, giữ; box chạm mép trái ảnh. Car #7 (82×18, vis 0,18) chỉ là dải nhỏ dưới gầm, nên lọc. Người và xe buýt box sát.
- Cần cải thiện kịch bản: Đưa xe thứ hai ra khỏi bóng xe buýt để thấy ít nhất một nửa; thêm người đi bộ khác trên vỉa hè trái.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Trong hầm hoặc gầm cầu, sáng mạnh từ tường gạch trắng, cột lớn bên trái, đường ướt phản chiếu rõ. Người đi trước đuôi xe buýt, thấy đủ thân. Cảnh ướt nhưng ở dưới mái che, không thể thấy mưa; ánh sáng không giống chập tối ngoài trời.
- Nhận xét nhãn: Người 49×138 vis 1,00 box sát dù nền sau tối. Car #2 (38×9, vis 0,03) không nhìn ra được, lọc. Xe buýt vis 0,99 hợp lý.
- Cần cải thiện kịch bản: Giữ vài frame hầm làm ca ánh sáng khác nhưng giới hạn tỷ lệ; giảm độ chói tường; đa số frame nên ở ngoài trời để mưa thể hiện được.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Tối vừa, tòa nhà trắng có cục nóng điều hòa bên phải, mặt đường ướt bên trái. Qua kính xe buýt thấy nhà phía sau. Người băng qua trước nửa đầu xe. Không có xe con hay người khác.
- Nhận xét nhãn: Người 43×133 vis 1,00 sát. Xe buýt vis 0,99; mask gồm cả vùng kính trong suốt, nhất quán với việc box bao toàn xe. Không thấy thiếu nhãn.
- Cần cải thiện kịch bản: Nền nhiều chi tiết sáng là ca tốt; thêm người đi trên vỉa hè phải và một người khuất sau đầu xe.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Khu dân cư tối, đường cong, cỏ và cây hai bên. Người đi ngay trước bánh sau, đầu và thân tối chồng lên mảng đen của xe nên tương phản thấp. Bánh phải sát mép cỏ. Mưa không rõ, không có xe hay người khác.
- Nhận xét nhãn: Người 45×129 vis 1,00; mask giúp tách được phần đầu mà mắt thường khó thấy, box sát. Xe buýt vis 0,98. Giữ cả hai làm ca khó.
- Cần cải thiện kịch bản: Thêm đèn xe ego hoặc đèn đường để có hai mức sáng của cùng cảnh; đặt xe buýt không lấn cỏ; thêm xe đỗ ven đường.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Chập tối, đường rộng, tường gạch và cây lá vàng bên phải. Mặt đường bóng nhẹ, loang theo ô vuông trông giả. Dưới gầm giữa hai bánh có mảng đen hình bán nguyệt như bị rời. Người đi trước nửa đầu xe.
- Nhận xét nhãn: Người 38×115 vis 1,00 sát. Xe buýt vis 0,99 box hợp lý. Không thấy thiếu nhãn.
- Cần cải thiện kịch bản: Sửa vật liệu mặt đường để vũng nước không thành ô; kiểm tra mô hình bánh và bóng gầm; thêm xe chạy ở làn trái đang trống.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt ở rất gần, choán gần hết khung (box 680×302), nền là chung cư và cửa cuốn. Người đi trước bánh sau, đầu chồng lên logo nhưng vẫn tách được. Không thấy mưa, không có xe khác.
- Nhận xét nhãn: Người 52×146 vis 1,00 sát. Xe buýt vis 0,98, mép trái và gương phải đều nằm trong box. Giữ cả hai.
- Cần cải thiện kịch bản: Kiểm tra khoảng cách đặt xe so với yêu cầu 10–12 m vì xe trông gần hơn nhiều ảnh khác; lấy dải 8–15 m có chủ đích và thêm người nền.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Tối, đèn đôi chói phía trên, vệt sáng gắt trên tường đá phải. Bánh sau trông lơ lửng. Người đi trước xe. Có một xe con lộ một phần ở đuôi trái xe buýt, đúng kiểu bị che.
- Nhận xét nhãn: Car #17 (23×29, vis 0,27) vừa trên ngưỡng 20 px, thấy đèn pha nên giữ và coi là ca che khuất. Car #2 (80×6, vis 0,03) lọc. Người 36×113 vis 1,00 sát.
- Cần cải thiện kịch bản: Cho xe phía sau ló nhiều hơn ở vài frame (vis 0,3–0,7); giảm cường độ đèn hắt tường; sửa tiếp đất bánh xe.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Tối, tường có đèn hắt, cột đèn bên trái, một xe con đỏ bên phải bị cắt ở mép ảnh. Người băng qua trước xe buýt, dưới chân có khe sáng nên như đứng hơi cao. Đường không thể hiện mưa rõ.
- Nhận xét nhãn: Car #14 (181×59, vis 0,97) mask sát, giữ và nên đánh dấu truncated vì chạm mép phải. Người 48×140 và xe buýt box sát.
- Cần cải thiện kịch bản: Giữ làm ca có xe nền; thêm frame xe đỏ tiến vào sâu hơn trong khung; tăng mưa 42 → 70.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Tối, tường đá bên phải. Xe buýt đè lên đảo hoặc vỉa hè trái, dưới bánh sau có khối đen bất thường. Người ở ngay trước bánh trước, gần đầu xe. Không có xe hoặc người khác.
- Nhận xét nhãn: Người 38×122 vis 1,00 sát, chân tối vẫn nằm trong box. Xe buýt vis 0,98, mask chừa đúng phần người. Không thấy thiếu nhãn.
- Cần cải thiện kịch bản: Dời xe buýt khỏi vỉa hè; thêm vài frame người vừa ló ra từ đầu xe vì đây là vị trí hợp với ca đó.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Chập tối, nhà đá, hàng rào cây, ghế và thùng rác bên phải. Có hai người: người chính đi trước bánh trước, một phụ nữ áo xanh đứng trên vỉa hè. Là một trong số ít ảnh đa dạng người; người thứ hai không khuất sau xe buýt. Mưa không rõ.
- Nhận xét nhãn: Person #3 (48×145) và #7 (53×187) đều vis 1,00, box sát. Xe buýt vis 0,98, gương gần chạm người #7 nhưng không gây nhầm. Giữ cả ba.
- Cần cải thiện kịch bản: Cho người thứ hai di chuyển ra sau đầu xe buýt để tạo ca che khuất; đa dạng thêm trẻ em, người cầm ô.

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Tối, đường rộng ướt loang, tường gạch và kết cấu cầu phía xa. Xe buýt đứng chéo nhẹ, khá gần. Người đi trước đuôi xe. Không thấy mưa rơi, không có xe con.
- Nhận xét nhãn: Người 53×148 vis 1,00 sát. Xe buýt vis 0,98 box khớp. Không thấy thiếu nhãn.
- Cần cải thiện kịch bản: Thêm xe đi ở làn đối diện bật đèn để có chói trên mặt đường ướt; đổi trang phục người đi bộ.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Sáng khá tốt, cây xanh và hàng rào trắng bên phải, mũi tên rẽ trên đường. Xe buýt rất lớn trong khung, bánh sau chờm mép vỉa hè. Người đi trước nửa đầu xe, rõ nhất trong nhóm cảnh ngoài trời. Không có xe hay người khác.
- Nhận xét nhãn: Người 52×163 vis 1,00 sát. Xe buýt (726×292, vis 0,99) box đủ, mép phải gồm gương. Giữ cả hai.
- Cần cải thiện kịch bản: Ảnh quá dễ; giảm ánh sáng hoặc tăng sương 12 → 30 và lùi xe buýt ra khoảng 12–15 m để có ca khó hơn.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư tối có đèn giao thông đỏ, nhà sáng đèn hai bên, đường ướt phản chiếu. Người đi gần vạch ngang trước xe buýt, nhỏ và hẹp hơn các ảnh khác. Bối cảnh khá đúng chập tối, nhưng vắng xe.
- Nhận xét nhãn: Người 27×126 vis 1,00 box sát theo dáng nghiêng. Xe buýt vis 0,99. Đèn giao thông không thuộc ba lớp nên không gán.
- Cần cải thiện kịch bản: Giữ bối cảnh; thêm xe chờ đèn đỏ ở nhánh ngang và nhiều người qua đường cùng lúc.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới cầu vượt có dầm vàng, cột trụ bên phải, nhà gạch. Bánh sau xe buýt lơ lửng, không chạm đường; cột nằm sát đầu xe. Người đi trước bánh trước. Mưa không rõ.
- Nhận xét nhãn: Người 41×128 vis 1,00 sát. Xe buýt vis 0,99. Không thấy thiếu nhãn.
- Cần cải thiện kịch bản: Sửa độ cao spawn và bật vật lý để bánh tiếp đất; kiểm tra xe không chạm cột trụ.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Chập tối, nền cầu và đèn đỏ. Một xe con xanh bật đèn pha ló bên trái, bị xe buýt che một phần. Người đi trước đuôi xe. Đây là ảnh gần S-01 vì có xe khác, dù mưa vẫn không rõ.
- Nhận xét nhãn: Car #4 (129×77, vis 0,58) giữ, ca che khuất tốt. Car #2 chỉ 6×2 px, 9 pixel, vis 0,001, phải lọc. Người 54×154 và xe buýt box sát.
- Cần cải thiện kịch bản: Tạo thêm các mức che của xe con (vis khoảng 0,3, 0,6, 0,9) và thêm người nền.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm, mảng tường hoặc cột tối bên trái che đuôi xe buýt, đèn huỳnh quang bên phải. Bánh trước trông lơ lửng. Người đi trước đầu xe, thấy rõ trên nền sáng hơn. Không thể hiện mưa.
- Nhận xét nhãn: Xe buýt vis 0,86, mask cắt đúng theo mép cột, giữ. Người 44×137 vis 1,00 sát.
- Cần cải thiện kịch bản: Giữ làm ca che khuất tĩnh; thêm frame người vừa bước ra từ sau cột; sửa tiếp đất bánh trước.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Ảnh sáng nhất lô, dầm cầu vàng, ghế và bụi cây trái, cửa kính phải. Mặt đường có phản chiếu nhưng cảm giác khô sáng hơn là đêm mưa. Người đi trước giữa xe, rất rõ. Lệch S-01 về ánh sáng và mưa.
- Nhận xét nhãn: Người 49×153 vis 1,00 sát. Xe buýt vis 0,98 box khớp. Không thấy thiếu nhãn.
- Cần cải thiện kịch bản: Hạ phơi sáng hoặc tắt bớt đèn cảnh, tăng mưa; nếu giữ thì coi là ca dễ và không nhân thêm.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Hầm tối, một cột lớn chắn giữa khung, che mất đoạn giữa xe buýt và trông như xuyên vào thân xe. Người đi trước chân cột, tối trên nền tối nên gần như chìm. Bánh trước lơ lửng. Không có xe khác, không có mưa.
- Nhận xét nhãn: Xe buýt vis 0,66, box vẫn trải qua phần bị cột chia đôi, mask tách hai mảnh đúng. Person #3 vis 1,00 (53×150) đúng về hình học nhưng mắt thường rất khó thấy; nên giữ và gắn cờ ca ánh sáng yếu, vì visibility không phản ánh độ tương phản.
- Cần cải thiện kịch bản: Thêm đèn yếu gần cột để có vài mức tương phản; đặt lại xe buýt không chồng cột; thêm frame người ló nửa thân khỏi cột.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Rất tối, có vạch người đi bộ, cây và nhà đỏ xa. Người đi ở mép vạch trước xe buýt, tương phản thấp. Xe con đỏ ló sau đầu xe có đèn pha. Không khí đêm hợp S-01 hơn, nhưng vẫn không thấy hạt mưa.
- Nhận xét nhãn: Car #6 (57×36, vis 0,46) giữ. Car #2 chỉ 3×3 px, 7 pixel, vis 0,002, lọc. Người 33×117 vis 1,00 box sát. Xe buýt vis 0,99.
- Cần cải thiện kịch bản: Giữ làm ca đêm có vạch qua đường; thêm mưa dày và đèn pha xe ego, tạo cặp sáng và tối để so sánh.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới cầu vượt sáng đèn vàng, đường dài hút về bên trái, mặt đường bóng và loang ô. Bánh xe trông lơ lửng. Người đi trước giữa xe. Một xe rất xa chỉ là chấm nhỏ.
- Nhận xét nhãn: Car #4 vis 1,00 nhưng chỉ 9×4 px, 27 pixel, nên lọc vì quá nhỏ; đây là ví dụ cần lọc theo cả kích thước chứ không chỉ visibility. Người 48×146 và xe buýt box sát.
- Cần cải thiện kịch bản: Đưa xe nền lại gần để rộng ít nhất vài chục pixel; sửa bóng gầm và vật liệu đường.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Ảnh tối nhất lô, tường đen che đuôi xe buýt và chiếm phần trái. Người đứng trước bánh sau sát tường, gần như chỉ còn bóng, có đốm sáng dưới chân. Mặt đường ướt phản chiếu. Không có xe hay người khác.
- Nhận xét nhãn: Xe buýt vis 0,80, mask cắt đúng theo mép tường. Person #3 (29×131) vis 1,00 nhưng rất khó nhận bằng mắt; giữ làm ca khó có gắn cờ, không để chiếm tỷ lệ lớn khi huấn luyện.
- Cần cải thiện kịch bản: Tăng nhẹ đèn đường hoặc bật đèn pha để người còn đường viền; thêm các frame người ra khỏi vùng tối dần.

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Chập tối, chung cư phía sau, đường rộng ướt. Hai người: người chính ở trước đầu xe, người áo kẻ trên vỉa hè phải. Bánh sau và bánh trước trông không tiếp đất. Không ai khuất sau xe buýt, không có xe con.
- Nhận xét nhãn: Person #3 (53×152) sát. Person #29 (40×92, vis 1,00) nhỏ hơn và gần mép phải nhưng rõ, giữ. Xe buýt vis 0,98.
- Cần cải thiện kịch bản: Cho người thứ hai đứng sau đầu xe, ló một phần; sửa độ cao bánh; thêm xe ở làn trái.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Tối, mờ nhẹ như sương, đèn giao thông vàng bên trái, cột trắng phải. Người đi trước bánh sau, hơi nhòe và chìm vào thân xe. Đây là ảnh thể hiện thời tiết rõ hơn một chút nhưng vẫn không thấy mưa rơi.
- Nhận xét nhãn: Người 40×131 vis 1,00 sát. Xe buýt vis 0,98 box khớp. Không thấy thiếu nhãn.
- Cần cải thiện kịch bản: Giữ làm ca mờ; tạo chuỗi sương 12, 30, 50 với cùng vị trí để đo ảnh hưởng; thêm xe nền.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Tối, đường hẹp giữa tường đá và vỉa hè, vệt sáng gắt bên phải. Người đi trước đầu xe. Dưới gầm phía đuôi lộ chút bánh và ánh đỏ của xe khác. Mưa không rõ.
- Nhận xét nhãn: Car #2 (81×11, vis 0,09) chỉ lộ phần dưới gầm, nên lọc. Người 38×117 vis 1,00 sát. Xe buýt vis 0,98.
- Cần cải thiện kịch bản: Cho xe phía sau ló qua đuôi xe buýt để thành ca che khuất dùng được; giảm đèn gắt; thêm người khuất sau xe.

## Tổng kết cả lô

- 3 vấn đề lặp lại nhiều nhất: (1) Mưa 42 hầu như không thể hiện: không thấy hạt mưa, chỉ có mặt đường bóng ở một số ảnh; vài cảnh nằm trong hầm hoặc rất sáng. (2) Thiếu đa dạng: cùng một mẫu và màu xe buýt, cùng tư thế ngang đường; người đi bộ chính cùng ngoại hình; chỉ ảnh 16 và 28 có người thứ hai; chỉ ảnh 04, 07, 13, 14, 21, 25 có xe con đủ lớn và thấy được, thấp xa mức tối đa 40 xe, 20 người. (3) Lỗi dựng cảnh: bánh xe lơ lửng hoặc chờm vỉa hè (ví dụ 05, 20, 28), xe chồng lên cây hoặc cột (02, 24).
- Tình huống còn thiếu: Người khuất sau xe buýt rồi ló ra một phần; trẻ em; người cầm ô hoặc mặc áo mưa; nhiều người qua đường cùng lúc; xe máy và người đi xe hai bánh; xe con phía trước rõ ràng; mưa to, chói đèn pha; khoảng cách và góc đặt xe buýt đa dạng.
- Đề xuất kịch bản cho lần chạy sau: Giữ seed 1729 làm đối chứng và chạy thêm 3–5 seed. Mưa 42 → 70, có đọng nước; thử sương 12, 30, 50. Mỗi seed đổi mẫu và màu xe buýt, khoảng cách 8–15 m, góc ±20°. Tối thiểu 3 người đi bộ khác ngoại hình trong tầm nhìn, ít nhất 30% frame có người bị che (vis 0,2–0,7), có 2–4 xe trong khung. Kiểm tra va chạm và tiếp đất khi spawn, giới hạn tỷ lệ cảnh hầm khoảng 10%. Hậu xử lý: lọc box có cạnh nhỏ hơn 20 px hoặc xe có vis dưới 0,2, và gắn cờ riêng cho ảnh quá tối.
