# Ảnh sinh bằng AI

- Model / công cụ: Stable Diffusion 1.5 (`stable-diffusion-v1-5/stable-diffusion-v1-5`, bản fp16, giấy phép CreativeML OpenRAIL-M) chạy cục bộ bằng `diffusers` trên GPU NVIDIA GeForce RTX 3050 Laptop 4 GB (bật CPU offload và attention slicing). Ảnh 768×432; 30 bước; guidance 7.5; seed cố định `1000 × số nhóm + số thứ tự` (vd seed 1003 là ảnh thứ 3 của G1). Negative prompt: `cartoon, illustration, painting, deformed, distorted, disfigured, blurry, text, watermark`.
- Prompt (ghi các prompt đã dùng):

  | Nhóm | Prompt | Seed |
  |---|---|---|
  | G1 | `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus` | 1001–1006 |
  | G1 (thêm) | `dashcam photo, Vietnamese residential street, a child running out from behind a parked bus into the road, bus partially hiding the child` | 1007–1012 |
  | G2 | `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections` | 2001–2006 |
  | G3 | `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime` | 3001–3006 |
  | G4 sương | `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside` | 4001–4006 |
  | G4 ngược sáng (thêm) | `dashcam photo, Vietnamese city road at sunset, strong backlight sun glare, bus and cars ahead, pedestrian on roadside` | 4007–4010 |
  | G4 ngược sáng ngang tầm mắt (thêm) | `dashcam photo at eye level from inside a car, Vietnamese city street at sunset, strong backlight sun glare, bus and cars ahead, pedestrians on sidewalk` | 4011–4016 |
  | G5 | `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians` | 5001–5006 |
  | G5 góc thấp (thêm) | `dashcam photo from car hood at eye level, crowded Vietnamese city street at rush hour, bus ahead, cars, pedestrians crossing` | 5007–5014 |

  Các prompt "thêm" viết sau khi xem kết quả lượt trước: G1 lượt đầu không có cảnh trẻ bước ra từ sau xe buýt; G4 sương ra nhiều đường trống và prompt ngược sáng đầu tiên ra nhiều ảnh nhìn từ cầu vượt nên phải thêm `at eye level from inside a car`; G5 lượt đầu ra ảnh nhìn từ trên cao nên phải thêm `from car hood at eye level`.

- Số ảnh sinh ra: 54 (tổng thời gian sinh 959 s; khoảng 17 s/ảnh).            Số ảnh giữ lại: 25 (G1 5; G2 4; G3 5; G4 6; G5 5). Loại 28 ảnh hỏng hoặc lạc kịch bản; 1 ảnh tốt không dùng (4014; bố cục giống 4013 và G4 đã đủ 6 ảnh).

  | Ảnh nộp | Ảnh gốc (seed) |
  |---|---|
  | g1_01–g1_05 | 1003; 1007; 1005; 1006; 1010 |
  | g2_01–g2_04 | 2001; 2002; 2003; 2004 |
  | g3_01–g3_05 | 3001–3005 |
  | g4_01–g4_06 | 4003; 4005 (sương); 4007; 4011; 4012; 4013 (ngược sáng) |
  | g5_01–g5_05 | 5004; 5007; 5008; 5012; 5013 |

  Ảnh bị loại và lý do (theo GUIDE: người hoặc xe biến dạng; không phải góc nhìn đường phố từ camera trên xe):
  - **Xe biến dạng:** 1004 (xe van có đuôi mọc thành đầu xe thứ hai; thừa một bánh dưới gầm); 1012 (xe tải dính vào thân xe buýt); 2006 (xe bị kéo nhòe thành vệt); 3006 (xe đạp đỗ bên phải méo khung); 4008 (xe ở xa bị méo); 4010 (chỉ còn vệt đèn phơi sáng); 4015 (xe bên trái nhòe méo; camera sát đất); 4016 (xe tải ở xa bị méo); 5010 (xe ba bánh méo; nửa ảnh là taplo); 5011 (đuôi xe buýt nhòe méo).
  - **Người biến dạng:** 1002 (trẻ dính vào xe đồ chơi méo); 5009 (người dính với xe đạp giữa hai xe buýt); 5014 (người và xe máy ở tiền cảnh dính vào nhau).
  - **Không phải góc camera trên xe:** 2005 (camera sát mặt đất; không có vật thể); 4009 (nhìn từ cầu vượt xuống); 5001; 5002; 5003; 5005; 5006 (nhìn từ trên cao hoặc flycam xuống đám đông).
  - **Lạc kịch bản hoặc không có vật thể để gán:** 1001; 1008; 1009; 1011 (không có trẻ em); 4001; 4002 (đường trống trong sương); 4004 (chỉ có xe tuk-tuk; không thuộc lớp nào); 4006 (chỉ thấy đèn hậu nhòe).
  - Lần duyệt đầu mình đã giữ 1004; 3006; 4008; 4009; 5006; 5009. Khi rà lại từng ảnh theo đúng tiêu chí của GUIDE thì loại và sinh thêm ảnh thay thế.

- Cách gán nhãn: 121 box (person 57; car 54; bus 10; 22 box occluded). Box đề xuất bằng Faster R-CNN ResNet50-FPN v2 (COCO; ngưỡng 0.5; truck đổi thành `car`; bỏ box dưới 400 px²) rồi duyệt từng ảnh trên overlay và sửa tay:
  - Bỏ box trùng: detector hay đề xuất một xe 2–3 lần với lớp khác nhau (vd xe van trắng ở g4_04 vừa là car vừa là bus; xe tải đỏ ở g4_03).
  - Bỏ box sai: bóng phản chiếu xe và người trên mặt đường ướt (g2_02); cột đỏ và tủ đỏ bị nhận là người (g2_04; g3_05); hình người trên biển hiệu (g5_03); biển hiệu bị nhận là xe và box car trùng với xe buýt (g5_04); vệt nóc xe cao 14 px (g4_04); box người rộng 14 px ở mép ảnh không rõ là người (g4_05).
  - Thêm 5 người đi xe máy bị sót (g2_03; g5_01; g5_02 hai người; g5_03); nới box người ngồi ở g3_02 và người đi xe tay ga ở g5_05 cho hết phần thân nhìn thấy.
  - `occluded` cho vật bị vật khác che (vd xe buýt và người lớn ở cửa xe bị đứa trẻ che ở g1_02; xe đi sau bị xe trước che ở g4_04; g5_05); `truncated` cho box chạm mép ảnh.
  - Quy ước lớp: xe buýt nhỏ và xe van chở khách nhiều cửa sổ gán `bus` (g1_02; g1_04; g4_02); xe van chở hàng; xe minivan và xe tải gán `car` (g1_03; g4_03; g4_04). Ở cảnh đông (g5_02) người đi xe máy ở xa dưới khoảng 20 px không gán.

- Lỗi thường gặp ở ảnh AI:
  - Xe bị méo hoặc dính vào nhau; đặc biệt xe ở xa và xe có motion blur. Lỗi thân xe khó thấy khi xem lướt (vd 1004 nhìn qua giống xe van bình thường) nên phải phóng to xem kỹ từng xe.
  - Người dính vào xe máy hoặc xe đạp ở cảnh đông.
  - Sai góc nhìn: "crowded street" và "sunset road" làm model sinh ảnh nhìn từ trên cao hoặc từ cầu vượt; phải ghi rõ `at eye level` mới ra góc dashcam.
  - Không theo đúng tình huống trong prompt: G1 lượt đầu không có cảnh trẻ bước ra từ sau xe buýt và prompt viết lại cũng chỉ 2/6 ảnh đạt; G2 chỉ 1/4 ảnh giữ có người băng qua đường; G4 sương ra nhiều đường trống; G4 ngược sáng hầu như không có người.
  - Chữ giả trên biển số và biển hiệu; biển hiệu kiểu Trung Quốc thay vì tiếng Việt; bối cảnh lẫn Đông Nam Á hoặc Nam Á chung chung (tuk-tuk; xe ba bánh) chứ chưa đúng Việt Nam.
  - Ảnh đêm có bóng phản chiếu làm detector nhận nhầm vật thể nên box tự động không dùng thẳng được.

- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - Hơn: bối cảnh đa dạng và gần thực tế hơn (ngõ hẹp; phố đông xe máy; sương; ngược sáng; mưa có vệt hạt nước ở g2_03); người đa dạng về tuổi và trang phục (có trẻ em ở G1); mật độ giao thông cao đúng kiểu Việt Nam; ánh sáng và vật liệu trông giống ảnh chụp hơn nền CARLA lặp lại.
  - Kém: không có nhãn sẵn nên phải gán và sửa tay (box không chính xác tới pixel như mask CARLA; không có visibility hay segmentation); không kiểm soát được tham số (khoảng cách xe buýt; góc camera; vị trí người) nên khó tạo đúng ca "người bước ra từ sau xe buýt" mà CARLA đặt được; vật thể méo và chữ giả gây nhiễu khi huấn luyện nếu lọc không kỹ; tỉ lệ ảnh dùng được chỉ 25/54 (46%) và phụ thuộc may rủi của seed.
