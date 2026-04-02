# Anime3D-Chill — Tài liệu đầy đủ source code, cách hoạt động và cách triển khai

> Tài liệu này được viết lại dựa trên việc quét toàn bộ `client/src/` và `server/src/` hiện có trong repository.
> Mục tiêu là giải thích **cấu trúc code**, **vai trò từng file**, **luồng hoạt động**, và **cách triển khai / mở rộng** theo đúng pattern của dự án.
>
> Lưu ý: tài liệu này ưu tiên **giải thích đầy đủ + code đại diện quan trọng** cho từng file/nhóm file, thay vì chép 100% nguyên văn toàn bộ source vào một file markdown duy nhất.

---

## 1. Tổng quan dự án

Anime3D-Chill là một monorepo gồm 3 phần chính:

- `client/`: website người dùng xem phim
- `admin/`: trang quản trị
- `server/`: backend Express API

Kiến trúc thực tế của hệ thống:

```text
Browser (Client/Admin)
        |
        v
React + React Router + TanStack Query + Zustand
        |
        v
Express API (/api/v1)
        |
        +--> MySQL (user, token, favorite, history, view, comment)
        |
        +--> Redis (cache, fallback sang memory cache nếu Redis down)
        |
        +--> KKPhim / phimapi.com (movie catalog, detail, episode data)
```

Điểm cốt lõi:
- movie catalog không nằm trong DB nội bộ
- backend proxy dữ liệu phim từ upstream
- dữ liệu business nội bộ là: user, auth, favorites, history, comments, analytics

---

## 2. Cách chạy dự án

### 2.1 Docker

```bash
cd e:\workline\anime3d-chill
cp server/.env.example server/.env
docker-compose up -d
```

### 2.2 Local

```bash
npm install
npm run dev
```

### 2.3 URLs

- Client: `http://localhost:3000`
- Admin: `http://localhost:3001`
- API: `http://localhost:5000`
- Swagger: `http://localhost:5000/api-docs`

---

# PHẦN I — CLIENT SOURCE (`client/src`)

## 3. Kiến trúc client tổng thể

Client dùng các công nghệ chính:

- React 18
- React Router
- TanStack Query
- Zustand
- Axios
- React Helmet Async
- React Hot Toast
- HLS.js

Luồng chính ở client:

```text
Page/Component
   -> Hook (useMovies/useAuth/useComments/usePlayer)
   -> API wrapper (movieApi/authApi/...)
   -> Axios instance (axiosConfig)
   -> Backend API
```

Quy ước state:
- **server state**: TanStack Query
- **app/client state**: Zustand
- **persistent browser state**: localStorage qua services

---

## 4. Entry points

### 4.1 `client/src/main.jsx`

**Vai trò**
- File boot toàn bộ React app.
- Gắn các provider toàn cục.
- Cấu hình QueryClient mặc định.

**Code đại diện**

```jsx
ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <BrowserRouter>
      <QueryClientProvider client={queryClient}>
        <HelmetProvider>
          <ErrorBoundary>
            <App />
            <Toaster />
          </ErrorBoundary>
        </HelmetProvider>
      </QueryClientProvider>
    </BrowserRouter>
  </React.StrictMode>
)
```

**Giải thích**
- `BrowserRouter`: bật routing phía client.
- `QueryClientProvider`: cấp cache/query system cho toàn app.
- `HelmetProvider`: hỗ trợ SEO meta tags theo page.
- `ErrorBoundary`: tránh crash toàn app khi một subtree lỗi.
- `Toaster`: thông báo toast dùng toàn cục.

**Cách triển khai / mở rộng**
- Nếu thêm provider như ThemeProvider, AnalyticsProvider, AuthBootstrapProvider thì thêm ở đây.
- Nếu muốn đổi default retry/staleTime của React Query thì sửa `queryClient` ở file này.

---

### 4.2 `client/src/App.jsx`

**Vai trò**
- Khai báo toàn bộ route chính của ứng dụng.
- Lazy load page để giảm bundle ban đầu.
- Gọi `useAuth()` để restore session lúc app start.

**Code đại diện**

```jsx
const Home = lazy(() => import('./pages/Home'))
const MovieDetail = lazy(() => import('./pages/MovieDetail'))
const MoviePlayerPage = lazy(() => import('./pages/MoviePlayerPage'))

function App() {
  const { isCheckingAuth } = useAuth()

  if (isCheckingAuth) return <div className="app-loading">Loading...</div>

  return (
    <Suspense fallback={<div className="route-loading">Loading...</div>}>
      <Routes>
        <Route element={<AppLayout />}>
          <Route path="/" element={<Home />} />
          <Route path="/phim/:slug" element={<MovieDetail />} />
          <Route path="/phim/:slug/xem" element={<MoviePlayerPage />} />
          <Route
            path="/ca-nhan"
            element={
              <ProtectedRoute>
                <Profile />
              </ProtectedRoute>
            }
          />
        </Route>
      </Routes>
    </Suspense>
  )
}
```

**Giải thích**
- `lazy()` + `Suspense`: chỉ tải code page khi route đó được truy cập.
- `useAuth()`: nếu còn session thì restore user/token.
- `ProtectedRoute`: bảo vệ route cần đăng nhập.
- `AppLayout`: layout chung chứa Header/Footer.

**Cách triển khai / mở rộng**
- Thêm page mới: tạo file trong `pages/` → import bằng `lazy()` → mount vào `Routes`.
- Nếu route chỉ dành cho admin, có thể tạo `AdminProtectedRoute` hoặc check `user.role` tương tự admin app.

---

### 4.3 `client/src/index.css`

**Vai trò**
- CSS global của ứng dụng.
- Khai báo màu chủ đạo, typography, spacing, reset cơ bản.
- Chứa class dùng chung như skeleton, button, layout helpers.

**Giải thích**
- Đây là nơi quy định dark theme toàn app.
- Các component CSS khác thường dựa trên biến hoặc hệ style nền ở đây.

**Cách triển khai / mở rộng**
- Muốn đổi theme chung, màu accent, font, spacing → sửa tại đây.
- Nên giữ các utility class chung ở file này, tránh lặp lại ở nhiều component.

---

## 5. API layer (`client/src/api`)

### 5.1 `client/src/api/axiosConfig.js`

**Vai trò**
- Tạo axios instance dùng chung.
- Gắn access token vào request.
- Tự refresh token khi gặp 401.

**Code đại diện**

```js
const api = axios.create({
  baseURL: import.meta.env.VITE_API_BASE_URL || '/api/v1',
  withCredentials: true,
})

api.interceptors.request.use((config) => {
  const token = useAuthStore.getState().accessToken
  if (token) config.headers.Authorization = `Bearer ${token}`
  return config
})
```

```js
api.interceptors.response.use(
  (response) => response,
  async (error) => {
    if (error.response?.status === 401) {
      // refresh token flow
    }
    return Promise.reject(error)
  }
)
```

**Giải thích**
- `withCredentials: true`: cần để browser gửi cookie refresh token.
- Request interceptor: tự động đính access token vào mọi API call.
- Response interceptor: xử lý tập trung auth expiry.
- Đây là file quan trọng nhất của frontend auth flow.

**Cách triển khai / mở rộng**
- Muốn thêm request timeout, tracing header, locale header → thêm ở đây.
- Muốn custom retry logic cho 5xx → xử lý ở interceptor.

---

### 5.2 `client/src/api/authApi.js`

**Vai trò**
- Bọc các endpoint auth.

**Các hàm chính**
- `register(data)`
- `login(data)`
- `refresh()`
- `logout()`
- `logoutAll()`
- `getMe()`

**Code đại diện**

```js
const authApi = {
  login: (data) => api.post('/auth/login', data),
  register: (data) => api.post('/auth/register', data),
  refresh: () => api.post('/auth/refresh'),
  getMe: () => api.get('/auth/me'),
}
```

**Giải thích**
- File này chỉ là thin wrapper, không chứa business logic.
- Mục tiêu là tách endpoint path khỏi hooks/components.

**Cách triển khai / mở rộng**
- Nếu backend thêm endpoint như `verify-email`, `forgot-password`, `reset-password` thì thêm vào đây trước.

---

### 5.3 `client/src/api/movieApi.js`

**Vai trò**
- Bọc toàn bộ API liên quan đến movie.

**Các hàm chính**
- `getNew(page)`
- `getAll(page)`
- `getByList(slug, page)`
- `getDetail(slug)`
- `search(keyword, page)`
- `getByGenre(slug, page)`
- `getByCountry(slug, page)`
- `getByYear(year, page)`
- `getGenres()`
- `getCountries()`
- `recordView(data)`
- `getTrending()`

**Code đại diện**

```js
const movieApi = {
  getDetail: (slug) => api.get(`/movies/detail/${slug}`),
  search: (keyword, page = 1) => api.get(`/movies/search?keyword=${keyword}&page=${page}`),
  getTrending: () => api.get('/movies/trending'),
  recordView: (data) => api.post('/movies/view', data),
}
```

**Giải thích**
- Tất cả movie data của client đều đi qua file này.
- Không gọi KKPhim trực tiếp từ frontend.
- Frontend chỉ biết API nội bộ ổn định của backend.

**Cách triển khai / mở rộng**
- Khi backend thêm movie endpoint mới, thêm wrapper tại đây rồi mới tạo hook tương ứng.

---

### 5.4 `client/src/api/userApi.js`

**Vai trò**
- Bọc API self-service của user.

**Các hàm chính**
- `updateProfile(data)`
- `getFavorites(page)`
- `addFavorite(data)`
- `removeFavorite(movieSlug)`
- `getHistory(page)`
- `saveHistory(data)`
- `syncHistory(items)`

**Giải thích**
- Nhóm route `/me/*` phía backend được map ở đây.
- File này phục vụ profile, continue watching, favorites.

**Cách triển khai / mở rộng**
- Nếu có feature `notifications`, `watchlist`, `preferences`, có thể tiếp tục đặt ở userApi nếu backend mount trong `/me/*`.

---

### 5.5 `client/src/api/commentApi.js`

**Vai trò**
- Bọc API comment.

**Các hàm chính**
- `getComments(movieSlug, page, limit)`
- `getRecentComments(limit)`
- `createComment(payload)`
- `updateComment(id, content)`
- `deleteComment(id)`

**Giải thích**
- Được dùng bởi `useComments()` và `TopRankingFooter`.
- Hỗ trợ root comment và reply qua `parentId`.

**Cách triển khai / mở rộng**
- Nếu muốn thêm like/dislike comment, report comment, pin comment → thêm API vào đây.

---

## 6. Hooks (`client/src/hooks`)

### 6.1 `client/src/hooks/useAuth.js`

**Vai trò**
- Hook auth trung tâm.
- Kết hợp query, mutation và Zustand store.
- Restore session khi reload app.

**Code đại diện**

```js
const loginMutation = useMutation({
  mutationFn: authApi.login,
  onSuccess: async (res) => {
    useAuthStore.getState().setAuth(res.data.data.user, res.data.data.accessToken)
    localStorage.setItem('hasSession', '1')
    await syncHistoryToServer()
  },
})
```

```js
const checkAuth = useQuery({
  queryKey: ['auth', 'me'],
  queryFn: async () => {
    // refresh if needed, then /auth/me
  },
  enabled: hasSession,
})
```

**Giải thích**
- Nếu có `hasSession` nhưng không có access token hiện tại, hook thử refresh trước.
- Sau khi refresh thành công, gọi `/auth/me` để restore `user`.
- Khi login thành công, đồng bộ watch history local lên server.

**Cách triển khai / mở rộng**
- Thêm role-based redirects.
- Thêm email verification state.
- Thêm social login flow.

---

### 6.2 `client/src/hooks/useMovies.js`

**Vai trò**
- Chứa tất cả query/mutation liên quan đến movie.

**Các hook chính**
- `useNewMovies`
- `useAllMovies`
- `useMoviesByList`
- `useMovieDetail`
- `useMoviesByGenre`
- `useMoviesByCountry`
- `useMoviesByYear`
- `useSearchMovies`
- `useGenres`
- `useCountries`
- `useTrendingMovies`
- `useFavoriteToggle`
- `useRecordView`

**Code đại diện**

```js
export const useMovieDetail = (slug) =>
  useQuery({
    queryKey: ['movie', slug],
    queryFn: () => movieApi.getDetail(slug).then((r) => r.data.data),
    enabled: !!slug,
    staleTime: 30 * 60 * 1000,
  })
```

```js
export const useFavoriteToggle = (movie) => {
  return useMutation({
    mutationFn: async () => {
      // add/remove favorite
    },
  })
}
```

**Giải thích**
- Toàn bộ page movie nên dùng hook ở đây thay vì gọi API trực tiếp.
- Tập trung cache key, staleTime, invalidation tại một chỗ.
- `useRecordView` gửi analytics view khi user vào detail/player.

**Cách triển khai / mở rộng**
- Thêm hook mới cho endpoint mới.
- Nên tuân thủ pattern: `queryKey rõ ràng + enabled + staleTime`.

---

### 6.3 `client/src/hooks/usePlayer.js`

**Vai trò**
- Xử lý logic phát media.
- Tích hợp HLS.js.
- Bắt lỗi player.
- Cập nhật Zustand player store.

**Code đại diện**

```js
if (Hls.isSupported()) {
  const hls = new Hls()
  hls.loadSource(src)
  hls.attachMedia(video)
}
```

```js
const togglePlay = () => {
  if (!videoRef.current) return
  if (videoRef.current.paused) videoRef.current.play()
  else videoRef.current.pause()
}
```

**Giải thích**
- Hook này tách logic player khỏi UI component `MoviePlayer.jsx`.
- Quản lý các event như play/pause/timeupdate/buffering/error.
- Có retry logic cho HLS error.
- Có keyboard shortcuts.

**Cách triển khai / mở rộng**
- Thêm subtitle, quality picker, playback speed, pip mode.
- Nên tiếp tục giữ media logic ở hook thay vì nhồi hết vào component.

---

### 6.4 `client/src/hooks/useComments.js`

**Vai trò**
- Wrap comment queries + mutations.

**Các hook chính**
- `useComments(movieSlug)`
- `useRecentComments(limit)`

**Giải thích**
- Sau create/edit/delete comment sẽ invalidate query tương ứng.
- Dùng toast để phản hồi thành công/thất bại.

**Cách triển khai / mở rộng**
- Thêm like/dislike/report.
- Có thể thêm optimistic update nếu muốn UX mượt hơn.

---

## 7. Stores (`client/src/store`)

### 7.1 `client/src/store/authStore.js`

**Vai trò**
- Lưu auth state toàn cục.

**State chính**
- `user`
- `accessToken`
- `isAuthenticated`
- `isLoading`

**Code đại diện**

```js
const useAuthStore = create((set) => ({
  user: null,
  accessToken: null,
  isAuthenticated: false,
  isLoading: true,
  setAuth: (user, accessToken) => set({ user, accessToken, isAuthenticated: true }),
  clearAuth: () => set({ user: null, accessToken: null, isAuthenticated: false }),
  setLoaded: () => set({ isLoading: false }),
}))
```

**Giải thích**
- Hook `useAuth()` ghi dữ liệu vào đây.
- Header, ProtectedRoute, Profile đều đọc từ đây.

**Cách triển khai / mở rộng**
- Thêm field `role`, `permissions`, `preferences` nếu cần truy cập nhanh toàn app.

---

### 7.2 `client/src/store/playerStore.js`

**Vai trò**
- Lưu trạng thái player dùng chung.

**State chính**
- `isPlaying`
- `currentTime`
- `duration`
- `volume`
- `isMuted`
- `isTheaterMode`
- `isFullscreen`
- `isBuffering`
- `error`
- `currentEpisode`
- `currentServer`

**Giải thích**
- `MoviePlayer.jsx` và `MoviePlayerPage.jsx` cùng dùng store này.
- Cho phép UI controls và playback state đồng bộ.

**Cách triển khai / mở rộng**
- Thêm `playbackRate`, `subtitle`, `quality`, `miniPlayer`.

---

### 7.3 `client/src/store/uiStore.js`

**Vai trò**
- Lưu UI state chung như sidebar, modal.

**Giải thích**
- Hiện store này mang tính utility, chưa phải tất cả component đều dùng.
- Hữu ích cho trạng thái UI dùng lại ở nhiều nơi.

**Cách triển khai / mở rộng**
- Nếu tương lai app có modal toàn cục, drawer, filter panel chung, nên quản lý tại đây.

---

## 8. Services (`client/src/services`)

### 8.1 `client/src/services/watchProgressService.js`

**Vai trò**
- Hệ thống lưu tiến độ xem.
- Hỗ trợ guest mode và user mode.

**Các hàm chính**
- `saveProgress`
- `getProgress`
- `syncHistoryToServer`
- `saveWatchVisit`

**Code đại diện**

```js
export function saveProgress({ movieSlug, episode, currentTime, duration }) {
  if (currentTime <= 30) return
  // save into localStorage
}
```

**Giải thích**
- Guest: lưu vào localStorage.
- User: vẫn lưu local để UX nhanh, đồng thời sync lên server.
- Sau login: batch sync local history lên backend.
- `saveWatchVisit()` vừa cập nhật local history vừa gọi `movieApi.recordView()`.

**Cách triển khai / mở rộng**
- Thêm debounce mạnh hơn.
- Thêm merge strategy chi tiết hơn khi có nhiều device.
- Thêm delete progress / mark complete.

---

### 8.2 `client/src/services/guestId.js`

**Vai trò**
- Tạo ID cho guest session.

**Code đại diện**

```js
export function getGuestId() {
  let id = localStorage.getItem('anime3d_session_id')
  if (!id) {
    id = crypto.randomUUID()
    localStorage.setItem('anime3d_session_id', id)
  }
  return id
}
```

**Giải thích**
- Dùng cho analytics guest và watch progress guest.

**Cách triển khai / mở rộng**
- Có thể thêm expiration hoặc rotate nếu có yêu cầu bảo mật/analytics.

---

## 9. Pages (`client/src/pages`)

### 9.1 `pages/Home.jsx`

**Vai trò**
- Trang chủ.

**Section chính**
- HeroBanner
- TrendingSection
- GenreCards
- ContinueWatching
- MovieGrid phim mới
- RankingSidebar
- TopRankingFooter

**Giải thích**
- Đây là page composition: nhiều block nhỏ ghép lại.
- Home dùng nhiều nguồn data khác nhau cùng lúc.

**Cách triển khai / mở rộng**
- Thêm section mới như “Recently Commented”, “Recommended”, “Top Actor” bằng pattern: API → hook → component → gắn vào Home.

---

### 9.2 `pages/MovieDetail.jsx`

**Vai trò**
- Trang chi tiết phim.

**Feature chính**
- Movie metadata
- Favorite toggle
- Episode/server selection
- SEO meta tags
- Comments
- Ranking sidebar
- Prefetch tập đầu

**Code đại diện**

```jsx
const { data: movie, isLoading } = useMovieDetail(slug)
const favoriteMutation = useFavoriteToggle(movie)
useRecordView(slug)
```

**Giải thích**
- Khi vào detail, page ghi nhận lượt xem.
- Page phối hợp nhiều concern: content, SEO, comments, favorite, navigation tới player.
- Server list và episode list được render từ payload detail đã transform.

**Cách triển khai / mở rộng**
- Thêm recommendation, cast details, season navigator.

---

### 9.3 `pages/MoviePlayerPage.jsx`

**Vai trò**
- Trang xem phim trung tâm.

**Feature chính**
- Player
- Resume prompt
- Save progress định kỳ
- Theater mode
- Episode navigation
- Server switch
- Comments dưới player
- Prefetch tập tiếp theo

**Code đại diện**

```jsx
const { slug } = useParams()
const tapParam = searchParams.get('tap') || ''
const { data: movie } = useMovieDetail(slug)
```

```jsx
useEffect(() => {
  return () => resetPlayer()
}, [resetPlayer])
```

**Giải thích**
- URL quyết định tập/server đang xem.
- Khi mount: load movie detail, xác định current episode.
- Khi có progress cũ: hiện prompt “xem tiếp / xem từ đầu”.
- Trong lúc xem: định kỳ lưu progress qua service.
- Khi unmount hoặc đổi tập: flush progress cuối.

**Cách triển khai / mở rộng**
- Autoplay next episode.
- Subtitle selection.
- Keyboard shortcut overlay.
- Auto skip intro/outro.

---

### 9.4 `pages/SearchPage.jsx`

**Vai trò**
- Trang tìm kiếm.

**Giải thích**
- Debounce keyword 500ms.
- Đồng bộ `keyword` và `page` vào URL query params.
- Khi chưa có keyword thì hiển thị topic cards để browse.

**Cách triển khai / mở rộng**
- Thêm filter nâng cao: year, genre, country, status.

---

### 9.5 `pages/Profile.jsx`

**Vai trò**
- Trang cá nhân.

**Tab chính**
- History
- Favorites
- Settings

**Giải thích**
- Lấy data bằng query theo từng tab.
- Settings cho phép update avatar/password.
- Dùng authStore để hiển thị thông tin user hiện tại.

**Cách triển khai / mở rộng**
- Thêm Devices, Notifications, Security Logs.

---

### 9.6 `pages/Login.jsx`

**Vai trò**
- Trang login/register chung.

**Giải thích**
- Dùng `react-hook-form`.
- Toggle giữa mode login/register.
- Login thành công thì redirect về route cũ nếu có.

**Cách triển khai / mở rộng**
- Forgot password / reset password / social auth.

---

### 9.7 `pages/MovieListPage.jsx`

**Vai trò**
- Page dùng chung cho thể loại/quốc gia.

**Giải thích**
- Không có `slug`: hiển thị danh sách topic cards.
- Có `slug`: hiển thị paginated movie grid.
- Tái sử dụng cùng một page thay vì tách riêng genre/country.

**Cách triển khai / mở rộng**
- Có thể dùng pattern tương tự cho year, studio, tag, status.

---

### 9.8 `pages/ThungPhim.jsx`

**Vai trò**
- Page “thùng phim” / thư viện duyệt nhanh.

**Giải thích**
- Dùng query param để điều khiển tab và page.
- Tab `all` dùng `useAllMovies`, tab khác dùng `useMoviesByGenre`.

**Cách triển khai / mở rộng**
- Biến thành trang curated discovery với nhiều tab động hơn.

---

### 9.9 `pages/NotFound.jsx`

**Vai trò**
- Trang 404 đơn giản.

**Cách triển khai / mở rộng**
- Có thể thêm search shortcut hoặc quick links.

---

## 10. Components — Layout / Common / UI

### 10.1 `components/layout/AppLayout.jsx`

**Vai trò**
- Khung layout chung.
- Render Header, Footer và `Outlet`.

### 10.2 `components/layout/Header.jsx`

**Vai trò**
- Navigation chính.
- Search box.
- User menu.
- Mobile menu.

**Giải thích**
- Đọc auth state từ store.
- Gọi `logout()` từ `useAuth()`.
- Tự xử lý scroll effect và mobile menu bằng local state.

### 10.3 `components/layout/Footer.jsx`

**Vai trò**
- Footer, branding, disclaimer.

### 10.4 `components/common/ErrorBoundary.jsx`

**Vai trò**
- Chặn lỗi render cho toàn app.

**Code đại diện**

```jsx
class ErrorBoundary extends React.Component {
  static getDerivedStateFromError(error) {
    return { hasError: true, error }
  }
}
```

### 10.5 `components/common/ErrorFallback.jsx`

**Vai trò**
- UI dùng chung cho lỗi tải dữ liệu.

### 10.6 `components/ui/ProtectedRoute.jsx`

**Vai trò**
- Chặn route chưa đăng nhập.

**Code đại diện**

```jsx
if (!isAuthenticated) {
  return <Navigate to="/dang-nhap" state={{ from: location }} replace />
}
```

### 10.7 `components/ui/Skeleton.jsx`

**Vai trò**
- Placeholder loading UI.

### 10.8 `components/ui/Pagination.jsx`

**Vai trò**
- Điều hướng phân trang dùng chung.

### 10.9 `components/ui/SearchBar.jsx`

**Vai trò**
- Search input dùng lại.

### 10.10 `components/ui/TopicCard.jsx`

**Vai trò**
- Card cho genre/country.

---

## 11. Components — Home

### 11.1 `components/home/HeroBanner.jsx`

**Vai trò**
- Hero slider của trang chủ.

**Giải thích**
- Auto rotate.
- Thumbnail navigation.
- Favorite toggle cho phim active.

### 11.2 `components/home/TrendingSection.jsx`

**Vai trò**
- Top trending movies.

### 11.3 `components/home/GenreCards.jsx`

**Vai trò**
- Discovery theo genre.

### 11.4 `components/home/ContinueWatching.jsx`

**Vai trò**
- Hiển thị danh sách phim đang xem dở từ local progress.

### 11.5 `components/home/RankingSidebar.jsx`

**Vai trò**
- Sidebar bảng xếp hạng.

### 11.6 `components/home/TopRankingFooter.jsx`

**Vai trò**
- Block cuối trang gồm top movies, tags, recent comments.

---

## 12. Components — Movie

### 12.1 `components/movie/MovieCard.jsx`

**Vai trò**
- Card phim dùng ở nhiều nơi.

**Giải thích**
- Poster + info.
- Hover expand panel.
- Fallback ảnh lỗi.

### 12.2 `components/movie/MovieGrid.jsx`

**Vai trò**
- Grid chứa nhiều movie card.

### 12.3 `components/movie/MovieCarousel.jsx`

**Vai trò**
- Carousel ngang.

### 12.4 `components/movie/MoviePlayer.jsx`

**Vai trò**
- UI player dùng `usePlayer()`.
- Hỗ trợ HLS và iframe embed.

**Code đại diện**

```jsx
<MoviePlayer
  m3u8Url={m3u8Url}
  embedUrl={embedUrl}
  startTime={userStartTime}
  onProgress80={handlePreloadNext}
/>
```

**Giải thích**
- UI controls nằm ở component.
- Media logic thật sự nằm trong hook `usePlayer()`.
- Có error overlay, retry, switch server.

### 12.5 `components/movie/PlayerErrorBoundary.jsx`

**Vai trò**
- Error boundary riêng cho player subtree.

### 12.6 `components/movie/CommentSection.jsx`

**Vai trò**
- Container comment theo movie.

### 12.7 `components/movie/CommentItem.jsx`

**Vai trò**
- Render comment item + replies.
- Cho phép edit/delete/reply nếu đủ quyền.

### 12.8 `components/movie/CommentForm.jsx`

**Vai trò**
- Form thêm comment hoặc reply.

---

## 13. Tests (`client/src/__tests__`)

### 13.1 `__tests__/setup.js`

**Vai trò**
- Setup test environment.
- Import `@testing-library/jest-dom`.

### 13.2 `__tests__/authStore.test.js`

**Vai trò**
- Test auth store.

**Test các case**
- initial state
- setAuth
- setAccessToken
- setUser
- clearAuth
- setLoaded
- auth lifecycle

---

# PHẦN II — SERVER SOURCE (`server/src`)

## 14. Kiến trúc server tổng thể

Backend tuân theo mô hình:

```text
Route
 -> Middleware / Validator
 -> Controller
 -> Service / Model
 -> Response helper
```

Công nghệ chính:
- Express
- Sequelize + MySQL
- Redis
- JWT + Refresh Token rotation
- Pino logger
- Swagger
- node-cron

---

## 15. Entry point

### 15.1 `server/src/index.js`

**Vai trò**
- File khởi động toàn bộ backend.

**Code đại diện**

```js
app.use(requestId)
app.use(helmet())
app.use(cors({ origin: env.clientUrl, credentials: true }))
app.use(express.json({ limit: '10mb' }))
app.use(cookieParser())
```

```js
app.use('/api/v1', v1Router)
app.use(notFoundHandler)
app.use(errorHandler)
```

**Luồng boot**
1. load env/config
2. init express
3. gắn middleware nền tảng
4. gắn logger
5. mount swagger
6. mount health routes
7. mount `/api/v1`
8. connect DB
9. sync models
10. seed dev users
11. connect Redis
12. start jobs
13. listen port

**Cách triển khai / mở rộng**
- Thêm middleware chung ở đây.
- Bật general rate limiter nếu muốn.
- Thêm route global mới ở đây nếu không thuộc `/api/v1`.

---

## 16. Config (`server/src/config`)

### 16.1 `config/env.js`

**Vai trò**
- Load và validate env vars.

**Giải thích**
- Fail fast nếu thiếu biến bắt buộc.
- Tạo object `env` dùng chung cho toàn app.
- `CLIENT_URL` hỗ trợ nhiều origin.

### 16.2 `config/database.js`

**Vai trò**
- Tạo kết nối Sequelize.
- Cấu hình MySQL pool, logging, timezone.

### 16.3 `config/redis.js`

**Vai trò**
- Kết nối Redis.
- Theo dõi trạng thái Redis.
- Fallback sang memory cache khi Redis lỗi.

### 16.4 `config/swagger.js`

**Vai trò**
- Tạo OpenAPI spec cho Swagger UI.

---

## 17. Routes (`server/src/routes/v1`)

### 17.1 `routes/v1/index.js`

**Vai trò**
- Gom toàn bộ sub-routes v1:
  - `/auth`
  - `/movies`
  - `/me`
  - `/admin`
  - `/comments`

### 17.2 `authRoutes.js`

**Endpoints**
- `POST /register`
- `POST /login`
- `POST /refresh`
- `POST /logout`
- `POST /logout-all`
- `GET /me`

### 17.3 `movieRoutes.js`

**Endpoints**
- `GET /new`
- `GET /all`
- `GET /list/:slug`
- `GET /detail/:slug`
- `GET /genre/:slug`
- `GET /country/:slug`
- `GET /year/:year`
- `GET /search`
- `GET /genres`
- `GET /countries`
- `POST /view`
- `GET /trending`

### 17.4 `meRoutes.js`

**Endpoints**
- `GET/POST /history`
- `POST /history/sync`
- `GET/POST /favorites`
- `DELETE /favorites/:movieSlug`
- `PATCH /profile`

### 17.5 `adminRoutes.js`

**Endpoints**
- `GET /stats`
- `GET /users`
- `GET /users/:id`
- `PATCH /users/:id`
- `DELETE /users/:id`

### 17.6 `commentRoutes.js`

**Endpoints**
- `GET /recent`
- `GET /:movieSlug`
- `POST /`
- `PUT /:id`
- `DELETE /:id`

**Cách triển khai / mở rộng routes**
- Tạo validator trước.
- Tạo controller handler.
- Mount route vào file tương ứng.
- Nếu là domain mới lớn, tạo route file riêng rồi mount trong `routes/v1/index.js`.

---

## 18. Controllers (`server/src/controllers`)

### 18.1 `authController.js`

**Vai trò**
- Layer HTTP cho auth flow.
- Gọi `authService`.
- Set/clear refresh cookie.

**Export chính**
- `register`
- `login`
- `refresh`
- `logout`
- `logoutAll`
- `me`

**Giải thích**
- Controller mỏng, business logic ở service.
- Cookie config khác giữa dev/prod.

### 18.2 `movieController.js`

**Vai trò**
- Layer HTTP cho movie endpoints.
- Gọi `kkphimService` cho upstream data.
- Tính trending / record view.

**Export chính**
- `getNewMovies`
- `getAllMovies`
- `getMoviesByList`
- `getMovieDetail`
- `getByGenre`
- `getByCountry`
- `getByYear`
- `searchMovies`
- `getGenres`
- `getCountries`
- `recordView`
- `getTrending`

**Giải thích**
- `recordView` hỗ trợ cả guest và authenticated user.
- `getTrending` đọc cache trước, fallback sang aggregate DB.

### 18.3 `meController.js`

**Vai trò**
- History, favorites, profile của user hiện tại.

**Export chính**
- `saveHistory`
- `syncHistory`
- `getHistory`
- `addFavorite`
- `removeFavorite`
- `getFavorites`
- `updateProfile`

**Giải thích**
- Dùng `findOrCreate` để tránh duplicate.
- Sync history chọn bản mới hơn.
- Update password dựa vào hook hash của User model.

### 18.4 `adminController.js`

**Vai trò**
- Dashboard stats cho admin.

**Export chính**
- `getStats`

### 18.5 `userController.js`

**Vai trò**
- User management phía admin.

**Export chính**
- `getUsers`
- `getUserById`
- `updateUser`
- `deleteUser`

### 18.6 `commentController.js`

**Vai trò**
- CRUD comment.

**Export chính**
- `getRecentComments`
- `getMovieComments`
- `createComment`
- `updateComment`
- `deleteComment`

**Giải thích**
- Reply chỉ hỗ trợ 1 cấp.
- Owner hoặc admin mới sửa/xóa.

---

## 19. Services (`server/src/services`)

### 19.1 `authService.js`

**Vai trò**
- Business logic auth.

**Chức năng**
- register user
- login user
- refresh tokens
- logout current device
- logout all devices

**Giải thích**
- Password hash bằng bcrypt.
- Refresh token lưu hash trong DB.
- Token rotation khi refresh.
- Có account lockout sau nhiều lần fail.

### 19.2 `kkphimService.js`

**Vai trò**
- Proxy/facade cho upstream KKPhim.
- File quan trọng nhất cho movie data.

**Code đại diện**

```js
async function cachedFetch(cacheKey, apiPath, ttl, transformer) {
  const cached = await cacheGet(cacheKey)
  if (cached) return cached

  const rawData = await fetchFromKKPhim(apiPath)
  const transformed = transformer(rawData)
  cacheSet(cacheKey, transformed, ttl).catch(() => {})
  return transformed
}
```

```js
async function fetchFromKKPhim(path, retries = MAX_RETRIES) {
  if (isCircuitOpen()) throw new AppError('Dịch vụ nguồn phim tạm thời không khả dụng', 503, 'UPSTREAM_ERROR')
  // retry + exponential backoff
}
```

**Hàm chính**
- `getNewMovies`
- `getAllMovies`
- `getMoviesByList`
- `getMovieDetail`
- `getByGenre`
- `getByCountry`
- `getByYear`
- `searchMovies`
- `getGenres`
- `getCountries`

**Giải thích**
- Cache-first strategy.
- Redis trước, memory fallback sau.
- Retry cho timeout/5xx.
- Circuit breaker khi upstream fail liên tiếp.
- Transform payload về format nội bộ.

**Cách triển khai / mở rộng**
- Thêm endpoint mới từ KKPhim.
- Đặt cache key + TTL.
- Thêm transformer phù hợp.
- Trả về format ổn định cho frontend.

### 19.3 `kkphimTransformer.js`

**Vai trò**
- Chuẩn hóa payload upstream.

**Giải thích**
- Tách logic mapping data khỏi service.
- Normalize image URL.
- Map list/detail/episode sang schema app dùng.

**Cách triển khai / mở rộng**
- Nếu upstream đổi schema, sửa ở đây để frontend không bị ảnh hưởng lớn.

---

## 20. Models (`server/src/models`)

### 20.1 `models/index.js`

**Vai trò**
- Gom models và khai báo associations.

**Association chính**
- `User hasMany RefreshToken`
- `User hasMany Favorite`
- `User hasMany WatchHistory`
- `User hasMany MovieView`
- `User hasMany Comment`
- `Comment hasMany Comment` (replies)

### 20.2 `User.js`

**Vai trò**
- Model user account.

**Field chính**
- username, email, password, role, avatar
- isActive, loginAttempts, lockedUntil, deletedAt

**Method chính**
- `comparePassword()`
- `isLocked()`
- `toSafeJSON()`

### 20.3 `RefreshToken.js`

**Vai trò**
- Lưu refresh token hash.

### 20.4 `Favorite.js`

**Vai trò**
- Lưu phim yêu thích.
- Unique theo `(user_id, movie_slug)`.

### 20.5 `WatchHistory.js`

**Vai trò**
- Lưu continue watching / history.
- Unique theo `(user_id, movie_slug, episode)`.

### 20.6 `MovieView.js`

**Vai trò**
- Analytics lượt xem.
- Hỗ trợ cả guest lẫn logged-in user.

### 20.7 `Comment.js`

**Vai trò**
- Bình luận theo phim.
- Có `parentId` cho reply.
- Dùng paranoid delete.

**Cách triển khai / mở rộng models**
- Tạo file model mới.
- Export trong `models/index.js`.
- Thêm association nếu cần.
- Thêm migration/seed nếu dự án dùng ở môi trường có migration flow.

---

## 21. Middleware (`server/src/middleware`)

### 21.1 `auth.js`

**Vai trò**
- JWT auth middleware.

**Export**
- `authenticate`
- `optionalAuth`

### 21.2 `authorize.js`

**Vai trò**
- Check role.

**Code đại diện**

```js
module.exports = (...roles) => (req, res, next) => {
  if (!roles.includes(req.user.role)) return next(new AppError('Forbidden', 403, 'AUTH_FORBIDDEN'))
  next()
}
```

### 21.3 `errorHandler.js`

**Vai trò**
- Định nghĩa `AppError`.
- notFound handler.
- global error handler.

### 21.4 `requestId.js`

**Vai trò**
- Gắn `req.id` cho mỗi request.
- Trả `X-Request-Id` lại response.

### 21.5 `rateLimiter.js`

**Vai trò**
- Giới hạn request rate.
- Hiện global limiter đang bị comment ở `index.js`.

### 21.6 `validate.js`

**Vai trò**
- Wrapper chung cho `express-validator`.

---

## 22. Validators (`server/src/validators`)

### 22.1 `authValidators.js`
- validate register
- validate login

### 22.2 `movieValidators.js`
- validate page
- validate slug
- validate year
- validate search keyword

### 22.3 `userValidators.js`
- validate update profile
- avatar URL
- đổi password

### 22.4 `adminValidators.js`
- validate list users
- validate update user
- validate userId

### 22.5 `commentValidators.js`
- validate create/update comment

**Cách triển khai / mở rộng validators**
- Mỗi endpoint mới nên có validator riêng.
- Tách rule reusable nếu nhiều route dùng chung.

---

## 23. Utils (`server/src/utils`)

### 23.1 `logger.js`

**Vai trò**
- Cấu hình Pino logger.

### 23.2 `response.js`

**Vai trò**
- Chuẩn hóa response.

**Code đại diện**

```js
sendSuccess(res, data, meta, statusCode)
sendError(res, message, code, statusCode, errors)
```

**Format chuẩn**

```json
{
  "success": true,
  "data": {},
  "meta": {}
}
```

### 23.3 `jwt.js`

**Vai trò**
- generate/verify access token
- generate opaque refresh token
- parse refresh expiry

### 23.4 `cache.js`

**Vai trò**
- API cache thống nhất cho Redis hoặc memory fallback.

**Export**
- `cacheGet`
- `cacheSet`
- `cacheDel`
- `cacheFlush`

---

## 24. Jobs (`server/src/jobs`)

### 24.1 `jobs/index.js`

**Vai trò**
- Đăng ký cron jobs.

**Schedule chính**
- clean expired tokens: hằng ngày 3:00 AM
- update trending: mỗi 15 phút
- clean old history: Chủ nhật 4:00 AM

### 24.2 `cleanExpiredTokens.js`
- xóa refresh token hết hạn hoặc revoke quá lâu

### 24.3 `cleanOldHistory.js`
- dọn watch_history cũ
- dọn movie_views cũ

### 24.4 `updateTrending.js`
- aggregate view 7 ngày gần nhất
- cache kết quả trending

---

## 25. Luồng triển khai feature mới theo codebase hiện tại

### 25.1 Backend feature

Pattern:
1. validator
2. route
3. controller
4. service/model
5. response chuẩn
6. test
7. update swagger + document

**Code mẫu**

```js
// validators/example.js
exports.validateExample = [
  query('page').optional().isInt({ min: 1 }).toInt(),
]
```

```js
// controllers/exampleController.js
exports.getExample = async (req, res, next) => {
  try {
    const data = await exampleService.getData(req.query.page)
    sendSuccess(res, data)
  } catch (error) {
    next(error)
  }
}
```

```js
// routes/v1/exampleRoutes.js
router.get('/', validateExample, exampleController.getExample)
```

### 25.2 Frontend feature

Pattern:
1. API wrapper
2. hook
3. component/page
4. loading/error/empty state
5. SEO nếu là page

**Code mẫu**

```js
// api/exampleApi.js
export const getExample = (page = 1) => api.get(`/example?page=${page}`)
```

```js
// hooks/useExample.js
export const useExample = (page = 1) =>
  useQuery({
    queryKey: ['example', page],
    queryFn: () => exampleApi.getExample(page).then((r) => r.data.data),
  })
```

```jsx
// components/ExampleSection.jsx
function ExampleSection() {
  const { data, isLoading, isError } = useExample()
  if (isLoading) return <SkeletonCard />
  if (isError) return <ErrorFallback />
  return <MovieGrid movies={data?.items || []} />
}
```

---

## 26. Kết luận

Codebase này có pattern khá rõ:

### Client
- page orchestrates feature
- hook quản lý API/caching
- API layer bọc backend endpoints
- Zustand giữ state app/player/auth
- services giữ browser persistence logic

### Server
- route → validator → controller → service/model → response
- movie data proxy qua KKPhim service
- auth logic nằm ở authService
- cache + cron + analytics tách riêng

### Điều quan trọng nhất khi tiếp tục phát triển
1. Không để frontend phụ thuộc trực tiếp upstream movie API.
2. Giữ response backend ổn định.
3. Dùng TanStack Query cho server state.
4. Dùng Zustand cho UI/app state ngắn hạn.
5. Feature mới nên đi đúng pattern đang có để codebase không bị rối.

---

## 27. File inventory nhanh

### Client đã quét
- `main.jsx`
- `App.jsx`
- `index.css`
- `api/axiosConfig.js`
- `api/authApi.js`
- `api/movieApi.js`
- `api/userApi.js`
- `api/commentApi.js`
- `hooks/useAuth.js`
- `hooks/useMovies.js`
- `hooks/usePlayer.js`
- `hooks/useComments.js`
- `store/authStore.js`
- `store/playerStore.js`
- `store/uiStore.js`
- `services/watchProgressService.js`
- `services/guestId.js`
- `pages/Home.jsx`
- `pages/MovieDetail.jsx`
- `pages/MoviePlayerPage.jsx`
- `pages/SearchPage.jsx`
- `pages/Profile.jsx`
- `pages/Login.jsx`
- `pages/MovieListPage.jsx`
- `pages/ThungPhim.jsx`
- `pages/NotFound.jsx`
- `components/layout/*`
- `components/common/*`
- `components/ui/*`
- `components/home/*`
- `components/movie/*`
- `__tests__/setup.js`
- `__tests__/authStore.test.js`

### Server đã quét
- `index.js`
- `config/*`
- `routes/v1/*`
- `controllers/*`
- `services/*`
- `models/*`
- `middleware/*`
- `validators/*`
- `utils/*`
- `jobs/*`

---

Nếu cần, tài liệu này có thể tiếp tục tách thành:
1. `client-source-guide.md`
2. `server-source-guide.md`
3. `auth-flow-guide.md`
4. `player-watch-progress-guide.md`
5. `deployment-operations-guide.md`
