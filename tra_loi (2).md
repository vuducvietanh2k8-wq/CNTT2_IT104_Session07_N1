| Đo | Trước khi sửa | Sau khi sửa |
|---|---|---|
| Bề rộng `main` | 960 px | 351 px (90% của 390 px) |
| Bề rộng khung đặt lịch tính đến viền | 1012 px (960 + 2×24 + 2×2) | 351 px |
| Mép phải khung đặt lịch (lề trái của nó cộng bề rộng tính đến viền) so với mép màn hình 390 px | 1012 px (lệch +622 px so với 390 px) | 370,5 px (cách mép phải 19,5 px) |
| Có phải kéo ngang mới đọc hết trang | Có | Không |
| `font-size` của `h1` ở cỡ Trung bình / cỡ Lớn | 30 px / 30 px | 30 px (1,875rem) / lớn hơn theo cài đặt (vd. 37,5 px nếu gốc 20 px) |

- **Vì sao khung đặt lịch rộng 100% mà vẫn tràn:** Mặc định `box-sizing` là `content-box`, nên `width: 100%` chỉ áp cho vùng nội dung; `padding: 24px` (mỗi bên 24 px) và `border: 2px` (mỗi bên 2 px) bị cộng thêm ra ngoài, làm khung rộng hơn phần tử cha và kéo `main` (960 px) tràn khỏi màn hình 390 px.
- **Vì sao đệm, viền giữ `px` vẫn ổn khi chữ lớn theo cài đặt:** `rem` bám theo cỡ chữ gốc của trình duyệt nên chữ vẫn phóng to đúng ý người dùng, còn `padding`, `margin` và `border` giữ `px` giúp khung, viền và khoảng cách không phình quá mức làm vỡ bố cục hay gây cuộn ngang trên màn hình hẹp.