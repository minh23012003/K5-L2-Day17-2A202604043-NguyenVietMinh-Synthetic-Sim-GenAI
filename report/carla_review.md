# Report review lô ảnh CARLA

Kịch bản của lô: xem [SCENARIO.md](../SCENARIO.md). Mỗi ảnh điền 3 dòng; ảnh thứ hai vẽ [nhãn mô phỏng](../labels_carla/README.md). Cuối file viết tổng kết cho cả lô.

## 01. 0043cbf5.png

![0043cbf5.png](../data/class_pack/road/qc/rgb/0043cbf5.png)

![nhãn 0043cbf5.png](../labels_carla/overlay/0043cbf5.png)

- Hiện trạng: Chập tối trời xám đen; mặt đường chỉ hơi ẩm; không thấy vệt mưa. Xe buýt nằm ngang đường khoảng 10 m; người chính đi ngang ngay trước giữa thân xe; nhìn thấy trọn người. Đường vắng hoàn toàn; không có xe con phía trước như S-01 yêu cầu. Người được chiếu sáng đều như ban ngày nên trông tách khỏi nền. Đúng bố cục S-01 nhưng sai phần mưa và mật độ.
- Nhận xét nhãn: Box bus sát thân và có gồm gương chiếu hậu; box person sát từ đầu tới chân. 11 xe và 3 người còn lại có bbox null (bị che hoàn toàn) nên đúng là không có box. Không thấy vật nào lộ ra mà thiếu nhãn. Giữ cả hai nhãn.
- Cần cải thiện kịch bản: Bật mưa thật (precipitation 42 phải thấy vệt mưa: tăng lên 70-80 hoặc bật hạt mưa trên ống kính); spawn xe con phía trước cách 15-20 m để đúng kịch bản.

## 02. 097fbf54.png

![097fbf54.png](../data/class_pack/road/qc/rgb/097fbf54.png)

![nhãn 097fbf54.png](../labels_carla/overlay/097fbf54.png)

- Hiện trạng: Đêm; đèn đường sáng phía trên; mặt đường có phản chiếu ướt rõ hơn ảnh 01. Cành cây phía trước che góc trên trái xe buýt. Người chính đứng ở phía sau xe gần bánh sau bên phải. Dưới gầm xe gần bánh trước có một khối tối trông như chân người phía sau xe buýt. Tường đá bên phải; không có xe khác.
- Nhận xét nhãn: Box bus (vis 0.94) gồm cả vùng cành cây che; mask đã trừ phần cây nên vẫn đúng. Box person sát. Khối tối dưới gầm xe không có box vì người phía sau bị tính là null; nếu đó là chân người thì đây là ca thiếu nhãn do visibility tính sai. 29 xe và 10 người null.
- Cần cải thiện kịch bản: Giữ ảnh làm ca bị che một phần bởi cây. Kiểm tra lại ngưỡng visibility cho người sau xe buýt: phần chân lộ dưới gầm nên được box riêng với visibility thấp thay vì null.

## 03. 1351ff43.png

![1351ff43.png](../data/class_pack/road/qc/rgb/1351ff43.png)

![nhãn 1351ff43.png](../labels_carla/overlay/1351ff43.png)

- Hiện trạng: Ngã tư có đèn đường và đèn tín hiệu; nhà cao tầng phía sau; mặt đường khô; không thấy mưa. Người chính đứng giữa phía trước xe buýt hướng sang trái. Không có xe con nào lộ ra dù kịch bản cho tối đa 40 xe. Bầu trời và ánh sáng giống hệt ảnh 01.
- Nhận xét nhãn: Box bus và person đều sát; person vis 1.00. 5 xe null. Không có vật lộ ra mà thiếu nhãn. Giữ.
- Cần cải thiện kịch bản: Ở ngã tư nên để xe chạy qua ngã tư (bật traffic manager với mật độ cao hơn) để có xe con và che khuất từ hai phía; tăng mưa để đường ướt thật.

## 04. 1ec8b76a.png

![1ec8b76a.png](../data/class_pack/road/qc/rgb/1ec8b76a.png)

![nhãn 1ec8b76a.png](../labels_carla/overlay/1ec8b76a.png)

- Hiện trạng: Đêm; thân cây to ở tiền cảnh bên trái che đầu xe buýt; người chính đứng ngay cạnh thân cây và phía trước xe. Bên phải có một xe con màu xanh đang ở xa trên làn đối diện. Tường có đèn hắt sáng bên phải. Mặt đường hơi ướt; không có mưa rơi.
- Nhận xét nhãn: Box bus (vis 0.93) sát; mask đã trừ phần thân cây. Box person sát nhưng chữ nhãn bị đè lên thân xe khó đọc trên overlay. Car #16 vis 1.00 box sát. 23 xe và 11 người null.
- Cần cải thiện kịch bản: Ảnh tốt cho ca có vật che tiền cảnh; nên thêm frame người bước ra từ sau thân cây (che 50%) để có ca người bị che một phần; vẫn cần tăng mưa.

## 05. 2b359456.png

![2b359456.png](../data/class_pack/road/qc/rgb/2b359456.png)

![nhãn 2b359456.png](../labels_carla/overlay/2b359456.png)

- Hiện trạng: Xe buýt đỗ rất gần (dưới 10 m; chiếm gần hết khung bên trái); người chính đi ngang giữa khung ngay trước xe. Phía phải là phố đi bộ lát gạch có chậu hoa và nhà cao tầng. Mặt đường có ánh ướt nhẹ; không có vệt mưa; ánh sáng phẳng.
- Nhận xét nhãn: Box bus và person sát. Car #4 chỉ là một vệt mảnh 77x5 px dưới gầm xe (vis 0.012) nên lọc bỏ vì không học được gì. 1 xe và 7 người null. Giữ bus và person.
- Cần cải thiện kịch bản: Tăng khoảng cách xe buýt về đúng 10-12 m; đặt ngưỡng lọc tự động box có chiều cao dưới 20 px hoặc visibility dưới 0.1.

## 06. 316d1bd3.png

![316d1bd3.png](../data/class_pack/road/qc/rgb/316d1bd3.png)

![nhãn 316d1bd3.png](../labels_carla/overlay/316d1bd3.png)

- Hiện trạng: Khu dân cư nhà trắng mái đỏ; đèn đường bên trái; trời tối. Người chính đi ngang trước cửa sau xe buýt. Không có xe khác. Mặt đường tối; gần như khô; không thấy mưa.
- Nhận xét nhãn: Box bus (vis 0.98) và person sát. 8 xe và 2 người null. Không có vật lộ ra thiếu nhãn. Giữ.
- Cần cải thiện kịch bản: Đổi trang phục và dáng người (hiện mọi ảnh gần như cùng một kiểu người đi bộ); thêm người cầm ô hoặc mặc áo mưa cho hợp đêm mưa.

## 07. 3c3a5540.png

![3c3a5540.png](../data/class_pack/road/qc/rgb/3c3a5540.png)

![nhãn 3c3a5540.png](../labels_carla/overlay/3c3a5540.png)

- Hiện trạng: Đêm; nhà gạch đỏ bên phải; đèn tín hiệu bên trái. Có một xe Tesla đỗ bên trái mép đường và một xe khác khuất sau xe buýt (thấy qua gầm và đèn hậu đỏ phản chiếu xuống đường). Người chính trước xe buýt bên phải. Đường hơi ướt.
- Nhận xét nhãn: Car #12 (vis 0.94) box sát. Car #7 chỉ lộ 82x18 px qua gầm xe (vis 0.18): nên giữ nhưng đánh dấu occluded hoặc lọc nếu huấn luyện ưu tiên box sạch. Bus và person sát. 8 xe và 2 người null.
- Cần cải thiện kịch bản: Ảnh gần với S-01 nhất về mật độ; nên giữ cấu hình này và thêm xe chạy ngang phía sau xe buýt để có ca xe bị che.

## 08. 40394169.png

![40394169.png](../data/class_pack/road/qc/rgb/40394169.png)

![nhãn 40394169.png](../labels_carla/overlay/40394169.png)

- Hiện trạng: Cảnh trong hầm hoặc gầm cầu: trần bê tông; đèn huỳnh quang sáng trắng; tường gạch men bên phải; cột lớn bên trái. Mặt đường có vũng nước phản chiếu rõ. Người chính ở phía trước đầu xe bên trái. Ánh sáng trong hầm không còn là chập tối mưa nên lệch kịch bản S-01.
- Nhận xét nhãn: Box bus và person sát. Car #2 chỉ lộ 38x9 px dưới gầm xe (vis 0.03) nên lọc. 13 xe và 5 người null. Có ánh đèn hậu đỏ bên trái nhưng không thấy xe nên không thiếu nhãn.
- Cần cải thiện kịch bản: Loại các điểm spawn trong hầm khỏi lô mưa (mưa không rơi trong hầm) hoặc tách thành kịch bản riêng; chọn spawn point ngoài trời.

## 09. 4cdef839.png

![4cdef839.png](../data/class_pack/road/qc/rgb/4cdef839.png)

![nhãn 4cdef839.png](../labels_carla/overlay/4cdef839.png)

- Hiện trạng: Phố có nhà trắng gắn máy lạnh; cột điện; trời tối. Người chính trước xe buýt phía bên phải gần bánh sau. Không có xe khác. Mặt đường khô; không có mưa.
- Nhận xét nhãn: Box bus (vis 0.99) và person sát. 2 xe và 4 người null. Không thiếu nhãn. Giữ.
- Cần cải thiện kịch bản: Thêm xe đỗ dọc lề đường để cảnh đông hơn; bật mưa để có phản chiếu trên mặt đường.

## 10. 506e3c94.png

![506e3c94.png](../data/class_pack/road/qc/rgb/506e3c94.png)

![nhãn 506e3c94.png](../labels_carla/overlay/506e3c94.png)

- Hiện trạng: Đường cong khu ngoại ô có cỏ; cây; nhà gỗ. Xe buýt đứng trên đoạn cong nên hơi chéo so với làn. Người chính đi ngang trước nửa trái xe buýt. Không có xe khác; đường hơi ẩm.
- Nhận xét nhãn: Box bus (vis 0.98) và person sát; chữ nhãn person đè lên chữ CARLA khó đọc trên overlay. 1 xe và 2 người null. Giữ.
- Cần cải thiện kịch bản: Đoạn đường cong làm xe buýt không còn ngang đường như S-01 yêu cầu; nếu muốn đúng kịch bản thì chọn đoạn thẳng; nếu giữ thì ghi là biến thể đường cong.

## 11. 5b7d2bfe.png

![5b7d2bfe.png](../data/class_pack/road/qc/rgb/5b7d2bfe.png)

![nhãn 5b7d2bfe.png](../labels_carla/overlay/5b7d2bfe.png)

- Hiện trạng: Đèn đường bên trái; tường gạch và cây lá vàng bên phải; trời tối. Người chính trước xe bên phải. Không có xe khác. Mặt đường có ánh ướt nhẹ; không có mưa rơi.
- Nhận xét nhãn: Box bus (vis 0.99) và person sát. Chỉ 1 xe null. Không thiếu nhãn. Giữ.
- Cần cải thiện kịch bản: Ảnh rất giống 03 và 09 về bố cục; nên đổi vị trí người (lúc mới bước ra; lúc giữa đường) để tăng đa dạng.

## 12. 6274601d.png

![6274601d.png](../data/class_pack/road/qc/rgb/6274601d.png)

![nhãn 6274601d.png](../labels_carla/overlay/6274601d.png)

- Hiện trạng: Xe buýt đỗ rất gần; chiếm gần hết chiều ngang ảnh; chung cư nhiều tầng bên phải. Người chính trước bánh sau bên trái. Ảnh hơi mờ đục như có sương. Không có xe khác.
- Nhận xét nhãn: Box bus (vis 0.98) sát gồm gương; box person sát. 20 xe và 13 người null. Không thiếu nhãn.
- Cần cải thiện kịch bản: Xe buýt quá gần so với 10-12 m; nên khóa khoảng cách spawn. Sương 12 làm ảnh đục nhưng không thấy mưa: tăng mưa và giảm sương cho đúng tỷ lệ.

## 13. 659549ba.png

![659549ba.png](../data/class_pack/road/qc/rgb/659549ba.png)

![nhãn 659549ba.png](../labels_carla/overlay/659549ba.png)

- Hiện trạng: Đêm; tường đá bên phải bị đèn pha xe ego hắt sáng thành mảng trắng; đèn đường bên trái. Mặt đường ướt phản chiếu tốt. Có một xe nhỏ ở xa bên trái phía sau xe buýt. Người chính trước xe bên phải.
- Nhận xét nhãn: Car #17 nhỏ (vis 0.27) vẫn thấy rõ nên giữ với occluded. Car #2 chỉ là vệt 80x6 px dưới gầm (vis 0.028) nên lọc. Bus và person sát. 13 xe và 11 người null.
- Cần cải thiện kịch bản: Cùng vị trí với 02; 15; 30 (tường đá): nền cảnh lặp lại; nên đổi seed hoặc spawn point để có bối cảnh khác.

## 14. 6b3f55f3.png

![6b3f55f3.png](../data/class_pack/road/qc/rgb/6b3f55f3.png)

![nhãn 6b3f55f3.png](../labels_carla/overlay/6b3f55f3.png)

- Hiện trạng: Đêm; tường có đèn hắt bên phải (cùng vị trí 04); cột đèn bên trái. Một xe con màu xanh đang chạy ở làn phải. Người chính trước xe buýt bên trái. Đường hơi ướt.
- Nhận xét nhãn: Car #14 (vis 0.97) box sát. Bus và person sát. 19 xe và 10 người null. Giữ.
- Cần cải thiện kịch bản: Nền lặp với ảnh 04; nên đặt xe con ở phía trước xe ego như S-01 thay vì bên cạnh.

## 15. 72f550e0.png

![72f550e0.png](../data/class_pack/road/qc/rgb/72f550e0.png)

![nhãn 72f550e0.png](../labels_carla/overlay/72f550e0.png)

- Hiện trạng: Đêm; tường đá bên phải (vị trí giống 02 và 13). Người chính ở mép phải ngay trước đầu xe buýt. Dưới gầm xe gần bánh trước có khối tối như chân người phía sau. Không có xe khác; mặt đường ướt.
- Nhận xét nhãn: Box bus (vis 0.98) và person sát. Khối tối dưới gầm không có box; có thể là người bị che nhưng visibility bị tính null. 30 xe và 11 người null.
- Cần cải thiện kịch bản: Giữ làm ca người sắp bước ra khỏi đầu xe; thêm frame người đã ra khỏi đầu xe một nửa để có ca nguy hiểm thật sự.

## 16. 8a6f0943.png

![8a6f0943.png](../data/class_pack/road/qc/rgb/8a6f0943.png)

![nhãn 8a6f0943.png](../labels_carla/overlay/8a6f0943.png)

- Hiện trạng: Đêm; công viên có ghế và thùng rác bên phải; nhà gạch bên trái. Có 2 người: người chính trước xe buýt và một phụ nữ đứng trên vỉa hè bên phải. Đường hơi ướt. Góc dưới trái có vệt mờ như giọt nước trên ống kính.
- Nhận xét nhãn: Box bus và cả hai person đều sát (vis 1.00). 2 xe và 2 người null. Không thiếu nhãn. Giữ.
- Cần cải thiện kịch bản: Ảnh đa dạng hơn phần lớn lô vì có người thứ hai; nên tăng số người trên vỉa hè (hiện kịch bản cho 20 nhưng hầu như không thấy).

## 17. 8ebd5b5d.png

![8ebd5b5d.png](../data/class_pack/road/qc/rgb/8ebd5b5d.png)

![nhãn 8ebd5b5d.png](../labels_carla/overlay/8ebd5b5d.png)

- Hiện trạng: Xe buýt gần và hơi chéo; tường gạch bên phải; trời rất tối. Người chính ở bên trái trước bánh trước. Không có xe khác; mặt đường có ánh ướt nhẹ.
- Nhận xét nhãn: Box bus (vis 0.98) và person sát; chữ nhãn person bị đè khó đọc. Chỉ 1 xe null. Giữ.
- Cần cải thiện kịch bản: Thêm xe ngược chiều có đèn pha để có lóa đèn trong đêm mưa.

## 18. 96ed17c4.png

![96ed17c4.png](../data/class_pack/road/qc/rgb/96ed17c4.png)

![nhãn 96ed17c4.png](../labels_carla/overlay/96ed17c4.png)

- Hiện trạng: Đêm; hàng rào gỗ và cây bên phải; mũi tên rẽ trên mặt đường. Người chính đi ngang giữa đường trước xe buýt. Không có xe khác. Mặt đường hơi ướt; không có mưa rơi.
- Nhận xét nhãn: Box bus (vis 0.99) và person sát. 15 xe và 12 người null. Không thiếu nhãn. Giữ.
- Cần cải thiện kịch bản: Bố cục lặp lại (người giữa; xe buýt ngang); nên đổi hướng đi của người và thêm người chạy.

## 19. 9aa52ae6.png

![9aa52ae6.png](../data/class_pack/road/qc/rgb/9aa52ae6.png)

![nhãn 9aa52ae6.png](../labels_carla/overlay/9aa52ae6.png)

- Hiện trạng: Ngã tư có đèn đỏ; nhà gạch hai bên; trời tối. Xe buýt đứng sau vạch dừng; người chính giữa khung trước xe. Mặt đường có vài mảng ướt. Không có xe khác dù đang ở ngã tư.
- Nhận xét nhãn: Box bus (vis 0.99) sát; box person hẹp vì người đứng nghiêng nhưng vẫn sát. 4 xe null. Giữ.
- Cần cải thiện kịch bản: Ở ngã tư nên có xe dừng chờ đèn đỏ; tăng số xe trong traffic manager.

## 20. a126bc19.png

![a126bc19.png](../data/class_pack/road/qc/rgb/a126bc19.png)

![nhãn a126bc19.png](../labels_carla/overlay/a126bc19.png)

- Hiện trạng: Dưới cầu cạn hoặc đường ray trên cao (dầm thép phía trên); nhà gạch bên phải; ánh sáng vàng mạnh. Người chính trước bánh trước bên phải. Không có xe khác. Không thấy mưa.
- Nhận xét nhãn: Box bus và person sát; chữ nhãn bus bị cắt ở mép trên overlay. 9 xe và 5 người null. Giữ.
- Cần cải thiện kịch bản: Cùng bối cảnh cầu cạn với 21; 23; 26: nên giới hạn số frame mỗi vị trí để tránh nền lặp.

## 21. a3cc7d29.png

![a3cc7d29.png](../data/class_pack/road/qc/rgb/a3cc7d29.png)

![nhãn a3cc7d29.png](../labels_carla/overlay/a3cc7d29.png)

- Hiện trạng: Dưới cầu cạn; đèn đỏ bên phải; nhà bên trái. Có một xe con bên trái bị đầu xe buýt che một phần. Người chính trước bánh trước bên trái. Mặt đường hơi ướt.
- Nhận xét nhãn: Car #4 (vis 0.58) box sát; giữ với occluded. Car #2 chỉ 6x2 px gần chân người (vis 0.001) là nhiễu nên lọc. Bus và person sát. 1 xe null.
- Cần cải thiện kịch bản: Ca xe bị xe buýt che rất có ích; nên thêm frame xe đó ló ra nhiều hơn để có dãy visibility 0.3-0.8.

## 22. aa16401a.png

![aa16401a.png](../data/class_pack/road/qc/rgb/aa16401a.png)

![nhãn aa16401a.png](../labels_carla/overlay/aa16401a.png)

- Hiện trạng: Trong hầm: cột bê tông lớn bên trái che đuôi xe buýt; đèn huỳnh quang; tường gạch men. Người chính trước đầu xe bên phải. Rất tối bên trái. Không có mưa vì ở trong hầm nên lệch S-01.
- Nhận xét nhãn: Box bus (vis 0.86) gồm cả phần bị cột che; mask đúng. Person sát. 14 xe và 5 người null. Giữ làm ca bị che.
- Cần cải thiện kịch bản: Tách các frame trong hầm ra khỏi lô đêm mưa; nếu giữ thì đặt tên kịch bản riêng.

## 23. b5167bd2.png

![b5167bd2.png](../data/class_pack/road/qc/rgb/b5167bd2.png)

![nhãn b5167bd2.png](../labels_carla/overlay/b5167bd2.png)

- Hiện trạng: Dưới cầu cạn; ghế đá và bụi cây bên trái; cửa hàng kính bên phải. Ánh sáng sáng đều gần như ban ngày. Người chính đi giữa trước xe buýt. Không có xe khác; mặt đường có phản chiếu.
- Nhận xét nhãn: Box bus (vis 0.98) và person sát. 1 xe null. Giữ.
- Cần cải thiện kịch bản: Ánh sáng quá sáng so với mặt trời -8°; kiểm tra đèn khu vực; chọn đoạn đường không có đèn mạnh.

## 24. ba18d40f.png

![ba18d40f.png](../data/class_pack/road/qc/rgb/ba18d40f.png)

![nhãn ba18d40f.png](../labels_carla/overlay/ba18d40f.png)

- Hiện trạng: Bãi đỗ ngầm hoặc hầm: một cột bê tông lớn đứng ngay giữa che phần giữa thân xe buýt. Người chính đứng trước chân cột; rất tối và tương phản thấp. Không có mưa vì trong hầm.
- Nhận xét nhãn: Box bus (vis 0.66) là một box lớn bao cả hai phần nhìn thấy nên chứa cả cột ở giữa; cần ghi chú khi train. Person sát nhưng khó thấy bằng mắt. 1 xe null.
- Cần cải thiện kịch bản: Ca che khuất mạnh rất tốt cho tập test; nhưng không đúng S-01 ngoài trời mưa; nên chuyển sang kịch bản hầm riêng.

## 25. cac46a37.png

![cac46a37.png](../data/class_pack/road/qc/rgb/cac46a37.png)

![nhãn cac46a37.png](../labels_carla/overlay/cac46a37.png)

- Hiện trạng: Ảnh tối nhất lô; có vạch qua đường (zebra) ngay trước xe buýt; vòng xuyến và nhà mái đỏ phía sau. Một xe con bật đèn pha ló ra sau đầu xe buýt bên phải. Người chính trước xe nhưng không đi trên vạch qua đường. Có phản chiếu ướt quanh vạch.
- Nhận xét nhãn: Car #6 (vis 0.46) box sát; giữ với occluded. Car #2 chỉ 3x3 px (vis 0.002) nên lọc. Bus và person sát. 12 xe và 1 người null.
- Cần cải thiện kịch bản: Đặt người đi trên vạch qua đường cho hợp lý; giữ độ tối này vì đúng chập tối nhưng tăng mưa.

## 26. d5f2d73a.png

![d5f2d73a.png](../data/class_pack/road/qc/rgb/d5f2d73a.png)

![nhãn d5f2d73a.png](../labels_carla/overlay/d5f2d73a.png)

- Hiện trạng: Dưới cầu cạn (dầm gỗ phía trên); ánh vàng mạnh; nhà gạch bên phải. Người chính trước xe buýt giữa phải. Một xe rất xa bên trái gần như không thấy. Mặt đường có phản chiếu.
- Nhận xét nhãn: Car #4 chỉ 9x4 px dù vis 1.00 nên lọc vì dưới 20 px. Bus và person sát. 1 xe và 3 người null.
- Cần cải thiện kịch bản: Nền lặp cầu cạn; nên đổi spawn point; thêm xe gần hơn.

## 27. dc597ecd.png

![dc597ecd.png](../data/class_pack/road/qc/rgb/dc597ecd.png)

![nhãn dc597ecd.png](../labels_carla/overlay/dc597ecd.png)

- Hiện trạng: Lối vào hầm: tường tối bên trái che đuôi xe buýt; tường đá bên phải; đèn pha xe ego hắt lóa ở chân người. Người chính ở mép trái xe buýt sát tường. Mặt đường ướt bóng. Rất tối.
- Nhận xét nhãn: Box bus (vis 0.80) sát phần thấy; person sát nhưng tương phản thấp. 6 xe và 6 người null. Giữ làm ca tối và che.
- Cần cải thiện kịch bản: Ca khó tốt; nên thêm frame người vừa ló ra khỏi tường (che 50%).

## 28. e04b23dc.png

![e04b23dc.png](../data/class_pack/road/qc/rgb/e04b23dc.png)

![nhãn e04b23dc.png](../labels_carla/overlay/e04b23dc.png)

- Hiện trạng: Đêm; chung cư nhiều tầng bên phải. Có 2 người: người chính ở trước đầu xe buýt bên phải và một người đứng xa trên vỉa hè mép phải. Không có xe khác. Mặt đường hơi ướt.
- Nhận xét nhãn: Box bus và hai person đều sát; chữ nhãn person thứ hai bị cắt ở mép ảnh. 23 xe và 13 người null. Giữ.
- Cần cải thiện kịch bản: Tốt cho đa dạng người; nên giữ cấu hình người trên vỉa hè và tăng số lượng.

## 29. e2d4c819.png

![e2d4c819.png](../data/class_pack/road/qc/rgb/e2d4c819.png)

![nhãn e2d4c819.png](../labels_carla/overlay/e2d4c819.png)

- Hiện trạng: Ngã tư có đèn tín hiệu và cây lớn bên trái; đèn đường lóa phía trên. Người chính trước xe buýt giữa trái. Không có xe khác. Mặt đường khô; không có mưa.
- Nhận xét nhãn: Box bus (vis 0.98) và person sát. 8 xe và 2 người null. Giữ.
- Cần cải thiện kịch bản: Ở ngã tư có đèn tín hiệu nên spawn 3-5 xe dừng chờ đèn đỏ ở các hướng để có xe con và che khuất; tăng precipitation lên 70 và wetness 80 để mặt đường có phản chiếu; giảm cường độ đèn đường phía trên để bớt lóa vào camera.

## 30. f49a4e3a.png

![f49a4e3a.png](../data/class_pack/road/qc/rgb/f49a4e3a.png)

![nhãn f49a4e3a.png](../labels_carla/overlay/f49a4e3a.png)

- Hiện trạng: Đêm; tường đá bên phải có mảng sáng do đèn pha (cùng vị trí 13). Cột đèn bên trái. Người chính trước xe bên phải. Có xe khuất sau xe buýt chỉ thấy qua gầm. Mặt đường ướt.
- Nhận xét nhãn: Car #2 chỉ lộ 81x11 px dưới gầm (vis 0.094) nên lọc. Bus và person sát. 24 xe và 9 người null.
- Cần cải thiện kịch bản: Vị trí lặp lần thứ tư (02; 13; 15; 30); bỏ bớt frame ở vị trí này.


## Tổng kết cả lô

**3 vấn đề lặp lại**

1. **Không thấy mưa.** Kịch bản đặt mưa 42 nhưng cả 30 ảnh không có vệt mưa hay giọt nước rõ; chỉ có mặt đường ướt và phản chiếu ở một số ảnh (02; 08; 13; 27). Ảnh 03; 09; 19; 29 gần như khô. Ngoài ra 4 ảnh ở trong hầm; bãi ngầm hoặc lối vào hầm (08; 22; 24; 27) nên mưa không thể có.
2. **Bố cục và người đi bộ lặp lại.** Cả 30 ảnh đều có 1 xe buýt cùng mẫu nằm ngang ở khoảng cách gần như nhau và 1 người chính cùng dáng đi; người chính luôn nhìn thấy trọn (visibility 1.00 ở cả 30 ảnh). Chỉ 2 ảnh (16; 28) có người thứ hai. Ca "người khuất sau xe buýt" mà S-01 nhắm tới thực tế không xuất hiện: người phía sau luôn null.
3. **Mật độ giao thông thấp và nền lặp.** Kịch bản cho 40 xe và 20 người nhưng mỗi ảnh chỉ lộ 0-2 xe; 20/30 ảnh không có xe con nào; xe con phía trước theo S-01 hầu như không thấy (car #2 null hoặc chỉ là vệt dưới gầm). Nhiều vị trí lặp: tường đá (02; 13; 15; 30); tường có đèn (04; 14); cầu cạn (20; 21; 23; 26); hầm (08; 22; 24).

**Về nhãn:** box và mask do mô phỏng sinh ra sát vật ở mọi ảnh. Vấn đề chính là các box rất mảnh của xe bị che sau xe buýt (05; 07; 08; 13; 21; 25; 30) và xe quá xa (26) cần lọc theo ngưỡng chiều cao dưới 20 px hoặc visibility dưới 0.1. Ở ảnh 02 và 15 có khối tối dưới gầm xe như chân người nhưng không có box. Box bus ở ảnh 24 bao cả cột che ở giữa.

**Tình huống còn thiếu**

- Người bị xe buýt che một phần (visibility 0.2-0.7) đang bước ra từ đầu hoặc đuôi xe.
- Trẻ em; người cầm ô hoặc mặc áo mưa; người chạy.
- Xe con phía trước xe ego; xe ngược chiều có đèn pha lóa trong mưa.
- Mưa thật có vệt mưa và giọt nước trên ống kính; sương dày; ngược sáng.
- Xe hai bánh và mật độ đông như đường phố Việt Nam.

**Đề xuất cho lần chạy sau**

- Tăng precipitation lên 70-80; precipitation_deposits 60; wetness 80; bật hiệu ứng giọt nước trên ống kính; giữ sương 10-15.
- Loại spawn point trong hầm và dưới cầu cạn khỏi lô đêm mưa; mỗi vị trí tối đa 3 frame.
- Khóa khoảng cách xe buýt 10-12 m; cho người chính xuất phát từ sau đầu xe buýt và ghi nhiều frame theo thời gian để có dãy visibility từ 0 tới 1.
- Bật traffic manager với 40 xe thật sự chạy gần xe ego; spawn xe con phía trước cách 15-20 m; tăng người trên vỉa hè.
- Đa dạng blueprint người đi bộ (trẻ em; người già) và xe buýt (thêm xe buýt lớn).
- Lọc nhãn tự động: bỏ box chiều cao dưới 20 px hoặc visibility dưới 0.1; đánh dấu occluded khi visibility dưới 0.7.
