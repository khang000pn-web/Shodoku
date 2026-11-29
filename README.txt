BUILD SUDOKU APK TREN GITHUB (DUNG DIEN THOAI)

1. Tao repository GitHub moi (Public hoac Private), ten: SudokuAPKBuilder.
2. Upload 2 file trong package này: source.zip và thư mục .github/workflows/build.yml.
   Lưu ý GitHub upload file trên web: mở repository > Add file > Upload files.
   Bạn có thể upload source.zip trước. Để thêm workflow, tạo file mới theo đường dẫn:
   .github/workflows/build.yml và dán nội dung build.yml từ package này.
3. Vào tab Actions > Build Sudoku APK > Run workflow.
4. Chờ build hoàn tất (màu xanh). Mở lượt chạy vừa xong, xuống Artifacts tải Sudoku-debug-apk.
5. Giải nén artifact, cài app-debug.apk trên Android.

Nếu GitHub hỏi xác nhận Actions, bật workflow cho repository.
