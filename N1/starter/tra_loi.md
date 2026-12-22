| Đo | Trước khi sửa | Sau khi sửa |
| --- | --- | --- |
| Bề rộng main | 960 px | 351 px |
| Bề rộng khung đặt lịch tính đến viền | 1012 px | 351 px |
| Mép phải khung đặt lịch (lề trái của nó cộng bề rộng tính đến viền) so với mép màn hình 390 px | 1012 px (vượt mép 622 px) | 370.5 px (cách mép phải 19.5 px) |
| Có phải kéo ngang mới đọc hết trang | Có | Không |
| font-size của h1 ở cỡ Trung bình / cỡ Lớn | 30 px / 30 px | 30 px / 37.5 px |

1. **Vì sao khung đặt lịch rộng 100% mà vẫn tràn:** Vì `100%` được tính theo bề rộng của phần tử cha (`main`). Trước khi sửa, `main` bị khóa cứng ở `960 px` (lớn hơn màn hình `390 px`), đồng thời `box-sizing` mặc định là `content-box` nên `padding: 24px` (48 px) và `border: 2px` (4 px) bị cộng thêm ra ngoài khiến khung đặt lịch phình lên `1012 px` và tràn khỏi màn hình.
2. **Vì sao đệm, viền giữ px vẫn ổn khi chữ lớn theo cài đặt:** Đơn vị `rem` giúp chữ tự động phóng to theo cỡ chữ gốc của trình duyệt để dễ đọc hơn, còn `padding` và `border` giữ bằng `px` giúp độ dày viền và khoảng đệm xung quanh nội dung luôn ổn định, không bị phình to quá mức làm vỡ bố cục trên màn hình nhỏ.