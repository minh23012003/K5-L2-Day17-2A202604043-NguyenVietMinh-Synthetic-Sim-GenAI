# Ảnh sinh bằng AI

- Model / công cụ: Stable Diffusion 1.5 (`stable-diffusion-v1-5/stable-diffusion-v1-5`, bản fp16, giấy phép CreativeML OpenRAIL-M) chạy cục bộ bằng `diffusers` trên GPU NVIDIA GeForce RTX 3050 Laptop 4 GB (bật CPU offload và attention slicing). Ảnh 768×432; 30 bước; guidance 7.5; seed cố định `1000 × số nhóm + số thứ tự` (vd g1_03 seed 1003). Negative prompt: `cartoon, illustration, painting, deformed, distorted, disfigured, blurry, text, watermark`.
- Prompt (ghi các prompt đã dùng):

  | Nhóm | Prompt | Seed |
  |---|---|---|
  | G1 | `dashcam photo, Vietnamese residential street, child stepping out from behind a parked bus` | 1001–1006 |
  | G2 | `dashcam photo, Hanoi street at night, heavy rain, pedestrian crossing, wet road reflections` | 2001–2006 |
  | G3 | `dashcam photo, narrow Vietnamese alley, parked cars, people walking, daytime` | 3001–3006 |
  | G4 sương | `dashcam photo, Vietnamese road in dense fog, bus and cars ahead, person on roadside` | 4001–4006 |
  | G4 ngược sáng (thêm) | `dashcam photo, Vietnamese city road at sunset, strong backlight sun glare, bus and cars ahead, pedestrian on roadside` | 4007–4010 |
  | G5 | `dashcam photo, crowded Vietnamese city street at rush hour, buses, cars, pedestrians` | 5001–5006 |
  | G5 góc thấp (thêm) | `dashcam photo from car hood at eye level, crowded Vietnamese city street at rush hour, bus ahead, cars, pedestrians crossing` | 5007–5010 |

  Hai prompt "thêm" được viết sau lượt đầu: G4 lượt đầu ra nhiều ảnh đường trống trong sương và chưa có ca ngược sáng; G5 lượt đầu ra nhiều ảnh nhìn từ trên cao thay vì camera trên xe.

- Số ảnh sinh ra: 38 (30 lượt đầu + 4 G4 ngược sáng + 4 G5 góc thấp; tổng thời gian sinh 674 s; khoảng 17 s/ảnh).            Số ảnh giữ lại: 24 (G1 4; G2 4; G3 6; G4 5; G5 5). Loại 14 ảnh.

  | Ảnh nộp | Ảnh gốc (seed) |
  |---|---|
  | g1_01–g1_04 | 1003; 1004; 1005; 1006 |
  | g2_01–g2_04 | 2001; 2002; 2003; 2004 |
  | g3_01–g3_06 | 3001–3006 |
  | g4_01–g4_05 | 4003; 4005 (sương); 4007; 4008; 4009 (ngược sáng) |
  | g5_01–g5_05 | 5004; 5006; 5007; 5008; 5009 |

  Ảnh bị loại và lý do:
  - 1001: không có trẻ em và không có xe buýt (lạc kịch bản).
  - 1002: trẻ ngồi trên xe đồ chơi bị méo; không có xe buýt.
  - 2005: không có người hay xe; camera sát mặt đất.
  - 2006: xe bị kéo nhòe thành vệt; không ra hình xe.
  - 4001; 4002: đường trống trong sương; không có vật thể để gán.
  - 4004: chỉ có một xe ba bánh kiểu tuk-tuk (không thuộc lớp nào; không giống đường Việt Nam).
  - 4006: chỉ thấy đèn hậu đỏ nhòe trong sương; không xác định được xe.
  - 4010: vệt đèn phơi sáng dài; không còn hình xe.
  - 5001; 5002; 5003; 5005: nhìn từ trên cao hoặc flycam; không phải góc camera trên xe; đám đông xe máy bị dính vào nhau.
  - 5010: nửa dưới là taplo trong xe; xe ba bánh phía trước bị méo.

- Cách gán nhãn: 114 box (person 56; car 46; bus 12; 16 box occluded). Box đề xuất bằng Faster R-CNN ResNet50-FPN v2 (COCO; ngưỡng 0.5; truck đổi thành `car`; bỏ box dưới 400 px²) rồi duyệt từng ảnh trên overlay và sửa tay: bỏ box trùng; bỏ box rơi vào bóng phản chiếu trên mặt đường ướt (g2_02); bỏ cột đỏ và tủ đỏ bị nhận nhầm là người (g2_04; g3_05); bỏ quầy hàng bị nhận là bus (g5_02); bỏ tài xế ngồi trong xe buýt và hình người trên biển hiệu (g5_05; g5_04); thêm 5 người đi xe máy bị sót (g2_03; g5_01; g5_03 hai người; g5_04); nới box người ngồi ở g3_02; bật `occluded` cho xe hoặc người bị vật khác che; `truncated` cho box chạm mép ảnh. Xe van chở khách nhiều cửa sổ (g1_02; g4_02) và xe buýt nhỏ (g1_04) gán `bus`; xe van chở hàng (g1_03) và xe tải (g4_03) gán `car`. Ở cảnh đông (g5_02; g5_03) các người đi xe máy ở xa dưới khoảng 20 px không gán.

- Lỗi thường gặp ở ảnh AI:
  - Chữ giả trên biển số và biển hiệu; nhiều biển hiệu ra chữ kiểu Trung Quốc thay vì tiếng Việt (g2_02; g2 ảnh loại 2005).
  - Xe hai bánh và xe đạp bị méo (bánh lệch; khung dính vào người) ở g3_06 và các ảnh loại 1002; 5010; xe van ở g1_02 thừa một bánh dưới gầm.
  - Không theo đúng tình huống trong prompt: G1 hầu như không có cảnh trẻ "bước ra từ sau xe buýt" mà chỉ là trẻ đi cạnh xe; G2 chỉ 1/4 ảnh giữ có người băng qua đường; G4 sương ra nhiều đường trống.
  - Góc nhìn sai: "crowded street" làm model sinh ảnh nhìn từ trên cao; phải thêm `from car hood at eye level` mới ra góc dashcam.
  - Bối cảnh lẫn Đông Nam Á hoặc Nam Á chung chung (tuk-tuk; xe ba bánh; nhà kiểu Ấn Độ) chứ chưa đúng Việt Nam; ảnh ban đêm có bóng phản chiếu làm detector nhận nhầm vật thể.

- So với ảnh CARLA, ảnh AI hơn gì và kém gì:
  - Hơn: bối cảnh đa dạng và gần thực tế hơn (ngõ hẹp; phố đông xe máy; sương; ngược sáng; mưa có vệt hạt nước ở g2_03); người đa dạng về tuổi và trang phục (có trẻ em); mật độ giao thông cao đúng kiểu Việt Nam; ánh sáng và vật liệu trông giống ảnh chụp hơn hẳn nền CARLA lặp lại.
  - Kém: không có nhãn sẵn nên phải gán tay (mất thời gian và có sai số; box AI không chính xác tới pixel như mask CARLA); không kiểm soát được tham số (khoảng cách xe buýt; góc camera; vị trí người) nên khó tạo đúng ca "người bước ra từ sau xe buýt" mà CARLA đặt được; vật thể có thể bị méo hoặc chữ giả gây nhiễu khi huấn luyện; không có visibility hay segmentation; tỉ lệ ảnh dùng được chỉ 24/38 (63%) và kết quả phụ thuộc may rủi của seed.
