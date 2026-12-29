# Claude Code in Blender

Chat với Claude Code ngay trong Blender. Mỗi file .blend có cuộc chat riêng, mở nhiều Blender cùng lúc cũng không lẫn nhau.

> Addon cộng đồng, không phải sản phẩm chính thức của Anthropic hay Blender.

## Cần có trước

- **Blender 5.0** trở lên. Addon mới được thử trên Windows.
- **[Claude Code](https://code.claude.com/docs)** đã cài trên máy. Có extension Claude Code trong VS Code cũng được.
- Một tài khoản Claude dùng được Claude Code, hoặc tài khoản API của Anthropic.

## Cài đặt (làm một lần)

**1. Gỡ bản cũ, nếu từng cài addon này từ file zip**

Vào **Edit > Preferences > Add-ons**, tìm `Claude`, bấm **Uninstall**, rồi khởi động lại Blender. Hai bản cùng bật sẽ xung đột. Chat đã lưu trong file .blend vẫn còn.

**2. Cho Blender lên mạng**

Vào **Preferences > System**, bật **Allow Online Access**.

**3. Thêm địa chỉ tải**

1. Vào **Preferences > Get Extensions**, bấm **Repositories** ở góc trên bên phải.
2. Bấm **+**, chọn **Add Remote Repository**.
3. Dán địa chỉ này vào ô **URL**:

   ```
   https://r1chdy.github.io/claude-blender/index.json
   ```

4. Bật **Check for Updates on Startup**, rồi xác nhận.

**4. Cài addon**

Vẫn ở **Get Extensions**, tìm `Claude Code in Blender`, bấm **Install**.

## Bắt đầu dùng

1. Bấm nút **Claude** trên thanh trên cùng, hoặc nhấn **Ctrl+Alt+C**.
2. Nếu khung chat báo chưa đăng nhập, bấm **Log in** và làm theo trình duyệt.
3. Gõ yêu cầu rồi nhấn **Enter**. **Shift+Enter** để xuống dòng.

Mặc định, Claude hỏi trước khi chạy code trong Blender: chọn **Allow**, **Always** hoặc **Deny**. Mỗi lần chạy là một bước Undo, nên có thể bấm **Ctrl+Z** để quay lại.

## Cập nhật

Khi có bản mới, vào **Preferences > Get Extensions** và bấm **Update** ở addon này. Nên cập nhật lúc Claude không đang làm việc.

Không thấy bản mới? Bấm mũi tên ở góc trên bên phải của **Get Extensions**, chọn **Refresh Remote**.

## Gặp lỗi

| Hiện tượng | Cách xử lý |
|---|---|
| Không tìm thấy addon trong Get Extensions | Kiểm tra **Allow Online Access** đã bật và địa chỉ đã dán đúng, rồi chọn **Refresh Remote**. |
| Báo không tìm thấy Claude Code | Cài Claude Code rồi mở lại Blender. Nếu vẫn báo, chỉ đường dẫn tới `claude.exe` trong Preferences của addon. |
| Không thấy model mới (ví dụ Opus 5.6) | Claude Code trên máy đang cũ. Mở PowerShell, chạy `claude update`; nếu dùng extension trong VS Code thì cập nhật extension. Sau đó khởi động lại Blender. |
| Vẫn không thấy sau khi cập nhật | Trong Preferences của addon, xóa trống ô **Claude Code Executable** để addon tự chọn bản mới nhất. |
| "Fast mode unavailable" | Chỉ là chế độ trả lời nhanh không dùng được, không ảnh hưởng tới việc chọn model. |
| Kẹt ở "Waiting" | Claude đang chờ một thao tác dở trong Blender. Làm xong hoặc nhấn **Esc**, hoặc bấm **Run now** trên khung chat. |
| Không gõ được tiếng Việt | Dùng UniKey, EVKey hoặc OpenKey. Bộ gõ Telex có sẵn của Windows 11 chưa được hỗ trợ. |

## Giấy phép

[GPL-3.0-or-later](LICENSE). Mã nguồn Python nằm trong file zip.
