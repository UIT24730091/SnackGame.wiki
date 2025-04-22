I.	Hướng Dẫn Cách Chơi Chi Tiết
Khi cửa sổ Game Snake mở ra, bạn sẽ thấy giao diện chính của trò chơi:
-	Một khung viền được tạo bởi các ký tự #. Đây là ranh giới của khu vực chơi.
-	Bên trong khung viền là con rắn của bạn, ban đầu khá ngắn.
◦	Đầu rắn được biểu diễn bằng ký tự @.
◦	Thân rắn được biểu diễn bằng các ký tự X.
-	Một miếng mồi duy nhất, được biểu diễn bằng ký tự O, xuất hiện ngẫu nhiên bên trong khu vực chơi.
-	Ở bên phải khu vực chơi, bạn sẽ thấy các thông tin:
→ Score: Điểm số hiện tại của bạn.
→ Length: Độ dài hiện tại của con rắn (số đốt).
→ High Score: Điểm cao nhất đã đạt được từ các lần chơi trước.
→ Hướng dẫn điều khiển: Gợi ý cách di chuyển và thoát game.

Mục tiêu của trò chơi:
Mục tiêu chính là điều khiển con rắn ăn được càng nhiều mồi càng tốt để đạt điểm số cao nhất, đồng thời tránh các chướng ngại vật (tường và chính thân rắn).

Cách điều khiển:
Trò chơi sử dụng các Phím Mũi Tên trên bàn phím để điều khiển hướng di chuyển của đầu rắn:
Phím Mũi Tên Phải: Di chuyển rắn sang phải.
Phím Mũi Tên Xuống: Di chuyển rắn xuống dưới.
Phím Mũi Tên Trái: Di chuyển rắn sang trái.
Phím Mũi Tên Lên: Di chuyển rắn lên trên.
Con rắn sẽ tự động di chuyển theo hướng cuối cùng bạn nhấn phím. Bạn chỉ cần nhấn phím mũi tên khi muốn thay đổi hướng di chuyển.
 
Lưu ý về điều khiển:
-	Bạn không thể ngay lập tức quay đầu 180 độ (ví dụ: đang đi sang phải, bạn không thể nhấn mũi tên trái ngay lập tức). Rắn chỉ có thể rẽ vuông góc (90 độ).

Để thoát khỏi trò chơi:
-	Nhấn phím ESC (Escape).

Hãy bắt đầu di chuyển con rắn bằng các phím mũi tên, tìm và ăn miếng mồi O đầu tiên nhé!

II.	Luật Chơi và Tính Điểm
Hiểu rõ luật chơi là chìa khóa để tồn tại lâu nhất và đạt điểm cao trong Game Snake.

1.	Ăn mồi:
◦	Khi đầu rắn (@) chạm vào miếng mồi (O), mồi sẽ biến mất và xuất hiện ở một vị trí ngẫu nhiên khác trên màn hình.
◦	Ngay sau khi ăn mồi, con rắn của bạn sẽ dài thêm một đốt ở phần đuôi trong lần di chuyển kế tiếp.
◦	Mỗi lần ăn mồi, bạn sẽ nhận được điểm số.
2.	Tính điểm:
◦	Mỗi miếng mồi ăn được cộng 10 điểm vào tổng điểm của bạn.
◦	Tổng điểm sẽ được hiển thị ở mục "Score"bên phải.
3.	Tăng tốc độ:
◦	Để tăng độ thử thách, trò chơi sẽ tăng tốc độ di chuyển của rắn mỗi khi bạn ăn mồi.
◦	Rắn càng dài, game sẽ càng nhanh, đòi hỏi bạn phải phản ứng nhanh nhạy hơn và đưa ra quyết định chính xác hơn.
4.	Điều kiện Game Over (Kết thúc trò chơi): Trò chơi sẽ kết thúc ngay lập tức nếu xảy ra một trong hai trường hợp sau:
× Va chạm với Tường: Đầu rắn (@) di chuyển ra ngoài khu vực chơi và chạm vào khung viền #.
× Va chạm với Thân rắn: Đầu rắn (@) di chuyển và chạm vào bất kỳ đốt thân nào của chính nó (các ký tự X).
 
Khi Game Over, màn hình sẽ hiển thị thông báo "GAME OVER!"và điểm số cuối cùng bạn đạt được.
5.	Điểm Cao (High Score):
✓	Trò chơi tự động ghi lại điểm số cao nhất bạn từng đạt được qua các lần chơi.
✓	Điểm cao này được lưu trữ trong tệp highscore.txt (nằm cùng thư mục với tệp game snake_game.exe) và hiển thị ở mục "High Score".
✓	Nếu bạn đạt được điểm số cao hơn kỷ lục cũ, kỷ lục mới sẽ được lưu lại cho lần chơi sau.
Mục tiêu cuối cùng của bạn là né tránh mọi va chạm và ăn mồi để phá vỡ kỷ lục điểm cao hiện tại!

III.	Mẹo và Chiến Thuật Chơi Game
Để nâng cao khả năng sống sót và đạt điểm cao, hãy tham khảo một vài mẹo nhỏ sau:
→ Quan sát toàn cảnh: Đừng chỉ nhìn vào đầu rắn! Hãy chú ý đến toàn bộ chiều dài của thân rắn và vị trí của tường để tránh bị mắc kẹt hoặc tự cắn đuôi.
→ Lập kế hoạch di chuyển: Khi rắn đã dài, mỗi lần đổi hướng đều có thể tạo ra nguy hiểm. Hãy suy nghĩ trước một vài bước đi để đảm bảo có lối thoát.
→ Sfi dụng các cạnh tường một cách khéo léo: Đôi khi di chuyển sát tường có thể giúp bạn kiểm soát không gian tốt hơn, nhưng cũng dễ dẫn đến va chạm nếu không cẩn thận.
→ Đfing hoảng loạn khi tốc độ tăng: Khi game nhanh hơn, hãy cố gắng giữ bình tĩnh và phản xạ nhanh chóng. Các chuyển động nhỏ, chính xác thường tốt hơn các cú rẽ gấp không cần thiết.
→ Tìm mồi ở khu vfic an toàn: Nếu mồi xuất hiện ở một vị trí khó đi hoặc gần tường/thân rắn, đừng vội vàng lao tới. Đôi khi chờ đợi và di chuyển đến gần một cách an toàn là chiến lược tốt hơn.
→ "Bẫy"mồi (Chiến thuật nâng cao): Khi rắn rất dài, bạn có thể sử dụng thân rắn để tạo thành các "hàng rào"dẫn mồi đến vị trí dễ ăn hơn, nhưng cẩn thận kẻo tự nhốt mình!
→ Nghỉ giải lao: Nếu bạn chơi liên tục trong thời gian dài và cảm thấy mỏi mắt hoặc căng thẳng, hãy tạm dừng một chút. Điều này giúp bạn giữ sự tập trung và phản xạ tốt hơn.
Chúc bạn áp dụng thành công các mẹo này và có những ván game đầy kịch tính!
 
IV.	Câu Hỏi Thường Gặp & Khắc Phục
Sfi Cố
Đây là một số câu hỏi hoặc vấn đề bạn có thể gặp phải khi chơi Game Snake phiên bản console này:
Q:	Tại sao cửa sổ game lại đóng ngay lập tức sau khi tôi nhấp đúp vào tệp .exe?
A:  Phiên bản code cuối cùng đã được sửa lỗi này. Cửa sổ game bây giờ sẽ hiển thị màn hình Game Over và chờ bạn nhấn một phím bất kỳ trước khi đóng. Nếu nó vẫn đóng ngay lập tức, có thể có lỗi xảy ra rất sớm trong quá trình khởi tạo. Hãy đảm bảo bạn đã tải về đúng phiên bản sửa lỗi hoặc chạy nó thông qua Command Prompt để xem có thông báo lỗi nào xuất hiện không (mở cmd, dùng lệnh cd đến thư mục chứa file, gõ snake_game.exe và Enter).
Q:  Tại sao tôi thấy chữ "move."hoặc các ký tự khác còn sót lại trên màn hình sau khi Game Over?
A:  Lỗi hiển thị này đã được khắc phục trong phiên bản code cuối cùng bằng cách tăng vùng xóa màn hình ở cuối game. Hãy chắc chắn rằng bạn đang sử dụng mã nguồn đã được cập nhật đầy đủ.
Q:  Phần mềm diệt virus của tôi cảnh báo khi tôi tải xuống hoặc chạy tệp game. Đây có phải virus không?
A:  KHÔNG. Đây là một chương trình được biên dịch thủ công cho mục đích đồ án. Các phần mềm diệt virus đôi khi cảnh báo về các tệp .exe không phổ biến hoặc không có chứng chỉ số. Đây là một cảnh báo sai (false positive). Bạn hoàn toàn có thể tin tưởng và chạy tệp này. Nếu cần, hãy thêm tệp vào danh sách loại trừ của phần mềm diệt virus.
Q:	Tôi có thể thay đổi kích thước cửa sổ console không?
A:  Có, bạn có thể thay đổi kích thước cửa sổ console bằng cách kéo các cạnh viền hoặc vào menu thuộc tính của cửa sổ. Tuy nhiên, khu vực chơi game (WIDTH x HEIGHT) là cố định. Bạn chỉ cần đảm bảo cửa sổ đủ lớn để hiển thị toàn bộ khu vực chơi và các thông tin bên phải.
Q:	Làm thế nào để xóa điểm cao?
A:  Điểm cao được lưu trong tệp có tên highscore.txt (trong cùng thư mục với tệp game). Để xóa điểm cao, bạn chỉ cần xóa tệp highscore.txt đó đi. Khi game chạy lại, nó sẽ tạo một tệp mới với điểm cao ban đầu là 0.
Q:	Tôi có thể thay đổi màu sắc của rắn, mồi, hoặc tường không?
 
A:  Phiên bản hiện tại sử dụng màu sắc mặc định của console. Việc thay đổi màu sắc sẽ cần chỉnh sửa mã nguồn và sử dụng các hàm điều khiển console nâng cao hơn (như SetConsoleTextAttribute trong Windows API). Tính năng này chưa được triển khai trong phiên bản đồ án này.
Q:	Game có âm thanh không?
A:	Phiên bản console này tập trung vào đồ họa ký tự và chưa tích hợp âm thanh.

Nếu bạn gặp bất kỳ vấn đề nào khác không được liệt kê ở đây, hãy liên hệ với nhà phát triển để được hỗ trợ.
