# Anime3D-Chill — Tài liệu tổng quan codebase và cách triển khai feature

> Tài liệu này tổng hợp lại toàn bộ bức tranh của dự án dựa trên code hiện tại trong repository và các tài liệu đã có trong folder `document/`.
> Mục tiêu là giúp một developer mới có thể:
>
> 1. Hiểu hệ thống đang được tổ chức như thế nào.
> 2. Biết luồng dữ liệu của từng phần quan trọng.
> 3. Biết feature nào đã có, feature nào mới ở mức kế hoạch.
> 4. Biết cách thêm một feature mới theo đúng pattern của dự án.

---

## 1. Dự án này là gì?

Anime3D-Chill là một **monorepo** gồm 3 ứng dụng chính:

- **client**: website người dùng để xem anime/phim.
- **admin**: trang quản trị cho admin.
- **server**: backend Express API.

Điểm quan trọng của dự án là:

- **không tự quản lý full movie catalog trong database**;
- backend sẽ **proxy dữ liệu phim từ KKPhim / phimapi.com**;
- dữ liệu nội bộ chỉ lưu những phần thuộc hệ thống riêng như:
  - user,
  - refresh token,
  - favorites,
  - watch history,
  - movie views,
  - comments.

Nói ngắn gọn:

- **movie content** đến từ upstream API;
- **user state + business data** nằm ở database nội bộ.

---

## 2. Kiến trúc tổng thể

```text
Browser (Client/Admin)
        |
        v
React + React Router + TanStack Query + Zustand
        |
        v
Express API (/api/v1)
        |
        +--> MySQL (users, tokens, favorites, history, views, comments)
        |
        +--> Redis (cache, fallback sang memory cache nếu Redis down)
        |
        +--> KKPhim / phimapi.com (movie catalog, detail, episodes)
```

### 2.1 Vai trò từng app

#### Client
Phục vụ người dùng cuối:
- Trang chủ
- Danh sách phim
- Chi tiết phim
- Player
- Tìm kiếm
- Đăng nhập / đăng ký
- Trang cá nhân
- Favorites / history
- Comments
- Continue watching
- Trending / ranking

#### Admin
Phục vụ quản trị viên:
- Login admin
- Dashboard thống kê
- User management

#### Server
Đóng vai trò trung tâm:
- xác thực JWT,
- lưu dữ liệu user,
- ghi analytics,
- proxy movie API,
- cache dữ liệu,
- expose REST API cho client/admin.

---

## 3. Cấu trúc thư mục thực tế

## Root

- `package.json`: khai báo npm workspaces cho `client`, `server`, `admin`.
- `turbo.json`: pipeline của Turborepo.
- `docker-compose.yml`: môi trường development.
- `docker-compose.prod.yml`: môi trường production.
- `document/`: toàn bộ tài liệu theo phase/day.

## Client

- `client/src/App.jsx`: định nghĩa route chính.
- `client/src/main.jsx`: mount app + providers.
- `client/src/api/`: axios config và API wrappers.
- `client/src/hooks/`: hook cho auth, movies, player, comments.
- `client/src/store/`: Zustand stores.
- `client/src/components/`: layout, home, movie, ui, common.
- `client/src/pages/`: các page route-level.
- `client/src/services/`: watch progress, guest session.

## Admin

- `admin/src/App.jsx`: admin routes.
- `admin/src/pages/Dashboard.jsx`: thống kê.
- `admin/src/pages/UserManagement.jsx`: quản lý người dùng.

## Server

- `server/src/index.js`: entry point của backend.
- `server/src/config/`: env, database, redis, swagger.
- `server/src/routes/v1/`: API versioning.
- `server/src/controllers/`: request handlers.
- `server/src/services/`: auth service, KKPhim service, transformer.
- `server/src/models/`: Sequelize models + associations.
- `server/src/middleware/`: auth, validate, error handler, requestId, rate limit.
- `server/src/validators/`: express-validator rules.
- `server/src/jobs/`: cron jobs.
- `server/tests/`: unit + integration tests.

---

## 4. Monorepo và cách chạy

### 4.1 Root workspace
File `package.json` ở root dùng npm workspaces:

- workspace `client`
- workspace `server`
- workspace `admin`

Scripts chính:

```bash
npm run dev
npm run build
npm run lint
npm run clean
npm run client:dev
npm run server:dev
npm run admin:dev
```

### 4.2 Docker Compose
File `docker-compose.yml` khởi động:

- MySQL 8
- Redis 7
- Server ở port `5000`
- Client ở port `3000`
- Admin ở port `3001`

Đây là cách dễ nhất để chạy toàn bộ dự án vì không cần cài MySQL/Redis thủ công.

### 4.3 Yêu cầu môi trường

- Node.js >= 20
- npm >= 10
- Docker + Docker Compose nếu chạy container

---

## 5. Backend khởi động như thế nào?

File trung tâm là `server/src/index.js`.

Luồng boot chính:

1. Load config môi trường.
2. Khởi tạo Express app.
3. Gắn middleware chung:
   - requestId
   - helmet
   - cors
   - body parser
   - cookie parser
4. Gắn request logging bằng Pino.
5. Mount Swagger ở `/api-docs`.
6. Mount health endpoints:
   - `/api/v1/health`
   - `/api/v1/ready`
7. Mount toàn bộ router `/api/v1`.
8. Kết nối database.
9. Sync models.
10. Seed user ở môi trường dev.
11. Kết nối Redis.
12. Start cron jobs.
13. Listen HTTP server.

### 5.1 Các middleware nền tảng

#### `requestId`
Mỗi request được gắn một ID để log và trace dễ hơn.

#### `helmet`
Thêm security headers cơ bản.

#### `cors`
Cho phép nhiều origin từ biến `CLIENT_URL`.

#### `cookie-parser`
Dùng để đọc refresh token từ cookie.

#### request logging
Mỗi request log ra:
- requestId
- method
- url
- statusCode
- duration

### 5.2 Health check

- `/api/v1/health`: trả về trạng thái tổng quát.
- `/api/v1/ready`: kiểm tra readiness của database + redis.

Đây là nền tảng quan trọng để deploy Docker hoặc triển khai health probes.

---

## 6. Dữ liệu nội bộ đang được lưu trong database

Các model hiện có trong `server/src/models/`:

- `User`
- `RefreshToken`
- `Favorite`
- `WatchHistory`
- `MovieView`
- `Comment`

### 6.1 Associations
Được định nghĩa trong `server/src/models/index.js`.

Các quan hệ chính:

- User hasMany RefreshToken
- User hasMany Favorite
- User hasMany WatchHistory
- User hasMany MovieView
- User hasMany Comment
- Comment hasMany Comment (replies 1 cấp)

### 6.2 Ý nghĩa từng bảng

#### User
Lưu thông tin tài khoản, role, avatar, trạng thái hoạt động, login attempts.

#### RefreshToken
Lưu refresh token đã hash, phục vụ token rotation và logout nhiều thiết bị.

#### Favorite
Lưu phim yêu thích theo user.

#### WatchHistory
Lưu tiến độ xem và lịch sử xem theo user.

#### MovieView
Lưu lượt xem để phục vụ analytics và trending.

#### Comment
Lưu bình luận theo `movieSlug`, hỗ trợ reply 1 cấp.

---

## 7. Auth flow hoạt động như thế nào?

Auth là một trong những phần hoàn thiện nhất của dự án.

### 7.1 Route auth
Nhóm route trong `server/src/routes/v1/authRoutes.js` gồm:

- `POST /api/v1/auth/register`
- `POST /api/v1/auth/login`
- `POST /api/v1/auth/refresh`
- `POST /api/v1/auth/logout`
- `POST /api/v1/auth/logout-all`
- `GET /api/v1/auth/me`

### 7.2 Controller và service

- Controller: `server/src/controllers/authController.js`
- Business logic: `server/src/services/authService.js`

Pattern ở đây là:

- **controller mỏng**: chỉ nhận request/response.
- **service xử lý logic chính**: validate business rule, tạo token, revoke token.

### 7.3 Chiến lược token

- **Access token**: trả về cho frontend, gắn vào Bearer header.
- **Refresh token**: lưu trong cookie HttpOnly.

### 7.4 Refresh token rotation
Khi gọi `/auth/refresh`:

1. backend tìm refresh token tương ứng trong DB,
2. so sánh với hash,
3. revoke token cũ,
4. tạo token mới,
5. set cookie mới,
6. trả về access token mới.

Điều này giúp an toàn hơn so với refresh token cố định lâu dài.

### 7.5 Bảo mật đã có

- hash password,
- refresh token hash trong DB,
- account lockout sau nhiều lần login fail,
- logout current device,
- logout all devices,
- auth middleware,
- authorize middleware theo role.

### 7.6 Frontend auth flow
Client xử lý auth qua:

- `client/src/store/authStore.js`
- `client/src/hooks/useAuth.js`
- `client/src/api/axiosConfig.js`

Luồng chính:

1. Login thành công → lưu `user` + `accessToken` vào Zustand.
2. Gắn cờ `hasSession` trong localStorage.
3. Khi reload app:
   - nếu có `hasSession`, hook `useAuth()` sẽ thử refresh nếu chưa có access token,
   - sau đó gọi `/auth/me` để restore user state.
4. Nếu access token hết hạn, axios interceptor tự gọi `/auth/refresh`.
5. Nếu refresh fail, store bị clear.

### 7.7 Protected route

- Client user route được bảo vệ bằng `client/src/components/ui/ProtectedRoute.jsx`.
- Admin route được kiểm tra thêm `user.role === 'admin'` trong `admin/src/App.jsx`.

---

## 8. Movie data flow: vì sao backend phải proxy KKPhim?

Movie catalog không nằm trong MySQL của hệ thống.

Backend gọi upstream thông qua:

- `server/src/services/kkphimService.js`
- `server/src/services/kkphimTransformer.js`

### 8.1 Lý do phải proxy

1. tránh để frontend phụ thuộc trực tiếp vào API bên ngoài,
2. tránh vấn đề CORS,
3. có thể cache dữ liệu,
4. chuẩn hóa response cho frontend,
5. xử lý retry / fallback / circuit breaker tập trung ở backend.

### 8.2 Movie routes hiện có

Nhóm route movie nằm ở `server/src/routes/v1/movieRoutes.js`.

Các endpoint chính:

- `GET /api/v1/movies/new`
- `GET /api/v1/movies/all`
- `GET /api/v1/movies/list/:slug`
- `GET /api/v1/movies/detail/:slug`
- `GET /api/v1/movies/genre/:slug`
- `GET /api/v1/movies/country/:slug`
- `GET /api/v1/movies/year/:year`
- `GET /api/v1/movies/search`
- `GET /api/v1/movies/genres`
- `GET /api/v1/movies/countries`
- `POST /api/v1/movies/view`
- `GET /api/v1/movies/trending`

### 8.3 Controller movie
File `server/src/controllers/movieController.js` là lớp trung gian giữa route và service.

Vai trò của controller:

- đọc params/query,
- validate input,
- gọi `kkphimService`,
- format response bằng `sendSuccess`.

### 8.4 Trending không đến từ upstream
Trending là dữ liệu nội bộ.

Cách hoạt động:

1. user mở trang detail / player → client gọi `recordView`,
2. backend ghi `MovieView`,
3. dữ liệu được aggregate,
4. cache kết quả trending,
5. khi cần hiển thị top phim, backend enrich thêm metadata bằng cách gọi detail từ KKPhim.

Tức là:

- **số liệu trending** là dữ liệu local,
- **thông tin movie card** được lấy thêm từ upstream.

---

## 9. Cache strategy hiện tại

Cache helper nằm ở `server/src/utils/cache.js`.

### 9.1 Ưu tiên Redis
Nếu Redis hoạt động:
- đọc cache từ Redis,
- ghi cache vào Redis.

### 9.2 Fallback memory cache
Nếu Redis lỗi, backend fallback sang in-memory cache.

Điều này đặc biệt hữu ích ở môi trường dev hoặc khi Redis có sự cố ngắn hạn.

### 9.3 TTL theo loại dữ liệu
Dựa trên code và tài liệu hiện có, các loại dữ liệu có stale time khác nhau, ví dụ:

- phim mới: ngắn hơn,
- detail: dài hơn,
- search: ngắn,
- trending: khoảng 15 phút.

### 9.4 Tác dụng thực tế
Cache giúp:
- giảm số lần gọi KKPhim,
- giảm latency,
- tăng độ ổn định khi upstream chập chờn.

---

## 10. Cron jobs đang chạy gì?

Cron jobs được đăng ký ở `server/src/jobs/index.js`.

Hiện có 3 job chính:

1. `cleanExpiredTokens`
   - chạy hàng ngày lúc 3:00 AM.
2. `updateTrending`
   - chạy mỗi 15 phút.
3. `cleanOldHistory`
   - chạy Chủ nhật 4:00 AM.

Ngoài ra `updateTrending()` còn được gọi ngay khi app boot để có dữ liệu ban đầu.

### Ý nghĩa business

- token cleanup: giữ bảng refresh token sạch.
- trending update: trang chủ/admin có dữ liệu thống kê mới.
- history cleanup: tránh watch history phình quá lớn theo thời gian.

---

## 11. Frontend client được tổ chức ra sao?

Client dùng các công nghệ chính:

- React 18
- React Router
- TanStack Query
- Zustand
- Axios
- HLS.js
- React Helmet Async
- React Hot Toast

### 11.1 Điểm vào ứng dụng
File `client/src/main.jsx` bọc app với các provider:

- `BrowserRouter`
- `QueryClientProvider`
- `HelmetProvider`
- `ErrorBoundary`
- `Toaster`

Đây là nơi cấu hình global behavior cho query cache, SEO meta tags, error handling.

### 11.2 Routing
File `client/src/App.jsx` định nghĩa route-level pages và dùng lazy loading.

Các route chính:

- `/`
- `/all-phim`
- `/thung-phim`
- `/phim-moi`
- `/the-loai`
- `/the-loai/:slug`
- `/quoc-gia`
- `/quoc-gia/:slug`
- `/tim-kiem`
- `/phim/:slug`
- `/phim/:slug/xem`
- `/dang-nhap`
- `/dang-ky`
- `/ca-nhan`

### 11.3 Tầng dữ liệu frontend

#### API layer
Nằm trong `client/src/api/`.

- `axiosConfig.js`: cấu hình axios instance, attach Bearer token, auto refresh.
- `authApi.js`: auth endpoints.
- `movieApi.js`: movie endpoints.
- `userApi.js`: profile/history/favorites.
- `commentApi.js`: comment endpoints.

#### Hooks layer
Nằm trong `client/src/hooks/`.

Các hook quan trọng:

- `useAuth`
- `useMovies`
- `useComments`
- `usePlayer`

Mục tiêu của hooks là gom logic API + cache + loading/error để page/component chỉ tập trung vào render.

#### Store layer
Nằm trong `client/src/store/`.

- `authStore`: user + token + auth state.
- `playerStore`: trạng thái player.
- `uiStore`: trạng thái UI chung.

Pattern chung của dự án là:

- **server state** dùng TanStack Query,
- **client state ngắn hạn / app state** dùng Zustand.

Đây là một cách chia khá hợp lý cho app dạng media platform.

---

## 12. Giải thích các feature chính ở client

## 12.1 Home page
File chính: `client/src/pages/Home.jsx`

Trang chủ ghép nhiều block:

- Hero banner
- Trending section
- Genre cards
- Continue watching
- Grid phim mới
- Carousel hoạt hình
- Ranking sidebar
- Top ranking footer

### Luồng dữ liệu

- `useNewMovies(page)` để lấy danh sách phim mới.
- `useMoviesByList('hoat-hinh', 1)` để lấy carousel hoạt hình.
- `TrendingSection` tự gọi hook riêng.
- `ContinueWatching` đọc từ watch progress/history.

### Ý nghĩa thiết kế
Trang chủ không chỉ là 1 list phim, mà là **composed page** gồm nhiều feature tách thành component riêng. Điều này giúp dễ bảo trì hơn khi cần thay đổi UI theo block.

---

## 12.2 Movie detail
File chính: `client/src/pages/MovieDetail.jsx`

Feature của trang detail:

- hiển thị poster/backdrop,
- meta info: title, original title, year, duration, country,
- genres,
- description,
- directors, actors,
- episode selector,
- server selector,
- favorite toggle,
- SEO meta tags,
- comment section,
- ranking sidebar,
- prefetch m3u8 tập đầu.

### Điểm đáng chú ý

#### Favorite toggle
Dùng `useFavoriteToggle(movie)`.

#### Record view
Hook `useRecordView(slug)` ghi nhận view khi user vào trang detail.

#### Prefetch episode 1
Khi có `m3u8Url` của tập đầu, page inject `<link rel="prefetch">` để giảm độ trễ lúc người dùng bấm xem.

#### SEO
Dùng `Helmet` để cập nhật:
- title,
- description,
- canonical,
- OG tags,
- twitter card.

---

## 12.3 Movie player
File chính: `client/src/pages/MoviePlayerPage.jsx`

Player page là một feature khá đầy đủ.

### Các phần chính

- player component,
- error boundary riêng cho player,
- breadcrumb,
- theater mode toggle,
- movie info,
- episode list,
- server switch,
- ranking sidebar,
- comments,
- resume prompt.

### Luồng xem tiếp

1. Khi vào player page, page đọc progress từ `watchProgressService`.
2. Nếu đã xem trước đó và vị trí hợp lệ, hiển thị prompt:
   - xem tiếp,
   - xem từ đầu.
3. Trong lúc xem, `saveProgress()` được gọi định kỳ.
4. Khi pause/đổi tập/unmount, tiến độ tiếp tục được lưu.

### Tính năng quan trọng

- theater mode,
- preload tập kế tiếp khi đạt 80%,
- save progress định kỳ,
- save visit để update history,
- comment section ngay dưới player.

### Ý nghĩa kiến trúc
Player page không nhồi hết logic vào `MoviePlayer` component mà để page điều phối:
- dữ liệu phim,
- tập hiện tại,
- server hiện tại,
- resume flow,
- episode navigation.

Điều này giúp `MoviePlayer` tập trung hơn vào nhiệm vụ phát media.

---

## 12.4 Search page
File chính: `client/src/pages/SearchPage.jsx`

Feature hiện có:

- input tìm kiếm,
- debounce 500ms,
- đồng bộ keyword/page lên URL,
- loading state,
- error state,
- empty state,
- pagination,
- fallback gợi ý duyệt theo thể loại.

### Luồng hoạt động

1. User nhập keyword.
2. Keyword được debounce.
3. URL được cập nhật theo `keyword` và `page`.
4. Hook `useSearchMovies(keyword, page)` fetch data.
5. UI hiển thị grid hoặc fallback.

### Ý nghĩa UX
Search page không chỉ trả kết quả khi có keyword, mà còn có chế độ “browse” khi user chưa nhập gì, giúp trang luôn hữu ích.

---

## 12.5 Profile page
File chính: `client/src/pages/Profile.jsx`

Trang profile có 3 tab chính:

- history,
- favorites,
- settings.

### History
Dùng `userApi.getHistory(page)` qua TanStack Query.

### Favorites
Dùng `userApi.getFavorites(page)`.

### Settings
Cho phép:
- update avatar URL,
- đổi mật khẩu,
- logout.

### Điểm kỹ thuật đáng chú ý

- query chỉ enable theo tab đang mở,
- pagination riêng cho từng tab,
- update user state lại vào authStore sau khi đổi profile.

---

## 12.6 Comments
Frontend comment nằm ở:

- `client/src/components/movie/CommentSection.jsx`
- `CommentForm.jsx`
- `CommentItem.jsx`
- hook `client/src/hooks/useComments.js`

Feature hiện có:

- xem comment theo movie,
- thêm comment,
- reply 1 cấp,
- edit comment,
- delete comment,
- load thêm comment.

Comment được gắn ở cả:
- trang detail,
- trang player.

---

## 12.7 Continue Watching và watch progress
Các file chính:

- `client/src/services/watchProgressService.js`
- `client/src/services/guestId.js`
- `client/src/components/home/ContinueWatching.jsx`

### Cách hoạt động

#### Guest mode
Nếu chưa đăng nhập:
- progress được lưu vào localStorage.

#### User mode
Nếu đã đăng nhập:
- vẫn lưu local để UX nhanh,
- đồng thời gọi API save history lên server.

#### Sync sau login
Khi user login thành công, `useAuth` gọi `syncHistoryToServer()` để đẩy batch local history lên backend.

### Ý nghĩa thiết kế
Đây là một cách rất hợp lý cho web media:
- guest vẫn có trải nghiệm tốt,
- login xong không mất dữ liệu xem dở,
- có thể đồng bộ đa thiết bị sau khi đã có account.

---

## 13. Admin app đang có gì?

Admin app hiện tại gọn hơn client khá nhiều.

### 13.1 Routes admin
Trong `admin/src/App.jsx` hiện có:

- `/login`
- `/`
- `/users`

### 13.2 Dashboard
File: `admin/src/pages/Dashboard.jsx`

Hiển thị:
- tổng users,
- users mới tuần này,
- tổng favorites,
- tổng lượt xem,
- top movies,
- các stat cards.

Dữ liệu đến từ `GET /api/v1/admin/stats`.

### 13.3 User management
File: `admin/src/pages/UserManagement.jsx`

Feature:
- search user,
- filter theo role,
- pagination,
- update role,
- toggle active/inactive,
- soft delete user.

### 13.4 Điểm cần lưu ý
README và một số tài liệu cũ nói về admin CMS cho movie/genre, nhưng **code hiện tại chưa có phần CRUD movie/genre ở admin**.

Tức là hiện trạng thực tế là:

- admin dashboard: có,
- user management: có,
- movie management CMS: chưa thấy trong code hiện tại.

---

## 14. Backend cho profile, comments và admin hoạt động ra sao?

## 14.1 Me routes
Controller: `server/src/controllers/meController.js`

Nhóm chức năng:

- save history,
- sync history,
- get history,
- add favorite,
- remove favorite,
- get favorites,
- update profile.

### Pattern chính
- validate input ở route/validator,
- business logic xử lý trực tiếp trong controller,
- trả response JSON chuẩn.

### Điểm quan trọng
- `WatchHistory.findOrCreate()` để upsert logic.
- sync history so sánh timestamp để giữ bản mới hơn.
- favorites dùng unique theo `user + movieSlug`.

## 14.2 Comment routes
Controller: `server/src/controllers/commentController.js`

Chức năng:
- lấy comment mới nhất,
- lấy comment theo phim,
- tạo comment,
- sửa comment,
- xóa comment.

### Quy tắc hiện tại
- reply sâu nhiều cấp không được hỗ trợ,
- chỉ cho phép reply 1 tầng,
- owner hoặc admin mới sửa/xóa comment.

## 14.3 Admin routes
Controller: `server/src/controllers/adminController.js`

Hiện có:
- `GET /api/v1/admin/stats`

Ngoài ra phần user management liên quan thêm tới `userController.js` và `adminRoutes.js` cho các route users.

---

## 15. Testing đang ở mức nào?

### Backend
Server có Vitest và Supertest.

Đã thấy test ở các nhóm:
- JWT utilities,
- cache behavior,
- transformer,
- auth integration.

### Client
Client có Vitest nhưng coverage còn hạn chế.

Hiện thấy test rõ nhất là:
- `authStore.test.js`

### Admin
Chưa thấy test suite rõ ràng cho admin.

### Kết luận thực tế
Dự án có nền tảng test, nhưng **chưa phải mức coverage cao toàn hệ thống**.
Nếu tiếp tục phát triển production-grade thì phần nên ưu tiên bổ sung là:

1. integration test cho movie routes,
2. integration test cho me routes,
3. component test cho player / protected route / search,
4. e2e cho auth + watch flow.

---

## 16. Tài liệu hiện có và cách hiểu đúng

Folder `document/` đã chia theo phase/day rất tốt và rất hữu ích để hiểu quá trình xây dựng dự án.

Tuy nhiên khi đọc tài liệu cũ, nên lưu ý:

### 16.1 Có chỗ là kế hoạch, không phải trạng thái thực tế
Ví dụ trong `implementation_plan.md` và `implementation_checklist.md` có những mục là roadmap hoặc checklist.
Không phải tất cả mục trong đó đều đã xuất hiện đầy đủ trong code hiện tại.

### 16.2 README có một vài điểm rộng hơn code hiện tại
Ví dụ README mô tả admin CMS khá đầy đủ, nhưng code hiện tại chủ yếu mới ở:
- dashboard,
- user management.

Do đó khi onboarding developer mới, nên ưu tiên:

1. code hiện tại,
2. rồi mới đối chiếu với document cũ,
3. và phân biệt rõ đâu là implemented, đâu là intended roadmap.

---

## 17. Quy ước triển khai feature mới trong codebase này

Đây là phần quan trọng nhất nếu bạn muốn tiếp tục mở rộng dự án.

### 17.1 Nếu là feature backend thuần
Ví dụ: thêm endpoint mới cho user settings.

Flow nên đi theo pattern hiện tại:

1. **validator**
   - thêm rule vào `server/src/validators/`.
2. **controller**
   - thêm handler trong `server/src/controllers/`.
3. **route**
   - mount vào `server/src/routes/v1/`.
4. **model/service**
   - nếu có business logic phức tạp, tách sang service.
5. **test**
   - thêm unit hoặc integration test.
6. **doc**
   - cập nhật `document/` tương ứng.

### 17.2 Nếu là feature frontend có API
Ví dụ: thêm danh sách phim đã bookmark.

Flow nên là:

1. backend route + controller + model trước,
2. tạo API wrapper trong `client/src/api/` hoặc `admin/src/api/`,
3. tạo hook ở `hooks/` dùng TanStack Query,
4. tạo page hoặc component,
5. nếu cần state ngắn hạn thì thêm Zustand store,
6. thêm loading / empty / error state,
7. thêm SEO nếu là route page,
8. thêm test nếu phù hợp.

### 17.3 Nếu là feature player-related
Ví dụ: autoplay tập tiếp theo.

Nên chia rõ:

- UI playback component,
- page-level orchestration,
- progress persistence service,
- player store.

Không nên nhồi tất cả logic vào một component duy nhất.

### 17.4 Nếu là feature dùng upstream movie data
Ví dụ: thêm lọc theo studio.

Nên xử lý ở backend trước:

1. tìm endpoint upstream tương ứng,
2. chuẩn hóa response tại `kkphimTransformer`,
3. cache ở backend,
4. expose API nội bộ ổn định cho frontend.

Điều này giúp frontend không bị khóa chặt vào cấu trúc response của KKPhim.

---

## 18. Ví dụ chuẩn: cách thêm một feature mới

Ví dụ cần thêm feature **Recently Commented Movies** ở trang chủ.

### Bước 1 — Backend

Thêm endpoint ví dụ:
- `GET /api/v1/comments/recent`

Nếu dữ liệu chưa đủ, mở rộng ở `commentController.js`.

### Bước 2 — API wrapper frontend

Tạo hàm trong `client/src/api/commentApi.js`:
- `getRecentComments()`

### Bước 3 — Hook

Tạo hook trong `client/src/hooks/useComments.js`:
- `useRecentComments()`

### Bước 4 — UI component

Tạo component ví dụ:
- `client/src/components/home/RecentComments.jsx`

### Bước 5 — Gắn vào page

Import vào `client/src/pages/Home.jsx` và render như một section riêng.

### Bước 6 — States
Bắt buộc có:
- loading,
- empty,
- error,
- success state.

### Bước 7 — Documentation
Tạo/cập nhật file tương ứng trong `document/phase-*` hoặc file tổng quan nếu đó là feature lớn.

---

## 19. Những điểm mạnh hiện tại của codebase

1. **Phân lớp khá rõ** giữa route / controller / service / model.
2. **Auth flow tương đối chặt chẽ** với refresh token rotation.
3. **Frontend dùng TanStack Query + Zustand hợp lý**.
4. **Movie API được proxy và chuẩn hóa**, không để frontend phụ thuộc trực tiếp upstream.
5. **Có nền tảng cache + cron jobs + analytics**.
6. **Player flow và watch progress** đã được đầu tư tương đối kỹ.
7. **Tài liệu theo phase/day rất nhiều**, giúp trace lại quá trình build hệ thống.

---

## 20. Những giới hạn / lưu ý thực tế

1. **Movie data vẫn phụ thuộc upstream**.
   - Nếu KKPhim thay đổi schema hoặc downtime, hệ thống bị ảnh hưởng.

2. **Admin chưa phải full CMS**.
   - Hiện tại chủ yếu là dashboard và user management.

3. **Testing chưa phủ rộng**.
   - Đặc biệt ở frontend và admin.

4. **Một số document mang tính roadmap nhiều hơn trạng thái thực thi**.
   - Cần kiểm chứng với code hiện tại trước khi dựa vào tài liệu để phát triển tiếp.

5. **Rate limiter trong `server/src/index.js` đang bị comment**.
   - Tức là logic có tồn tại nhưng chưa bật ở lớp global middleware hiện tại.

---

## 21. Hướng dẫn onboarding nhanh cho developer mới

Nếu có developer mới vào dự án, nên đọc theo thứ tự này:

### Bước 1
Đọc file:
- `README.md`
- `document/implementation_plan.md`
- `document/implementation_checklist.md`

Để hiểu bức tranh lớn.

### Bước 2
Đọc backend entry:
- `server/src/index.js`
- `server/src/routes/v1/index.js`
- `server/src/models/index.js`

Để hiểu API và data model.

### Bước 3
Đọc auth flow:
- `server/src/controllers/authController.js`
- `server/src/services/authService.js`
- `client/src/hooks/useAuth.js`
- `client/src/api/axiosConfig.js`
- `client/src/store/authStore.js`

### Bước 4
Đọc movie flow:
- `server/src/controllers/movieController.js`
- `server/src/services/kkphimService.js`
- `server/src/services/kkphimTransformer.js`
- `client/src/hooks/useMovies.js`
- `client/src/pages/Home.jsx`
- `client/src/pages/MovieDetail.jsx`
- `client/src/pages/MoviePlayerPage.jsx`

### Bước 5
Đọc user feature flow:
- `server/src/controllers/meController.js`
- `client/src/services/watchProgressService.js`
- `client/src/pages/Profile.jsx`
- `client/src/components/home/ContinueWatching.jsx`

### Bước 6
Đọc admin flow:
- `admin/src/App.jsx`
- `admin/src/pages/Dashboard.jsx`
- `admin/src/pages/UserManagement.jsx`

---

## 22. Kết luận

Anime3D-Chill là một codebase có định hướng khá rõ:

- backend làm nhiệm vụ **auth + proxy + cache + analytics + persistence**,
- client tập trung vào **media browsing + playback + user experience**,
- admin tập trung vào **vận hành và quản trị user**.

Điểm cốt lõi để hiểu dự án là phải nắm được 3 sự thật sau:

1. **Movie catalog không phải dữ liệu local**, mà đến từ upstream.
2. **User-related data mới là phần business cốt lõi của hệ thống nội bộ**.
3. **Feature mới nên đi theo pattern hiện tại**: route → controller → service/model ở backend, api → hook → page/component ở frontend.

Nếu giữ đúng pattern này, codebase sẽ tiếp tục mở rộng khá ổn mà không bị rối.

---

## 23. Phụ lục — snapshot feature theo trạng thái hiện tại

### Đã có trong code

- Auth JWT + refresh token rotation
- Login / register / me / logout / logout-all
- Proxy movie API từ KKPhim
- Trang chủ
- Movie list / genre / country / year / search
- Movie detail
- Video player
- Watch progress
- Continue watching
- Favorites
- Watch history
- Profile update
- Comments
- Trending
- Analytics cơ bản
- Admin dashboard
- Admin user management
- Docker dev/prod setup
- Swagger docs

### Có trong tài liệu nhưng chưa thấy đầy đủ trong code hiện tại

- Admin movie CRUD hoàn chỉnh
- Admin genre CRUD hoàn chỉnh
- Full admin CMS theo mô tả README
- Test coverage rộng cho toàn bộ frontend/admin
- Một số mục production hardening trong phase cuối

---

## 24. Gợi ý tài liệu nên có tiếp theo

Sau file tổng quan này, bộ tài liệu sẽ rất mạnh nếu bổ sung thêm 3 file chuyên sâu riêng:

1. **Backend API architecture guide**
   - đi sâu vào middleware, service, model, validators, response format.
2. **Frontend feature implementation guide**
   - đi sâu vào routes, hooks, stores, player, SEO.
3. **Deployment & operations guide**
   - dev setup, Docker, env, health checks, production notes.

Nếu cần, có thể tiếp tục tách file này thành 3 tài liệu chuyên sâu đó để dễ maintain hơn.
