1.	Giới Thiệu
Tài liệu này mô tả cấu trúc kỹ thuật và các thành phần chính của đồ án lập trình Game Snake được phát triển trên nền tảng console của hệ điều hành Windows bằng ngôn ngữ C++. Mục tiêu của đồ án là xây dựng một phiên bản game Snake hoàn chỉnh, tuân thủ luật chơi cơ bản, có giao diện đồ họa ký tự trên console, và các tính năng phụ trợ như tính điểm, tăng tốc độ, và lưu điểm cao.
Tài liệu này không bao gồm toàn bộ mã nguồn chi tiết, mà tập trung vào việc giải thích cấu trúc, các thành phần chính (lớp, struct), và cách chúng tương tác với nhau để tạo nên trò chơi.

2.	Các Chfíc Năng Chính Của Trò Chơi (Góc nhìn kỹ thuật)
Trò chơi Snake này được triển khai với các chức năng cốt lõi sau:
✓	Quản lý trạng thái rắn: Bao gồm vị trí từng đốt, hướng di chuyển hiện tại, và trạng thái cần dài ra sau khi ăn mồi.
✓	Cơ chế di chuyển: Dịch chuyển các đốt thân và tính toán vị trí đầu mới dựa trên hướng.
✓	Cơ chế ăn mồi và lớn lên: Phát hiện va chạm giữa đầu rắn và mồi, tăng điểm, và kích hoạt trạng thái rắn dài ra.
✓	Tạo mồi ngẫu nhiên: Sinh mồi ở vị trí bất kỳ trong khu vực chơi nhưng không trùng với thân rắn hoặc viền.
✓	Phát hiện va chạm: Kiểm tra rắn đâm vào tường hoặc tự cắn thân.
✓	Điều khiển từ bàn phím: Bắt sự kiện nhấn phím (mũi tên, ESC) và cập nhật hướng di chuyển của rắn hoặc thoát game.
✓	Hiển thị đồ họa Console: Sử dụng các hàm Windows API (‘SetConsoleCursorPosition‘) để di chuyển con trỏ và in ký tự, vẽ khung viền, rắn, mồi, và thông tin game.
✓	Cập nhật màn hình tối ưu: Chỉ in lại các ký tự cần thiết (vị trí đuôi cũ, đầu mới, mồi mới) thay vì xóa toàn bộ màn hình mỗi frame để giảm nháy.
✓	Tính điểm và tăng tốc độ: Cộng điểm khi ăn mồi và giảm độ trễ game loop để tăng tốc độ.
✓	Lưu trữ điểm cao: Đọc và ghi điểm cao nhất vào tệp văn bản (highscore.txt).
 
3.	Cấu Trúc Dữ Liệu và Các Thành
Phần Chính
Chương trình được tổ chức theo hướng đối tượng (Object-Oriented Programming - OOP) với các lớp và cấu trúc dữ liệu chính sau:

3.1	Cấu trúc Point
Point là một cấu trúc đơn giản dùng để biểu diễn tọa độ 2D trong hệ thống console.
-	Thành viên dữ liệu:
◦	int x: Tọa độ cột.
◦	int y: Tọa độ dòng.
-	Thành viên hàm:
◦	operator==: Nạp chồng toán tử so sánh để kiểm tra nhanh hai điểm có trùng tọa độ không.
Cấu trúc này được sử dụng rộng rãi để lưu trữ vị trí của các đốt rắn, vị trí mồi, và các vị trí cần in/xóa trên console.

3.2	Lớp CONRAN
Lớp CONRAN (Con Rắn) quản lý toàn bộ trạng thái và hành vi của con rắn.
-	Thành viên dữ liệu (private):
◦	vector<Point> body: Một vector lưu trữ các đối tượng Point, biểu diễn tọa độ của từng đốt thân rắn theo thứ tự từ đầu đến đuôi. Sử dụng vector giúp dễ dàng thêm/bớt phần tử khi rắn dài ra.
◦	int direction: Lưu hướng di chuyển hiện tại (0: Phải, 1: Xuống, 2: Trái, 3: Lên).
◦	bool growing: Cờ boolean, được đặt true khi rắn ăn mồi. Cờ này được kiểm tra bên trong hàm Move() để quyết định có thêm đốt đuôi cũ vào cuối thân hay không.
-	Thành viên hàm (public):
◦	Constructor CONRAN(): Khởi tạo rắn ban đầu với 3 đốt tại vị trí cố định và hướng mặc định.
◦	Point GetHead() const: Trả về tọa độ đầu rắn.
◦	const vector<Point>& GetBody() const: Trả về tham chiếu đến vector body.
 
◦	size_t GetLength() const: Trả về số lượng đốt rắn (độ dài).
◦	void SetDirection(int newDirection): Cập nhật hướng di chuyển mới, có kiểm tra để ngăn quay đầu 180 độ.
◦	void Move(): Thực hiện bước di chuyển của rắn. Logic bao gồm: dịch chuyển các đốt thân (mỗi đốt lùi lại vị trí của đốt phía trước), tính toán và cập nhật vị trí đầu mới dựa trên direction, và thêm đốt đuôi cũ vào cuối vector body nếu growing là true (sau đó đặt growing về false).
◦	void Grow(): Đặt cờ growing thành true. Việc dài ra thực tế xảy ra ở lần gọi hàm Move() tiếp theo.
◦	void Draw() const: In ký tự biểu diễn đầu và thân rắn lên console tại vị trí hiện tại của chúng.
◦	bool CheckWallCollision() const: Kiểm tra xem đầu rắn có va chạm với khung viền khu vực chơi hay không.
◦	bool CheckSelfCollision() const: Kiểm tra xem đầu rắn có va chạm với bất kỳ đốt thân nào của chính nó hay không.

3.3	Cấu trúc FOOD
Cấu trúc FOOD (Mồi) quản lý vị trí và trạng thái của miếng mồi.
-	Thành viên dữ liệu:
◦	Point position: Lưu trữ tọa độ của miếng mồi.
◦	bool isEaten: Cờ boolean báo hiệu mồi đã bị rắn ăn (dùng để quản lý việc tạo mồi mới).
-	Thành viên hàm:
◦	void Generate(const CONRAN& snake): Tạo một vị trí ngẫu nhiên mới cho mồi trong khu vực chơi. Hàm này đảm bảo vị trí mới không trùng với bất kỳ đốt thân nào của rắn hoặc nằm trên viền. Sau khi tạo, đặt isEaten = false.
◦	void Draw() const: In ký tự biểu diễn mồi (O) lên console tại vị trí position
nếu isEaten là false.
◦	void Erase() const: In khoảng trắng vào vị trí mồi. Hàm này có thể được gọi khi mồi bị ăn để xóa hiển thị của mồi cũ ngay lập tức.

4.	Cấu Trúc Chương Trình Chính
Chương trình chính được triển khai trong hàm main() và tuân theo cấu trúc một vòng lặp game cơ bản:
1.	Khởi tạo:
 
◦	Khởi tạo bộ sinh số ngẫu nhiên (srand(time(0))).
◦	Cấu hình console (đặt tiêu đề, ẩn con trỏ nháy).
◦	Khởi tạo các đối tượng CONRAN và FOOD.
◦	Đặt điểm số ban đầu (score = 0) và tốc độ game (gameSpeed).
◦	Vẽ giao diện ban đầu (khung viền, hướng dẫn, điểm số, độ dài).
◦	Tải điểm cao từ tệp (highscore.txt).
◦	Tạo và vẽ mồi đầu tiên.
2.	Vòng lặp Game Chính (while (!gameOver)): Đây là trái tim của trò chơi, lặp đi lặp lại cho đến khi biến gameOver được đặt thành true. Mỗi lần lặp tương ứng với một "frame"của game.
→ Xử lý Input: Kiểm tra xem có phím nào được nhấn không (_kbhit()). Nếu có, đọc mã phím (_getch()) và cập nhật hướng di chuyển của rắn thông qua snake.SetDirection() nếu là phím mũi tên, hoặc đặt gameOver = true nếu là phím ESC.
→ Cập nhật Trạng thái:
-	Lưu lại vị trí đuôi rắn và độ dài hiện tại trước khi di chuyển (oldTailPosition,
oldLength).
-	Gọi snake.Move() để rắn di chuyển một bước.
-	Kiểm tra va chạm với tường (snake.CheckWallCollision()) và tự cắn thân (snake.CheckSelfCollision()). Nếu có va chạm, đặt gameOver = true.
-	Nếu game chưa kết thúc, kiểm tra xem đầu rắn có ăn mồi không (snake.GetHead()
== food.position). Nếu có: gọi snake.Grow(), tăng score, giảm gameSpeed (tăng tốc), đánh dấu mồi đã ăn, tạo mồi mới (food.Generate()) và vẽ mồi mới ngay lập tức (food.Draw()).
→ Vẽ lại Màn hình (Tối ưu): Chỉ thực hiện khi game chưa kết thúc (!gameOver).
-	Nếu rắn không dài ra trong bước di chuyển này (snake.GetLength() == oldLength), in khoảng trắng tại oldTailPosition để xóa dấu vết đuôi cũ.
-	Gọi snake.Draw() để in đầu và thân rắn ở vị trí mới.
-	Cập nhật hiển thị điểm số, độ dài, và điểm cao bằng các hàm tương ứng (DrawScore, DrawLength, SaveHighScore).
→ Điều khiển Tốc độ: Nếu game chưa kết thúc, tạm dừng chương trình một khoảng thời gian bằng Sleep(gameSpeed).
3.	Kết thúc Game:
◦	Sau khi vòng lặp game kết thúc (gameOver là true), hiển thị con trỏ nháy trở lại (ShowConsoleCursor(true)).
 
◦	Gọi DisplayGameOver(score) để xóa màn hình, hiển thị thông báo Game Over và điểm số cuối cùng, sau đó chờ người chơi nhấn phím.
◦	Thêm một lệnh _getch() cuối cùng trước khi return 0; để giữ cửa sổ console không đóng ngay lập tức sau khi màn hình Game Over biến mất (khi người chơi nhấn phím trong DisplayGameOver).

5.	Các Hàm Tiện Ích Khác
Ngoài các lớp và cấu trúc chính, chương trình còn sử dụng một số hàm tiện ích:

•	gotoxy(int x, int y): Sử dụng Windows API để di chuyển con trỏ console đến tọa độ (x, y) trước khi in.
•	ShowConsoleCursor(bool show): Sử dụng Windows API để ẩn hoặc hiện con trỏ nháy mặc định của console.
•	DrawBorder(): Vẽ khung viền khu vực chơi bằng ký tự #.
•	DrawScore(int score), DrawLength(size_t length), DrawInstructions(): Các hàm hiển thị thông tin game và hướng dẫn chơi ở khu vực bên phải.
•	DisplayGameOver(int score): Xóa màn hình, vẽ lại viền, và hiển thị thông báo Game Over và điểm số cuối cùng ở giữa khu vực chơi.
•	LoadHighScore() / SaveHighScore(int score): Các hàm xử lý đọc/ghi điểm cao vào tệp highscore.txt bằng fstream.

6.	Kết Luận
Đồ án Game Snake này đã được xây dựng dựa trên các nguyên lý lập trình hướng đối tượng cơ bản, tổ chức code thành các thành phần logic (CONRAN, FOOD). Việc quản lý trạng thái game thông qua vòng lặp chính và cơ chế cập nhật màn hình tối ưu giúp trò chơi chạy mượt mà trên console. Các tính năng phụ trợ như tính điểm, tăng tốc độ, và lưu điểm cao hoàn thiện trải nghiệm chơi. Cấu trúc này dễ mở rộng nếu muốn thêm các tính năng phức tạp hơn trong tương lai.
