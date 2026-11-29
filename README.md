# CinemaMap — Sơ đồ phòng chiếu rạp phim

- **Học phần:** Phát triển phần mềm cho thiết bị di động.
- **Bài làm:** Thi giữa kỳ cá nhân.
- **Đề tài 2:** Sơ đồ phòng chiếu rạp phim.
- **Sinh viên:** Ngô Viết Thanh Bình.
- **MSSV:** 24120269.

## Giới thiệu

CinemaMap mô phỏng việc xem sơ đồ phòng chiếu, chọn ghế và xem trước góc nhìn từ chỗ ngồi.

- **Nền tảng:** Android.
- **Ngôn ngữ và giao diện:** Kotlin, Android Views/XML.
- **Sơ đồ 2D:** Toàn bộ ghế được vẽ trên một `Custom View/Canvas`.
- **Dữ liệu:** Dữ liệu giả lập cục bộ.

## Mã nguồn và video minh họa

- [Mã nguồn GitHub](https://github.com/thanhbinh55/CinemaMap).
- [Video minh họa 4K có lời đọc tiếng Việt — 4 phút 49 giây](https://drive.google.com/file/d/1W3nCdbZNOzPNqFiYCrLUwdaDbWyzqGW8/view?usp=sharing).

- **Bản nộp:** Video 4K, độ phân giải xuất 3840 × 2160.
- **Thời lượng:** 4 phút 49 giây.
- **Ghi hình:** Sinh viên tự quay thao tác trực tiếp trên ứng dụng.
- **Hậu kỳ:** Bổ sung con trỏ minh họa, phụ đề và giọng nam tiếng Việt.
- **Nguồn quay:** 720 × 1600, được phóng lên khi xuất; không phải video quay 4K nguyên bản.

## Tải APK và cài đặt trên Android

- [Tải CinemaMap 1.0 — APK Debug](https://github.com/thanhbinh55/CinemaMap/releases/download/submission-1.0/CinemaMap-1.0-debug.apk).
- [Trang phát hành, mã nguồn tương ứng và thông tin kiểm tra APK](https://github.com/thanhbinh55/CinemaMap/releases/tag/submission-1.0).

APK được ký bằng khóa Debug để cài trực tiếp và phục vụ kiểm tra bài làm; không cần mở Android Studio. Thiết bị cần Android 8.0 (API 26) trở lên. Chức năng xem trước 3D cần hỗ trợ OpenGL ES 2.0. Clip lửa trại được đóng gói sẵn; các chức năng mô phỏng không cần kết nối mạng sau khi cài.

1. Mở liên kết tải APK trên điện thoại Android và tải tệp về máy.
2. Mở tệp `CinemaMap-1.0-debug.apk` trong mục tải xuống.
3. Nếu Android yêu cầu, cho phép trình duyệt hoặc ứng dụng quản lý tệp cài ứng dụng từ nguồn này.
4. Chọn **Cài đặt**, sau đó chọn **Mở** để chạy CinemaMap.
5. Sau khi cài, có thể tắt lại quyền cài ứng dụng từ nguồn này.

Trên Samsung, tên và vị trí tùy chọn cấp quyền có thể khác theo phiên bản One UI. Nếu thiết bị báo xung đột với một bản CinemaMap có sẵn, cần kiểm tra bản cài cũ; việc gỡ cài đặt sẽ xóa trạng thái và cấu hình lưu cục bộ. Tệp `SHA256SUMS.txt` trên trang phát hành dùng để kiểm tra tính toàn vẹn của APK.

Tham khảo [hướng dẫn phân phối APK và cấp quyền cài theo nguồn của Android](https://developer.android.com/studio/publish).

## Giao diện ứng dụng

<p align="center">
  <img src="docs/images/seat-map.png" width="280" alt="Màn hình chính với sơ đồ ghế, bộ lọc, chú thích và thông tin lựa chọn">
  &nbsp;&nbsp;
  <img src="docs/images/seat-view-3d.png" width="280" alt="Góc nhìn 3D trong phòng chiếu với màn chiếu và các điều khiển">
</p>

<p align="center"><strong>Sơ đồ phòng chiếu (trái) và góc nhìn 3D từ ghế (phải).</strong></p>

Ảnh chụp trực tiếp từ bản Debug trên máy ảo Android API 37.

## Chức năng

| Nhóm | Nội dung thực hiện |
| --- | --- |
| Sơ đồ phòng chiếu | 196 đối tượng ghế, ba khu Thường/VIP/Ghế đôi, màn chiếu, lối đi giữa và nhãn hàng A–L |
| Trạng thái | Trống, đang chọn, đã đặt, không khả dụng; phân biệt bằng màu nền và thông tin chi tiết |
| Di chuyển và thu phóng | Kéo một ngón theo hai trục; pinch quanh tâm hai ngón; giới hạn pan và tỷ lệ zoom |
| Chạm ghế | Chọn/bỏ chọn ghế trống; xem thông tin ghế đã đặt hoặc không khả dụng; hit-testing theo tọa độ sau biến đổi |
| Công cụ hỗ trợ | Chú thích, lọc kết hợp loại và trạng thái, hiển thị điều kiện lọc, thông báo rỗng và xóa lọc |
| Reset View | Hoạt ảnh về vị trí và tỷ lệ mặc định; giữ lựa chọn, bộ lọc và trạng thái Bottom Sheet |
| Bottom Sheet | Hai nấc thu gọn/mở rộng; danh sách cuộn; định vị và xóa từng ghế; đồng bộ với Canvas |
| Xoay màn hình | Bố cục dọc/ngang riêng; giữ lựa chọn, bộ lọc, số chỗ, tạm tính và góc nhìn tương đối |
| Mở rộng 3D | Xem từ ghế, nhìn quanh, đổi ghế, chọn bên ghế đôi, so sánh A/B, bản đồ nhỏ, toàn màn hình và cấu hình phòng |

Ứng dụng mô phỏng một suất chiếu, không tích hợp API, cơ sở dữ liệu hay thanh toán. Chức năng 3D là phần mở rộng của đề tài. Phòng 3D sử dụng kích thước giả lập, chưa hiệu chuẩn với rạp thực tế.

## Hướng dẫn chạy

| Thành phần | Cấu hình dự án |
| --- | --- |
| Ngôn ngữ và giao diện | Kotlin; Android Views/XML; Material Components |
| Android | `minSdk 26`, `compileSdk 37`, `targetSdk 37` |
| Gradle Wrapper / Android Gradle Plugin | 9.6.0 / 9.4.1 |
| JDK chạy Gradle | JDK 25 trong môi trường kiểm chứng |
| Java source/target | 11 |

1. Clone repository và mở thư mục `CinemaMap` bằng Android Studio.
2. Cài Android SDK Platform 37, cấu hình SDK và chọn JDK cho Gradle.
3. Đồng bộ Gradle, chọn thiết bị Android API 26 trở lên và chạy module `app`.

```sh
git clone https://github.com/thanhbinh55/CinemaMap.git
cd CinemaMap
./gradlew :app:assembleDebug
```

Trên macOS, có thể chọn JDK đi kèm Android Studio:

```sh
export JAVA_HOME="/Applications/Android Studio.app/Contents/jbr/Contents/Home"
./gradlew --version
./gradlew :app:assembleDebug
```

Lần build đầu cần mạng để tải công cụ và thư viện. `local.properties` chứa đường dẫn SDK theo máy và được loại khỏi Git. APK Debug được tạo tại `app/build/outputs/apk/debug/app-debug.apk`. Thiết bị thật cần bật USB debugging và chấp nhận kết nối ADB:

```sh
adb install -r app/build/outputs/apk/debug/app-debug.apk
```

## Tổ chức dữ liệu

| Loại | Hàng | Số đối tượng | Số chỗ | Giá mỗi đối tượng |
| --- | --- | ---: | ---: | ---: |
| Thường | A–D | 72 | 72 | 85.000 đồng |
| VIP | E–J | 108 | 108 | 110.000 đồng |
| Ghế đôi | K–L | 16 | 32 | 190.000 đồng/cặp |
| **Tổng** | **A–L** | **196** | **212** | |

- `MockCinemaData` tạo dữ liệu cố định: 11 ghế đã đặt, 4 ghế không khả dụng và 181 ghế trống ban đầu.
- Mỗi ghế có ID duy nhất, loại và trạng thái gốc.
- Trạng thái đang chọn được suy ra từ tập ID lựa chọn, không ghi đè dữ liệu gốc.
- Ghế đôi là một đối tượng có hai chỗ, được chọn, xóa và tính giá theo cặp.
- Giá tiền lưu bằng số nguyên VND.

Ví dụ: A05 + E08 + K03 tương ứng 3 ghế, 4 chỗ, 385.000 đồng. Bỏ E08 còn 2 ghế, 3 chỗ, 275.000 đồng.

## Kiến trúc mã nguồn

```text
app/src/main/java/vn/edu/midterm/cinemamap/
├── model/          Seat, SeatRow, SeatType, SeatAvailability
├── data/           MockCinemaData
├── map/            MapGeometry, CameraTransform, CinemaMapView
├── ui/             BookingUiState, BookingViewModel, SeatFilter,
│                   SelectedSeatAdapter
├── preview/        Hình học, camera, renderer OpenGL và phát video 3D
└── MainActivity.kt Kết nối trạng thái với Canvas, bộ lọc và Bottom Sheet
```

Dữ liệu, trạng thái nghiệp vụ và lớp vẽ được tách riêng. `BookingViewModel` cung cấp `StateFlow<BookingUiState>` làm nguồn trạng thái thống nhất. `MainActivity` thu thập trạng thái theo vòng đời và cập nhật các thành phần giao diện.

```mermaid
flowchart LR
    Data[MockCinemaData] --> Geometry[MapGeometry]
    Data --> VM[BookingViewModel]
    Geometry --> Map[CinemaMapView]
    Map -->|Chạm ghế| VM
    Sheet[Bottom Sheet] -->|Xem hoặc xóa ghế| VM
    Filter[Bộ lọc] --> VM
    VM --> State[BookingUiState / StateFlow]
    State --> Activity[MainActivity]
    Activity --> Map
    Activity --> Sheet
    Activity --> Filter
    Sheet -->|Định vị| Map
```

RecyclerView chỉ phục vụ danh sách trong Bottom Sheet. Các ghế trên sơ đồ không được biểu diễn bằng những View riêng lẻ.

## Chuyển đổi tọa độ và hit-testing

Hệ tọa độ sơ đồ có kích thước **856 × 636** đơn vị, độc lập với pixel thiết bị. Camera gồm `scale`, `offsetX`, `offsetY`:

```text
viewX = worldX × scale + offsetX
viewY = worldY × scale + offsetY
worldX = (viewX − offsetX) / scale
worldY = (viewY − offsetY) / scale
fitScale = min(viewWidth / 856, viewHeight / 636)
```

Canvas áp dụng `translate` rồi `scale`; tọa độ kết quả của một điểm là nhân tỷ lệ rồi cộng độ lệch. Điểm chạm được chuyển ngược bằng cùng camera trước khi kiểm tra giao với ghế.

Phương pháp hit-testing:

- `findSeatAt()` kiểm tra vùng `left ≤ x < right`, `top ≤ y < bottom`.
- Khe ghế, lối đi và màn chiếu không thuộc đối tượng ghế.
- Vùng chạm là hình chữ nhật bao ô ghế bo góc.
- Kiểm thử bao gồm điểm sát trong/ngoài bốn cạnh sau các phép pan và zoom.

Các thao tác camera:

- **Pinch:** Lấy điểm neo trong hệ world từ tâm hai ngón trước đó, tính tỷ lệ mới và cập nhật `offset = focus − anchor × scale`.
- **Giới hạn zoom:** 0,8–5 lần tỷ lệ vừa phòng.
- **Pan:** Có khoảng đệm 15% viewport và luôn giữ một phần sơ đồ trong vùng nhìn.
- **Reset View:** Dùng hoạt ảnh 220 ms về camera mặc định.

[Chi tiết hình học và camera](docs/02-kien-truc.md).

## Quản lý trạng thái

- Chọn/bỏ chọn, lọc, xem thông tin và xóa ghế được xử lý trong ViewModel. Tổng số ghế, số chỗ và tạm tính được tính từ danh sách lựa chọn.
- Hai bộ lọc kết hợp bằng phép AND. Ghế ngoài lọc được làm mờ và không nhận thao tác chọn trên Canvas; các ghế đã chọn vẫn nằm trong Bottom Sheet, có nhãn ngoài bộ lọc và có thể định vị hoặc xóa.
- ViewModel giữ trạng thái qua xoay. `SavedStateHandle` lưu ID lựa chọn, ID đang xem và tên enum bộ lọc; khi phục hồi, ID được đối chiếu dữ liệu gốc và các tổng được tính lại.
- Camera lưu tỷ lệ zoom tương đối với fit và tâm world trong SavedState của View. Khi đổi kích thước, camera được tính lại và giới hạn theo viewport mới. Bottom Sheet phục hồi nấc hiển thị, đồng thời đồng bộ nhãn nút.

Các cơ chế này phục vụ trạng thái giao diện của phiên ứng dụng, không phải lưu trữ giao dịch đặt vé lâu dài.

## Tối ưu hiệu năng và kiểm thử

- **Canvas:** Tái sử dụng Paint, Path, RectF, hình học và thông số chữ.
- **Phạm vi vẽ:** Bỏ qua ghế ngoài viewport; dữ liệu hit-testing vẫn đầy đủ.
- **Vẽ lại:** Yêu cầu vẽ khi camera hoặc trạng thái hiển thị thay đổi.
- **Danh sách:** Sử dụng `ListAdapter/DiffUtil`.
- **3D:** Tái sử dụng buffer và ma trận; `RENDERMODE_WHEN_DIRTY` nhận yêu cầu vẽ từ thay đổi camera hoặc frame video mới.

```sh
./gradlew :app:testDebugUnitTest :app:lintDebug
./gradlew :app:assembleDebug :app:assembleDebugAndroidTest
adb install -r app/build/outputs/apk/debug/app-debug.apk
adb install -r app/build/outputs/apk/androidTest/debug/app-debug-androidTest.apk
adb shell am instrument -w vn.edu.midterm.cinemamap.test/androidx.test.runner.AndroidJUnitRunner
```

Kết quả, môi trường và phạm vi kiểm chứng được trình bày tại [báo cáo kiểm chứng](docs/09-kiem-chung.md). Unit test đạt 20/20; lint có 0 lỗi và 14 mục cảnh báo. Lượt kiểm tra thiết bị ngày 29/11/2026 đạt 21/21; lỗi A/B ở lượt ngày 28/11 chưa tái hiện lại, chưa xác định nguyên nhân. Mẫu pan trên emulator có độ trễ cao; sinh viên phản hồi chạy khá mượt trên Samsung nhưng chưa có số đo trên điện thoại thật.

## Phần mở rộng 3D và tài nguyên

Góc nhìn 3D dùng OpenGL ES 2.0, ánh xạ ID ghế 2D sang vị trí mắt trong phòng mô phỏng. Ghế đôi có hai vị trí Trái/Phải. Người dùng có thể đổi hàng/ghế, nhìn quanh, ghim A/B để so sánh, chọn từ bản đồ nhỏ và thay đổi cấu hình phòng. Quay về sơ đồ giữ lựa chọn và định vị ghế vừa xem.

Màn chiếu phát clip lửa trại 5 giây, tạo bằng mã trong `tools/generate_campfire.py`, sử dụng tài nguyên raw trong APK. Clip này không có âm thanh và độc lập với video minh họa có lời đọc của bài nộp. [Kiến trúc 3D](docs/07-preview-3d.md) và [nguồn tài nguyên video](docs/08-trailer.md).

## Nhật ký sử dụng AI Agent

**Công cụ:** Codex. AI được sử dụng để hỗ trợ định hướng, phân tích đề, đề xuất kiến trúc, giải thích khái niệm và luồng xử lý, sinh/chỉnh sửa mã, hỗ trợ gỡ lỗi, viết kiểm thử và biên tập tài liệu.

**Phạm vi nhật ký:** Các yêu cầu và kết quả đến [commit cd7abc0 ngày 29/11/2026](https://github.com/thanhbinh55/CinemaMap/commit/cd7abc0a48670a799d0ace08060cced4463fe8cb).

Hoạt động của sinh viên:

- Xác định đề tài và chức năng mở rộng; lựa chọn hướng giao diện.
- Yêu cầu giải thích từng phần; tự viết lại một số đoạn cơ bản để nắm cấu trúc và luồng xử lý.
- Tìm hiểu UI/UX MoMo, CGV và cung cấp ảnh tham khảo đặt ghế.
- Chạy thử và phản hồi về màu sắc, chú thích, bố cục ngang, điều hướng và ghế đôi.
- Tự quay video thao tác, duyệt lời đọc, chọn giọng nam và cung cấp liên kết video 4K đã tải lên.

Kiểm thử tự động bằng công cụ được ghi nhận riêng với hoạt động tự thực hành của sinh viên.

| Giai đoạn | Nhiệm vụ và phần mã có AI hỗ trợ | Hạn chế hoặc điểm điều chỉnh | Kiểm tra và phản hồi |
| --- | --- | --- | --- |
| 23/11/2026 | Phân tích đề; thiết lập Android; hỗ trợ mô hình ghế, dữ liệu và hình học Canvas | Phải phân biệt dữ liệu hàng ghế với vị trí từng ghế, tọa độ sơ đồ với pixel | Đối chiếu số ghế và cấu trúc dữ liệu; sinh viên yêu cầu giải thích và tự thực hành các phần cơ bản |
| 24/11/2026 | CameraTransform, gesture, hit-testing, Reset View và lựa chọn ghế | Điều chỉnh min/max zoom và chuyển từ pinch sang kéo một ngón | Sinh viên thử thao tác, phản hồi trường hợp chưa zoom/kéo được; kiểm tra phép biến đổi và ca kiểm thử tương ứng |
| 27–28/11/2026 | Bottom Sheet, bộ lọc, đồng bộ hai chiều, bố cục dọc/ngang và palette | Hiệu chỉnh chú thích, màu trạng thái, cỡ chữ, nút toàn phòng và thông tin tóm tắt | Sinh viên đối chiếu giao diện qua ảnh và yêu cầu chỉnh; kiểm thử Sheet, bộ lọc, điều hướng và xoay |
| 27–28/11/2026 | Phần `preview/`, renderer, camera, so sánh A/B, video lửa trại | Ghế đôi chỉ có Trái/Phải; xử lý Surface/decoder theo vòng đời; kích thước phòng là mô phỏng | Sinh viên phát hiện lựa chọn Giữa không phù hợp; mã và kiểm thử được điều chỉnh. Các ca 3D/video kiểm tra hình ảnh, pause/resume và xoay |
| 28/11/2026 | Phục hồi trạng thái, kiểm thử hình học/gesture/điểm ảnh, tài liệu và hậu kỳ video | Kết quả chức năng không thay thế kết quả đo độ mượt; tài liệu cũ còn nội dung kế hoạch | Đối chiếu mã, log kiểm thử và đề; giữ số đo chưa đạt và giới hạn kiểm chứng. Sinh viên tự quay thao tác, duyệt lời đọc và chọn giọng nam |
| 29/11/2026 | Rà soát ca A/B, bổ sung thông báo bước và kiểm tra nhãn ghim; cập nhật liên kết demo 4K | Không tái hiện lại lỗi A/B, chưa xác định nguyên nhân; Samsung mới có phản hồi định tính | Toàn bộ 21/21 ca thiết bị đạt; ca A/B sau bổ sung kiểm tra đạt 1/1. Không tuyên bố đã sửa logic A/B hoặc có số đo FPS trên Samsung |

Phạm vi sinh/chỉnh sửa mã tập trung ở `map/`, `ui/`, `MainActivity`, `preview/`, các kiểm thử và công cụ tạo tài nguyên. AI có đóng góp trực tiếp vào mã nguồn, không chỉ gợi ý. Việc hiểu và chịu trách nhiệm về mã nộp thuộc sinh viên theo mục 4 của đề. [Phương pháp sử dụng AI](docs/06-su-dung-ai.md).

### Một số prompt tiêu biểu

Các trích đoạn sau lấy từ yêu cầu thực tế của sinh viên. Prompt dài được trích phần liên quan; đây không phải các prompt mẫu được viết lại sau khi hoàn thành.

1. **Phân tích đề và chọn đề tài:**

   > Đọc đề, phân tích toàn bộ yêu cầu đề bài (tôi chọn sơ đồ phòng chiếu rạp phim)

   Đầu ra liên quan: ma trận yêu cầu, kiến trúc dự án và kế hoạch triển khai theo từng chức năng.

2. **Yêu cầu học và triển khai theo từng phần:**

   > tiếp tục với chức năng tiếp theo, lần này cho tôi code, chỉ tôi chỗ sửa để tôi hiểu luồng hoạt động

   Đầu ra liên quan: hướng dẫn vị trí chỉnh mã, giải thích luồng giữa các lớp và các bước chạy thử.

3. **Làm rõ phép biến đổi tọa độ:**

   > thuật ngữ camera để chỉ gì, translate và scale làm cái gì. Tại sao lại là world trong viewToWorld.

   Đầu ra liên quan: giải thích `CameraTransform`, tọa độ sơ đồ/pixel và phép biến đổi nghịch đảo dùng cho hit-testing.

4. **Bộ lọc theo đề:**

   > tiếp tục với bộ lọc, đáp ứng yêu cầu đề, thực hiện sau đó giải thích luồng cho tôi

   Đầu ra liên quan: `SeatFilter`, trạng thái lọc trong ViewModel và đồng bộ Canvas–Bottom Sheet.

5. **Chỉnh giao diện:**

   > màu nền trắng, lấy tone chủ đạo là xanh navy, có thể màu nhạt cho các ghế chưa chọn, còn ghế đang chọn có màu nổi bậc nhất

   Đầu ra liên quan: palette, màu trạng thái, chữ ghế và chú thích theo phản hồi.

6. **Hiệu chỉnh ghế đôi trong 3D:**

   > ghế đôi thì chỉ có trái phải thôi sao lại có giữa,

   Đầu ra liên quan: chỉ giữ Trái/Phải trong `SeatEye`, điều khiển và các ca kiểm thử ghế đôi.

7. **Rà soát A/B và hiệu năng trên thiết bị thật:**

   > thứ nhất khi tôi chạy trên samsung thì thấy khá mượt, nhưng hiện tại không thể đo được các thông số cụ thể. Thứ hai lỗi A/B là gì, bạn sửa giờ được không.

   Đầu ra liên quan: [kết quả rà soát ngày 29/11](docs/evidence/2026-11-29-ab-check.txt) và báo cáo phân biệt phản hồi sử dụng với phép đo.

[Danh mục chi tiết 16 nhóm prompt, phần mã liên quan và cách kiểm tra đầu ra](docs/06-su-dung-ai.md#các-prompt-quan-trọng-đã-sử-dụng).

## Tài liệu kèm theo

| Tài liệu | Nội dung |
| --- | --- |
| [01 — Đặc tả yêu cầu](docs/01-yeu-cau.md) | Đối chiếu chức năng, yêu cầu kỹ thuật và tiêu chí chấm |
| [02 — Kiến trúc](docs/02-kien-truc.md) | Dữ liệu, hình học, camera, hit-testing và trạng thái |
| [03 — Thiết kế UI/UX](docs/03-ui-ux.md) | Bố cục, màu, điều hướng và tương tác |
| [04 — Phương pháp thực hiện](docs/04-quy-chuan.md) | Nguyên tắc thiết kế, mã nguồn và tài liệu |
| [05 — Kiểm tra yêu cầu](docs/05-nghiem-thu.md) | Ma trận kiểm chứng và mốc video minh họa |
| [06 — Sử dụng AI](docs/06-su-dung-ai.md) | Phạm vi hỗ trợ, kiểm tra và điều chỉnh đầu ra |
| [07 — Góc nhìn 3D](docs/07-preview-3d.md) | Hình học, camera, renderer và giới hạn mô phỏng |
| [08 — Tài nguyên video](docs/08-trailer.md) | Tạo clip lửa trại và phát trong cảnh 3D |
| [09 — Báo cáo kiểm chứng](docs/09-kiem-chung.md) | Môi trường, kết quả, minh chứng và hạn chế |

Đặc tả được đối chiếu với đề `De_thi_giua_ky_CNTN2024.pdf` gồm 5 trang, các mục 2–3 và 5–8. Đến commit cd7abc0, lịch sử Git có trên 7 commit, phân bố trong các ngày 23, 24, 27, 28 và 29/11/2026; phù hợp yêu cầu tối thiểu 05–07 commit có ý nghĩa.
