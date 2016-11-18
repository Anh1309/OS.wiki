Wistia là một trang web hỗ trợ upload và xử lí video, sau đó mang video đó đi nhúng vào các trang phim, chia sẻ blog hoặc mạng xã hội (và thường dành cho Dev, tài liệu hướng dẫn đầy đủ dễ hiểu). Tuy nhiên nó có một số API có thể áp dụng vào dự án hiện tại:
- Upoad Video từ 1 URL cho trước, hoặc upload từ file.
- Trích ảnh từ video tại 1 thời điểm nào đó.

Ứng dụng vào dự án: 
- Từ Video API của Microsoft lấy được khung thời gian 1 khuôn mặt xuất hiện.
- Upload video kết quả từ Microsoft (chỉ lưu trữ 24h) sang Wistia bằng API upload.
- Trích asset informations từ video mới uplaod thông qua hashed_id trong json trả về, lấy ra asset URL.
- Từ asset URL sử dụng get request với param **video_still_time** để trích ảnh tại giây thứ nào đó của Video.
- Từ ảnh trả về sử dụng FaceAPI của Microsoft để so sánh với CSDL đã có.
