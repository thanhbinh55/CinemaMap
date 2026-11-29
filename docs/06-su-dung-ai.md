# Sử dụng AI trong quá trình thực hiện

## Công cụ và phạm vi hỗ trợ

Codex được sử dụng trong phân tích yêu cầu, đề xuất kiến trúc, giải thích khái niệm, sinh/chỉnh sửa mã nguồn, hỗ trợ gỡ lỗi, viết kiểm thử và biên tập tài liệu. Đóng góp của AI bao gồm mã được sử dụng trong sản phẩm, không chỉ nội dung tư vấn. Nhật ký theo giai đoạn được trình bày trực tiếp trong [README](../README.md#nhật-ký-sử-dụng-ai-agent) theo mục 5.5 của đề.

**Mốc tổng hợp:** [commit cd7abc0, ngày 29/11/2026](https://github.com/thanhbinh55/CinemaMap/commit/cd7abc0a48670a799d0ace08060cced4463fe8cb). Danh mục dưới đây ghi nhận yêu cầu đã giao và kết quả đến mốc này; không bao gồm các yêu cầu biên tập nhật ký hoặc đóng gói APK phát sinh sau đó.

| Nhóm công việc | Thành phần có AI hỗ trợ |
| --- | --- |
| Sơ đồ 2D | Dữ liệu giả lập, mô hình ghế, hình học, phép biến đổi, Canvas và gesture |
| Trạng thái và giao diện | ViewModel, bộ lọc, danh sách Bottom Sheet, đồng bộ và phục hồi trạng thái |
| Thiết kế UI/UX | Đề xuất bố cục, palette, chú thích, bản đồ nhỏ và các điều chỉnh theo phản hồi |
| Mở rộng | Hình học phòng 3D, renderer OpenGL, camera, A/B và phát video |
| Tài nguyên | Mã tạo clip lửa trại; công cụ biên tập video minh họa và lời đọc tổng hợp |
| Kiểm chứng | Unit test, instrumentation test, kiểm tra build/lint và thu thập số đo |

## Hoạt động của sinh viên

Sinh viên lựa chọn đề tài, xác định yêu cầu bổ sung, yêu cầu giải thích từng phần và tự viết lại một số đoạn cơ bản để tìm hiểu cấu trúc và luồng hoạt động. Nội dung tìm hiểu gồm quan hệ giữa hàng ghế và vị trí ghế, tọa độ world/pixel, phép biến đổi thuận/nghịch, tâm pinch, xử lý thao tác và đồng bộ ViewModel với Canvas/Bottom Sheet.

Sinh viên tìm hiểu UI/UX của MoMo, CGV và cung cấp ảnh tham khảo cho luồng chọn ghế. Các điều chỉnh được thực hiện theo phản hồi về bố cục ngang, màu trạng thái, bo góc, cỡ chữ, vị trí tạm tính, bản đồ nhỏ và ghế đôi. Sinh viên tự quay video thao tác, duyệt nội dung lời đọc và lựa chọn giọng nam tiếng Việt.

Hoạt động tự thực hành tập trung vào các đoạn cơ bản và việc đọc luồng xử lý. Kiểm thử tự động bằng công cụ và phản hồi thực tế của sinh viên được ghi nhận riêng trong hồ sơ.

## Các prompt quan trọng đã sử dụng

Các trích đoạn được lấy từ lời nhắn thực tế của sinh viên trong quá trình làm bài với Codex, giữ cách diễn đạt và tên kỹ thuật của yêu cầu gốc. Với lời nhắn dài, chỉ trích phần liên quan. Các nhóm được sắp theo nội dung công việc, không gán thời điểm riêng cho từng lời nhắn khi chưa có căn cứ. Một nhóm có thể tổng hợp nhiều lượt yêu cầu và điều chỉnh; phần hiện thực được đối chiếu với mã và bằng chứng tại mốc tổng hợp, không khẳng định một prompt duy nhất tạo ra toàn bộ chức năng.

### P01. Phân tích đề và lập kế hoạch

> Đọc đề, phân tích toàn bộ yêu cầu đề bài (tôi chọn sơ đồ phòng chiếu rạp phim)

> sau khi tôi kiểm duyệt kế hoạch thì mới cùng tôi triển khai chi tiết từng bước

**Nhiệm vụ giao AI:** Phân tích yêu cầu chức năng, kỹ thuật, hồ sơ và tiêu chí chấm; đề xuất kiến trúc và thứ tự triển khai.

**Phần liên quan:** [Đặc tả](01-yeu-cau.md), [kiến trúc](02-kien-truc.md), [phương pháp thực hiện](04-quy-chuan.md). Yêu cầu của sinh viên về đáp ứng đầy đủ đề được dùng làm mục tiêu đối chiếu; không được diễn giải thành kết luận đã đạt 100% khi chưa có bằng chứng.

### P02. Học và triển khai theo từng phần

> Tuyệt đối tuân theo các yêu cầu từ đề và đây cũng là cơ hội để tôi học

> tiếp tục với chức năng tiếp theo, lần này cho tôi code, chỉ tôi chỗ sửa để tôi hiểu luồng hoạt động

**Nhiệm vụ giao AI:** Chia nhỏ công việc, chỉ vị trí chỉnh mã và giải thích luồng trước khi tiếp tục các nhóm chức năng.

**Kiểm tra và điều chỉnh:** Sinh viên đặt câu hỏi tiếp theo, tự viết lại một số đoạn cơ bản và chạy thử. Không khai báo sinh viên tự viết toàn bộ mã hoặc đã giải trình thành thạo mọi thành phần.

### P03. Phân biệt hàng ghế và vị trí từng ghế

> tôi đang hiểu seatPosition là ghế đầu tiên của mỗi hàng. vậy nó khác gì SeatRow.

**Nhiệm vụ giao AI:** Giải thích sự khác nhau giữa dữ liệu hàng và hình học của từng ghế.

**Phần liên quan:** [`Seat.kt`](../app/src/main/java/vn/edu/midterm/cinemamap/model/Seat.kt) chứa `SeatRow`; [`MapGeometry.kt`](../app/src/main/java/vn/edu/midterm/cinemamap/map/MapGeometry.kt) tính `SeatPosition` cho từng ghế. Sinh viên điều chỉnh cách hiểu: `SeatPosition` không chỉ là ghế đầu hàng.

### P04. Hiểu camera và phép biến đổi tọa độ

> thuật ngữ camera để chỉ gì, translate và scale làm cái gì. Tại sao lại là world trong viewToWorld.

**Nhiệm vụ giao AI:** Giải thích hệ tọa độ sơ đồ, pixel, scale/offset và phép biến đổi thuận/nghịch; kiểm tra mã sinh viên đã viết.

**Phần liên quan:** [`CameraTransform.kt`](../app/src/main/java/vn/edu/midterm/cinemamap/map/CameraTransform.kt), đường vẽ và hit-testing trong `CinemaMapView`. Phép đổi ngược được dùng trước khi xác định ghế; các ca hình học kiểm tra cả sau pan/zoom và sát biên.

### P05. Kiểm tra pinch, giới hạn zoom và kéo một ngón

> tôi vẫn test 2 ngón chưa được

> tôi muốn rằng có thể phóng to hơn xíu, có thể thu nhỏ hơn

> tôi thấy có kéo được map đi qua về được đâu

**Nhiệm vụ giao AI:** Kiểm tra phân phối sự kiện cho detector, tâm pinch, giới hạn tỷ lệ và khả năng chuyển sang kéo bằng một ngón.

**Phần liên quan:** [`CinemaMapView.kt`](../app/src/main/java/vn/edu/midterm/cinemamap/map/CinemaMapView.kt), `CameraTransform`, [`MapInteractionTest`](../app/src/androidTest/java/vn/edu/midterm/cinemamap/MapInteractionTest.kt). Mức zoom hiện tại là 0,8–5 lần fit; pan được giới hạn để vẫn giữ một phần sơ đồ trong viewport. Phản hồi thao tác của sinh viên được phân biệt với kết quả kiểm thử tự động.

### P06. Làm lại chú thích sơ đồ

> hướng dẫn tôi làm lại legend, bạn thêm code vào sau đó chỉ rõ tôi chỗ đã thêm

**Nhiệm vụ giao AI:** Sửa chú thích, đồng thời chỉ rõ các vị trí mã và tài nguyên được bổ sung.

**Phần liên quan:** `view_seat_legend.xml`, `item_seat_legend.xml`, `MainActivity.setupLegend()` và `strings.xml`. Các lượt phản hồi tiếp theo điều chỉnh bo góc, màu và mô tả để phù hợp với sơ đồ đang hiển thị; kiểm tra bằng ảnh và `BookingSheetTest`.

### P07. Thêm bộ lọc theo đề

> tiếp tục với bộ lọc, đáp ứng yêu cầu đề, thực hiện sau đó giải thích luồng cho tôi

**Nhiệm vụ giao AI:** Sinh/chỉnh mã bộ lọc và giải thích cách truyền điều kiện từ giao diện đến trạng thái và Canvas.

**Phần liên quan:** [`SeatFilter.kt`](../app/src/main/java/vn/edu/midterm/cinemamap/ui/SeatFilter.kt), `BookingViewModel`, `view_seat_filters.xml`, `MainActivity` và `CinemaMapView`. Hai điều kiện loại/trạng thái kết hợp bằng AND; có xóa lọc và tình huống rỗng. Ghế đã chọn ngoài điều kiện vẫn nằm trong Bottom Sheet; đối chiếu bằng unit test và kiểm thử giao diện.

### P08. Tối ưu bố cục ngang, thao tác và minimap

> khi tôi xoay ngang thì giao diện phần chọn bị thu lại quá nhỏ, bây giờ tôi muốn tối ưu UI/UX lại tham khảo dựa trên momo này.

> Có một map nhỏ phía góc trên phải có khung chữ nhật khoanh dùng phạm vi map đang di chuyển dể người dùng dễ theo dõi.

**Nhiệm vụ giao AI:** Điều chỉnh phân chia vùng sơ đồ và bảng thông tin ở hướng ngang; thêm bản đồ nhỏ thể hiện phạm vi đang nhìn.

**Phần liên quan:** `layout-land/activity_main.xml`, `CinemaMapView.drawMiniMap()`, giới hạn camera và nút Reset View. Kiểm tra qua ảnh dọc/ngang, `MapNavigationTest`, `MapInteractionTest` và thao tác quay trong video. Ảnh MoMo được dùng làm tham khảo tương tác; không được đóng gói như tài nguyên giao diện của app.

### P09. Chỉnh màu, viền và nhãn ghế

> màu nền trắng, lấy tone chủ đạo là xanh navy, có thể màu nhạt cho các ghế chưa chọn, còn ghế đang chọn có màu nổi bậc nhất

> hiện tại với mỗi ô ghế tôi thấy nó đang có một viền xám, bỏ viền đi giữ ô màu như cách các ô được chọn tô xanh hoàn toàn vậy

> size chữ trong các ô ghế nhỏ hơn cỡ 80% hiện tại

**Nhiệm vụ giao AI:** Hiệu chỉnh palette và hàm vẽ theo phản hồi trực quan của sinh viên.

**Phần liên quan:** `colors.xml`, `CinemaMapView.drawSeat()`, tham số chữ và phần chú thích trong `MainActivity`. Mã ghế được hiển thị ở mức fit; nền ghế không còn viền xám, chữ ghế chưa chọn dùng màu cùng nhóm nhưng đậm hơn, ghế chọn dùng màu nhấn và chữ trắng. Đây là các điều chỉnh theo nhiều lượt phản hồi, không phải toàn bộ giao diện do một prompt sinh ra.

### P10. Bổ sung và điều hướng góc nhìn 3D

> bây giờ trở lại với ý tưởng về xem vị trí ghế 3D

> hiện tại mỗi lần chọn một ghế mới, nó chỉ hiện xem góc nhìn 3D ghế mới chọn, thì tôi nghĩ là khi đang xem ghế nào thì có thể thay đổi tương ứng ghế đó, mặc dù khi vào vẫn có thể lựa chọn linh hoạt

**Nhiệm vụ giao AI:** Đề xuất và sinh/chỉnh phần mở rộng xem từ ghế; mở đúng ghế đang được xem và cho phép đổi vị trí bên trong 3D.

**Phần liên quan:** Nhóm `preview/`, các nút mở 3D trong `MainActivity` và `SelectedSeatAdapter`; các ca `CinemaPreviewTest` kiểm tra mở đúng dòng ghế, đổi ghế, xoay và quay về. Kích thước phòng là giả lập, chưa hiệu chuẩn với rạp thật; xem ghế không tự thay đổi lựa chọn vé.

### P11. Sửa lựa chọn không phù hợp của ghế đôi

> ghế đôi thì chỉ có trái phải thôi sao lại có giữa,

**Nhiệm vụ giao AI:** Loại bỏ vị trí Giữa đối với ghế đôi và xử lý trạng thái cũ.

**Phần liên quan:** `SeatEye` trong `CinemaSceneGeometry.kt`, camera, `CinemaPreviewActivity`, `view_preview_extra_controls.xml` và các kiểm thử ghế đôi. Đầu ra ban đầu có lựa chọn chưa phù hợp; sinh viên phát hiện và yêu cầu chỉ giữ Trái/Phải. Trạng thái lưu cũ không hợp lệ được đưa về Trái.

### P12. Tạo clip lửa trại cho màn chiếu 3D

> về video trình chiếu trên màn hình, làm một video về lửa trại đang cháy đi

**Nhiệm vụ giao AI:** Tạo tài nguyên lửa trại và tích hợp phát trên bề mặt màn chiếu.

**Phần liên quan:** [`tools/generate_campfire.py`](../tools/generate_campfire.py), `res/raw/campfire_loop.mp4`, `CinemaTrailerPlayer` và `CinemaVideoScreen`. Clip dài 5 giây, không âm thanh, phát lặp; kiểm tra metadata, điểm ảnh và vòng đời phát bằng `CinemaTrailerTest`. Đây là tài nguyên trong APK, tách biệt với video demo bài nộp.

### P13. Rà soát mã và tài liệu theo chứng cứ

> với mã nguồn, đảm bảo clean, tối ưu trước rồi đẩy lên, cmt vừa đủ, ngắn gọn, đừng AI quá nhiều.

> Những phần không có chứng cứ thì không ghi vào, chính xác những gì đã thật sự có.

**Nhiệm vụ giao AI:** Rà soát mã, giữ ghi chú ngắn gọn, đối chiếu chức năng với đề và biên tập tài liệu theo giọng văn bài nộp.

**Kiểm tra và điều chỉnh:** Đối chiếu mã, log build/test/lint, ảnh và video. Những phát biểu chưa đủ bằng chứng về độ mượt hoặc sửa lỗi được ghi giới hạn, không chuyển thành kết luận đạt. Yêu cầu về cách viết ghi chú không được diễn giải thành việc che giấu đóng góp sinh mã của AI.

### P14. Hậu kỳ video do sinh viên tự quay

> hiện tại tôi đã tự quay một video nhưng mà nó tận 6:35s, tôi đưa cho bạn để bạn tự edit cắt bớt và thêm con trỏ chuột cho phù hợp được không. Nhưng vẫn đảm bảo chất lượng ảnh cao chất có thể

> lời đọc ổn rồi, tạo giọng đọc tiếng Việt tự nhiên, rõ ràng rồi ghép vào video đúng theo từng thao tác cho tôi, giữ nguyên chất lượng video 4K

> giọng nam

**Nhiệm vụ giao AI:** Cắt thời gian chờ/lặp, thêm con trỏ minh họa và phụ đề, soạn lời đọc để duyệt, tạo giọng nam và ghép đúng thao tác.

**Đầu ra:** Video demo dài 4:49, phụ đề và âm thanh hậu kỳ. Sinh viên cung cấp bản quay gốc, duyệt lời đọc và chọn giọng nam; Codex hỗ trợ công cụ dựng và ghép. Bản 4K được phóng từ nguồn 720 × 1600; không khai báo nguồn quay là 4K. Luồng hình giữ nguyên khi ghép giọng, được kiểm tra bằng hash. Xem [tài nguyên video và hậu kỳ](08-trailer.md).

### P15. Rà soát A/B và ghi nhận phản hồi Samsung

> thứ nhất khi tôi chạy trên samsung thì thấy khá mượt, nhưng hiện tại không thể đo được các thông số cụ thể. Thứ hai lỗi A/B là gì, bạn sửa giờ được không.

**Nhiệm vụ giao AI:** Kiểm tra ca thất bại A/B trước đó và phân biệt đánh giá sử dụng thật với số đo hiệu năng.

**Phần mã và kết quả:** `CinemaPreviewUpgradeTest` được bổ sung thông báo theo bước và kiểm tra nhãn ghim. Ngày 29/11, bộ thiết bị đạt 21/21 và ca A/B sau bổ sung kiểm tra đạt 1/1. Không thay đổi logic runtime A/B vì chưa tái hiện lại và chưa xác định nguyên nhân lỗi cũ. Phản hồi Samsung được ghi nhận định tính, không gán FPS hoặc frame-time chưa đo. [Minh chứng](evidence/2026-11-29-ab-check.txt).

### P16. Thay liên kết video nộp bằng bản 4K

> link video 4K đây, đổi video 1024 thành video này cho phần video nộp demo:

> Đổi lại các phần nhắc đến phù hợp với sự cập nhật này

**Nhiệm vụ giao AI:** Thay liên kết bản demo và cập nhật các chỗ mô tả chất lượng bản nộp. Cách gọi “1024” trong yêu cầu gốc được giữ nguyên trong trích đoạn; bản liên kết trước đó thực tế là 1080p.

**Phần liên quan:** README, tài liệu 05/08/09 và metadata video. [Liên kết 4K do sinh viên cung cấp](https://drive.google.com/file/d/1W3nCdbZNOzPNqFiYCrLUwdaDbWyzqGW8/view?usp=sharing) được cập nhật tại commit cd7abc0. Kiểm tra quyền truy cập và kích thước tệp Drive; độ phân giải bản xuất cục bộ 3840 × 2160 được xác nhận bằng ffprobe. Không suy diễn kích thước xuất thành độ chi tiết quay gốc.

## Kiểm tra và điều chỉnh đầu ra

| Nội dung | Phương pháp đối chiếu | Điều chỉnh được ghi nhận |
| --- | --- | --- |
| Hình học và chạm ghế | Kiểm tra ID, số lượng, tọa độ và điểm sát biên qua nhiều camera | Dùng phép biến đổi nghịch đảo trước hit-testing |
| Pan và pinch | Thử thao tác, sự kiện nhiều ngón và giới hạn camera | Điều chỉnh min/max; xử lý ngón còn lại sau pinch |
| Canvas–Bottom Sheet | Kiểm tra chọn, định vị, xóa, bộ lọc và xoay | Dùng nguồn trạng thái thống nhất; đồng bộ nhãn và nấc Sheet |
| Ghế đôi trong 3D | Đối chiếu sức chứa hai chỗ và phản hồi sinh viên | Chỉ giữ hai vị trí Trái/Phải; phục hồi trạng thái cũ về vị trí hợp lệ |
| Video trong cảnh 3D | Kiểm tra metadata, điểm ảnh, pause/resume và vòng đời Surface | Quản lý decoder theo Surface hiện tại, lưu vị trí phát |
| Hiệu năng | Đọc đường vẽ và thu thập gfxinfo | Tái sử dụng tài nguyên, cache thông số chữ, bỏ vẽ ghế ngoài viewport; giữ các giới hạn đo trong báo cáo |
| Tài liệu | So sánh với mã nguồn, log và đề | Loại bỏ nội dung kế hoạch không còn áp dụng và phát biểu chưa có chứng cứ |

## Giới hạn

Phòng 3D và giá vé sử dụng dữ liệu giả lập. Số đo hiệu năng thuộc môi trường được ghi trong báo cáo; kiểm thử chức năng đạt không đồng nghĩa mọi thiết bị đều đạt cùng độ mượt. Phục hồi qua xoay/dựng lại Activity và phục hồi bằng SavedStateHandle được phân biệt với việc kiểm thử Android hủy tiến trình thực tế.

Trách nhiệm hiểu, kiểm tra và giải trình mã nguồn thuộc sinh viên theo mục 4 của đề. [Báo cáo kiểm chứng](09-kiem-chung.md) lưu phạm vi đã kiểm tra và những hạn chế còn tồn tại.
