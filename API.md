> Chúng tôi sử dụng Wrapper để bao bọc các yêu cầu. Để tiện cho trình bài chúng tôi sẽ gọi restful là API.
- Bộ core xử lý API và Graphql là một.
- Chỉ khác nhau định dạng trả về. Riêng graphql chỉ trả về status code là 200.
- Tuy vậy nếu yêu cầu grap gặp lỗi chúng tôi sẽ trả về kèm theo mã lỗi.

### Response
| Graphql        | API  | Nơi Xuất Hiện |
|----------------|------|---------------|
| `OK`           | 200  | Thành Công    |
| `BAD_REQUEST`  | 400  | Lỗi Form      |
| `UNAUTHORIZED` | 401  | Đăng Nhập     |
| `FORBIDDEN`    | 403  | Phân Quyền    |
| `NOT_FOUND`    | 404  | Không Thấy    |

- `BAD_REQUEST` có thể bao gồm: thiếu dữ liệu, không chính xác.
- `UNAUTHORIZED` xảy ra khi truy cập vào 1 request yêu cầu đăng nhập.
- `FORBIDDEN` xảy ra khi người đăng nhập không đủ quyền yêu cầu request.
- `NOT_FOUND` xảy ra khi truy cập vào 1 tài nguyên không tồn tại.

### Notify
> Chúng tôi hỗ trợ Notify qua API và Graphql.
#### Restful API
Mọi Response trả về đều có format:

```typescript
interface IResponseJson {
    code: number
    data: any
    msg?: string
}
```
- Tuỳ vào `code` tả về. Bạn có thể handle tự động thông báo. Hiện tại nếu thông báo từ server chúng tôi sẽ trả về `code = 1`. Bạn có thể xem thêm tại [`NotifyResponse`](https://github.com/dnstylish/foodmix-type/blob/master/src/shared/response.ts).
- Cách này chỉ phù hợp với một client duy nhất. Không thể đồng bộ thông báo trên mọi tài khoản.

#### GraphQL
> Chúng tôi sử dụng Subscription(Realtime) để tạo ra các đăng ký thông báo trên mỗi tài khoản.
```graphql
type Notify {
    user: String! # _id
    error: Boolean
    msg: String!
}
```
- Bạn có thể subscription notify để lấy thông báo. Chúng sẽ tự động phát hiện user hiện tại.
- Thông báo sẽ đồng bộ trên mọi thiết bị đăng nhập cùng một tài khoản.