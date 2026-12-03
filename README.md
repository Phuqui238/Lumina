# Lumina — Ứng dụng đọc tiểu thuyết trực tuyến

![React Native](https://img.shields.io/badge/React_Native-0.81.5-61DAFB?logo=react)
![Expo](https://img.shields.io/badge/Expo-54-000020?logo=expo)
![Express](https://img.shields.io/badge/Express-5.2.1-000000?logo=express)
![MySQL](https://img.shields.io/badge/Database-MySQL-4479A1?logo=mysql)

Lumina là ứng dụng đọc tiểu thuyết trực tuyến được xây dựng theo mô hình client–server. Ứng dụng di động dùng React Native và Expo; backend cung cấp REST API bằng Express; dữ liệu được lưu trong MySQL. Người dùng có thể khám phá truyện, đọc chương và sử dụng các chức năng thư viện, tài khoản, tác giả hoặc quản trị tương ứng với vai trò.

## Tính năng chính

- **Khám phá truyện:** trang chủ khách và độc giả, danh sách thể loại, truyện mới nhất, truyện xem nhiều, tìm kiếm và lọc truyện.
- **Thông tin và đọc truyện:** xem chi tiết truyện, danh sách chương, nội dung chương; backend ghi nhận lượt xem. Có trạng thái yêu cầu mua truyện hoặc VIP khi chương bị giới hạn.
- **Tài khoản:** đăng ký, đăng nhập, đặt lại mật khẩu, xem/cập nhật hồ sơ và đổi mật khẩu.
- **Thư viện và hoạt động đọc:** thêm/xóa truyện khỏi thư viện, lưu dấu trang/vị trí đọc, xem lịch sử đọc.
- **Tương tác:** bình luận và đánh giá truyện; xem thông báo và số thông báo chưa đọc.
- **Tác giả:** xem truyện và thống kê của tác giả; tạo/cập nhật truyện, thêm/cập nhật/xóa chương; gửi yêu cầu cấp quyền tác giả.
- **Quản trị:** xem thống kê, quản lý người dùng, duyệt trạng thái truyện và xử lý yêu cầu tác giả, nạp xu, VIP, rút xu.
- **Giao dịch trong ứng dụng:** API hỗ trợ mua truyện, yêu cầu nạp xu, mua/yêu cầu VIP và yêu cầu rút xu.

## Công nghệ sử dụng

### Frontend

- **React Native** `0.81.5`, **React** `19.1.0`, **React DOM** `19.1.0`
- **Expo** `~54.0.33`, `expo-status-bar` `~3.0.9`
- **React Navigation**: `@react-navigation/native` `^7.2.4`, `@react-navigation/native-stack` `^7.15.1`, `@react-navigation/bottom-tabs` `^7.16.0`
- **Redux Toolkit** `^2.11.2`, **React Redux** `^9.2.0`, **Redux** `^5.0.1`
- **Axios** `^1.16.1`
- Các thư viện đi kèm: `react-native-gesture-handler` `~2.28.0`, `react-native-reanimated` `~4.1.1`, `react-native-safe-area-context` `~5.6.0`, `react-native-screens` `~4.16.0`, `react-native-web` `^0.21.0`, `react-native-worklets` `0.5.1`

### Backend và cơ sở dữ liệu

- **Node.js** chạy backend JavaScript (phiên bản Node.js không được khai báo trong manifest).
- **Express** `^5.2.1`, **CORS** `^2.8.6`, **mysql2** `^3.22.3`
- **MySQL** — schema và dữ liệu mẫu nằm trong tệp SQL của dự án.

## Cấu trúc dự án

```text
Lumina/
├── lumina-frontend/
│   ├── assets/                       # Icon, splash screen
│   ├── src/
│   │   ├── components/               # Thành phần giao diện dùng chung
│   │   ├── config/                   # API URL và Axios
│   │   ├── navigation/               # Điều hướng khách và người dùng
│   │   ├── redux_thunk/              # Store và các Redux slices
│   │   ├── screens/
│   │   │   ├── admin/                # Màn hình quản trị
│   │   │   ├── author/               # Màn hình tác giả
│   │   │   ├── guest/                # Màn hình khách, đăng nhập và đọc truyện
│   │   │   └── reader/               # Màn hình độc giả
│   │   ├── services/
│   │   ├── styles/
│   │   └── utils/
│   ├── App.js
│   ├── app.json
│   └── package.json
├── lumina-backend/
│   ├── api.js                        # Express REST API và cấu hình MySQL
│   └── package.json
├── mysql/
│   └── du_lieu_app_doc_truyen.sql    # Tạo schema và dữ liệu mẫu
└── README.md
```

Các Redux slices trong `src/redux_thunk/` gồm `AuthSlice`, `StorySlice`, `LibrarySlice`, `UserSlice`, `ActorSlice` và `AdminSlice`; `Store.js` đăng ký chúng vào Redux store. Trong `screens/`, các màn hình chính gồm `HomeGuestScreen`, `HomeScreen`, `SearchScreen`, `StoryDetailScreen`, `ChapterReadScreen`, `LibraryScreen`, `ProfileScreen`, `AuthorDashboardScreen`, `AddChapterScreen` và `AdminDashboardScreen`, cùng các màn hình tài khoản, lịch sử và thông báo.

## Cài đặt và chạy ứng dụng

### Yêu cầu

- Node.js và npm
- MySQL Server (có thể dùng MySQL Workbench)
- Expo Go trên thiết bị hoặc Android/iOS simulator nếu muốn chạy trên thiết bị di động

### 1. Cấu hình cơ sở dữ liệu MySQL

1. Khởi động MySQL Server.
2. Mở `mysql/du_lieu_app_doc_truyen.sql` trong MySQL Workbench, kết nối tới máy chủ local và thực thi script.
   - Có thể thay bằng MySQL CLI trên Windows:

     ```bat
     mysql -u root -p < mysql\du_lieu_app_doc_truyen.sql
     ```

3. Backend kết nối tới cơ sở dữ liệu `AppDocTruyen` trên `localhost:3306`. Cập nhật các trường kết nối (`host`, `port`, `user`, `password`, `database`) trong `lumina-backend/api.js` cho phù hợp với môi trường của bạn. Không dùng hoặc chia sẻ mật khẩu cá nhân của môi trường phát triển.

> **Cảnh báo dữ liệu:** script SQL bắt đầu bằng `DROP DATABASE IF EXISTS AppDocTruyen;`, tức là xóa cơ sở dữ liệu cùng tên trước khi tạo lại. Sao lưu dữ liệu hiện có và chỉ chạy script khi bạn chấp nhận thao tác làm mới toàn bộ database này.

### 2. Cài và chạy backend

Mở terminal tại thư mục backend:

```bat
cd lumina-backend
npm install
node api.js
```

Khi kết nối MySQL thành công, API lắng nghe trên cổng `5555` và bind tới `0.0.0.0`. Giữ terminal này mở trong khi chạy ứng dụng.

### 3. Cấu hình và khởi chạy frontend

Frontend lấy địa chỉ REST API từ `lumina-frontend/src/config/api.js`. Giá trị hiện tại là một địa chỉ IP LAN cố định; hãy thay bằng địa chỉ mà thiết bị hoặc simulator có thể truy cập, với đường dẫn `/api` và cổng backend `5555`. Ví dụ:

```js
export const API_URL = 'http://<dia-chi-may-chay-backend>:5555/api';
```

Trong terminal thứ hai, cài dependencies và khởi chạy Expo:

```bat
cd lumina-frontend
npm install
npm start
```

Sau đó dùng Expo Go quét mã QR hoặc chọn một lệnh tương ứng:

```bat
npm run android
npm run ios
npm run web
```

Các script `ios` và `android` gọi Expo CLI; để chạy được trên thiết bị/simulator, cần có môi trường tương ứng. Khi sử dụng thiết bị thật, điện thoại và máy chạy backend cần truy cập được cùng mạng LAN; không dùng `localhost` làm địa chỉ backend trên điện thoại.

## Đóng góp cá nhân — Dự án nhóm

Lumina là **dự án được thực hiện theo nhóm**. Phần việc cá nhân tôi đảm nhiệm:

> **Phần đóng góp của tôi:** Thiết kế giao diện màn hình đọc truyện, trang chủ và kết nối API xác thực người dùng.

## API tiêu biểu

Backend định nghĩa REST API trong `lumina-backend/api.js`. Một số nhóm endpoint chính:

| Nhóm chức năng | Endpoint tiêu biểu |
|---|---|
| Tài khoản | `POST /api/register`, `POST /api/login`, `POST /api/reset-password`, `GET /api/users/:id` |
| Khám phá và đọc truyện | `GET /api/categories`, `GET /api/stories`, `GET /api/stories/search`, `GET /api/stories/:id`, `GET /api/stories/:storyId/chapters`, `GET /api/chapters/:id` |
| Thư viện và tương tác | `/api/library`, `/api/bookmarks`, `/api/comments`, `/api/history/:userId` |
| Tác giả | `/api/author/stories/:userId`, `/api/author/:id/stats`, `POST /api/stories`, `POST /api/stories/:storyId/chapters` |
| Quản trị | `/api/admin/stats`, `/api/admin/stories`, `/api/admin/users`, cùng các endpoint duyệt yêu cầu giao dịch |

Các đường dẫn trên dùng chung tiền tố `http://<host>:5555/api`; phương thức HTTP cụ thể phụ thuộc vào thao tác.
