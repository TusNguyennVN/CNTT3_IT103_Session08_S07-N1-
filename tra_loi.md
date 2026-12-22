| Đo | Trước khi sửa | Sau khi sửa |
|---|---|---|
| Bề rộng `main` | 960 px | 351.35px |
| Bề rộng khung đặt lịch tính đến viền | 1012 px | 351 px |
| Mép phải khung đặt lịch (lề trái của nó cộng bề rộng tính đến viền) so với mép màn hình 390 px | 1012px | 370.5px |
| Có phải kéo ngang mới đọc hết trang | Có | Không |
| `font-size` của `h1` ở cỡ Trung bình / cỡ Lớn | 30px / 30px | 30px / 37.5px |

1. Vì sao khung đặt lịch rộng 100% mà vẫn tràn?
Mặc định box-sizing là content-box, nên width: 100% chỉ tính phần nội dung, chưa cộng đệm và viền (padding: 24px và border: 2px mỗi bên, cộng thêm 52 px). Do đó bề rộng thực tế thành 100% + 52 px, vượt quá main và bị tràn ngang; thêm * { box-sizing: border-box; } sẽ gộp cả đệm và viền vào width: 100% 

2. Vì sao đệm, viền giữ px vẫn ổn khi chữ lớn theo cài đặt?
Người dùng tăng cỡ chữ là để dễ đọc, không cần đệm hay viền phình to theo. Giữ px cho đệm, viền giúp khung gọn gàng và không ép hẹp vùng chứa chữ trên màn hình nhỏ (390 px), trong khi chữ dùng rem vẫn phóng to đúng cài đặt