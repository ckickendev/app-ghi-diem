# Tổng quan mã nguồn: App Ghi Điểm Promax (`mark-count`)

> Tài liệu tóm tắt toàn bộ kiến trúc, tính năng, luồng dữ liệu và các lưu ý kỹ thuật của dự án trong thư mục `app-ghi-diem`.

---

## 1. Giới thiệu chung

- **Tên ứng dụng:** `App Ghi Điểm Promax`
- **Slug / Package:** `mark-count` | Android package: `com.app.markcount` (`version: 1.0.0`, `versionCode: 2`)
- **URL Scheme:** `markcount`
- **Mục đích:** Ứng dụng di động hỗ trợ ghi điểm theo từng ván cho các trò chơi tính điểm **tổng bằng 0 (zero-sum)** — đặc biệt phù hợp với các trò chơi bài tụ họp dịp Tết tại Việt Nam (Tiến Lên, Phỏm/Tá Lả, Ba Cây, Xì Dách, Mậu Binh...).
- **Ngôn ngữ giao diện:** Tiếng Việt.
- **Điểm nhấn:** Hỗ trợ chọn chủ đề (mặc định chủ đề Tết), phát nhạc nền Tết cục bộ, ẩn/hiện tổng điểm trong lúc chơi để giữ kịch tính, và tự động lưu lịch sử trận đấu trên thiết bị.

---

## 2. Công nghệ & Thư viện chính

| Hạng mục | Công nghệ / Thư viện | Phiên bản |
| --- | --- | --- |
| Framework | React Native + Expo SDK | `0.81.5` / `~54.0.31` |
| UI & Ngôn ngữ | React + TypeScript (`strict: true`) | `19.1.0` / `~5.9.2` |
| Navigation | Expo Router (file-based routing, Bottom Tabs + Stack) | `~6.0.21` |
| State Management | React Context API (`GameContext`) | Built-in |
| Lưu trữ cục bộ | `@react-native-async-storage/async-storage` | `2.2.0` |
| Âm thanh | `expo-audio` (`useAudioPlayer`) | `~1.1.1` |
| Icon | `lucide-react-native` | `^0.562.0` |
| Styling | React Native `StyleSheet` thuần | Built-in |
| Build & Deploy | EAS Build (`eas.json`), `expo-build-properties` | CLI `>= 16.28.0` |

**Cấu hình nổi bật trong `app.json`:**
- Bật New Architecture (`newArchEnabled: true`), React Compiler (`reactCompiler: true`) và Typed Routes (`typedRoutes: true`).
- Khóa hướng màn hình dọc (`orientation: "portrait"`), bật `edgeToEdgeEnabled: true` trên Android.
- Chặn 2 quyền Android `FOREGROUND_SERVICE` và `FOREGROUND_SERVICE_MEDIA_PLAYBACK` thông qua `expo-build-properties` (chỉ giữ `MODIFY_AUDIO_SETTINGS`).

---

## 3. Cấu trúc thư mục

```text
app-ghi-diem/
├── app/                              # Expo Router (file-based routing)
│   ├── _layout.tsx                   # Root layout: SafeAreaProvider, GameProvider, ẩn SplashScreen
│   ├── index.tsx                     # Redirect mặc định sang /(tabs)/history
│   └── (tabs)/
│       ├── _layout.tsx               # Bottom Tabs (Lịch Sử, Cài Đặt) + overlay ảnh nền theme
│       ├── setting.tsx               # Màn hình tab Cài Đặt
│       └── history/
│           ├── _layout.tsx           # Stack Navigator: list -> setup -> game
│           ├── list.tsx              # Danh sách lịch sử trận đấu (Hôm nay / Cũ hơn)
│           ├── setup.tsx             # Khởi tạo trận mới (tự động resetGame khi vào)
│           └── game.tsx              # Màn hình ghi điểm trận đấu
├── components/
│   ├── GameScreen.tsx                # Màn hình chính xử lý ghi điểm, tổng kết, auto-save
│   ├── SetupScreen.tsx               # Thiết lập số người chơi (2-8), tên, giới hạn vòng
│   ├── SettingScreen.tsx             # Chọn chủ đề (Dark/Light/Tet) & nhạc nền
│   ├── NewRoundModal.tsx             # Modal nhập điểm ván mới (ràng buộc tổng = 0)
│   ├── Game/
│   │   ├── PlayerHeader.tsx          # Header hiển thị avatar, tên (sửa inline), tổng điểm
│   │   ├── RoundsList.tsx            # Danh sách điểm các ván & nút xóa ván
│   │   ├── ScoreInputRow.tsx         # Dòng nhập điểm từng người chơi trong modal
│   │   └── GameSummary.tsx           # Thẻ xếp hạng tổng kết khi kết thúc trận
│   ├── Setup/
│   │   └── PlayerInputRow.tsx        # Dòng nhập tên người chơi + avatar màu
│   ├── custom/
│   │   └── SwitchCustom.tsx          # Toggle switch tùy biến dùng Animated API
│   └── expo-template/                # Các component mẫu từ create-expo-app (chưa dùng)
├── context/
│   └── GameContext.tsx               # Global state, xử lý nhạc nền & lưu AsyncStorage
├── constants/
│   └── theme.ts                      # Định nghĩa bảng màu Colors (light, dark, tet) & Fonts
├── hooks/                            # Hook mẫu của Expo (use-color-scheme, use-theme-color)
├── assets/
│   ├── images/                       # Icon app, splash, empty-history.png
│   ├── sounds/                       # 2 bài nhạc Tết MP3 cục bộ
│   └── theme/                        # 3 ảnh nền: dark.png, light.png, tet.png
├── app.json / eas.json / package.json / tsconfig.json / eslint.config.js
└── my-release-key.keystore           # Keystore ký bản Android release
```

---

## 4. Luồng hoạt động & Tính năng chính

```mermaid
flowchart TD
    A["Khởi động app (app/_layout.tsx)"] --> B["Đọc AsyncStorage & ẩn SplashScreen"]
    B --> C["Redirect sang Tab Lịch Sử (history/list.tsx)"]
    C --> D["Xem trận Hôm nay / Cũ hơn"]
    C --> E["Bấm 'Bắt đầu' -> Setup (history/setup.tsx)"]
    C --> F["Chuyển Tab Cài Đặt (setting.tsx)"]
    D -->|"Chọn trận cũ / đang chơi"| G["Màn hình Tính điểm (history/game.tsx)"]
    E -->|"Nhập 2-8 người chơi & giới hạn vòng"| G
    G --> H["Tạo ván mới (NewRoundModal - Tổng = 0)"]
    H -->|"Lưu ván & Auto-save"| G
    G -->|"Kết thúc / Đạt giới hạn vòng"| I["Hiển thị Bảng xếp hạng (GameSummary)"]
    I -->|"Ván mới (giữ tên)"| G
```

### 4.1. Quản lý lịch sử (`app/(tabs)/history/list.tsx`)
- Phân loại danh sách trận đấu theo 2 tab lọc: **Hôm nay** (`>= 00:00` ngày hiện tại) và **Cũ hơn**, sắp xếp giảm dần theo thời gian.
- Mỗi thẻ trận đấu (`GameSession`) hiển thị:
  - Thời gian định dạng `vi-VN`.
  - Badge trạng thái: `Đang chơi` (trận khớp `currentGameId`), `Đã xong` (`isEnded: true`), hoặc `Chưa xong`.
  - Người dẫn đầu / người thắng kèm điểm cao nhất.
  - Tổng điểm của từng người chơi.
- Chạm vào thẻ sẽ mở lại trận đấu trong `GameScreen`. Khi chưa có dữ liệu, hiển thị ảnh `empty-history.png`.

### 4.2. Thiết lập trận mới (`SetupScreen.tsx` & `setup.tsx`)
- Tự động gọi `resetGame(true)` khi mở màn hình để xóa dữ liệu trận cũ và tên người chơi.
- Hỗ trợ tùy chỉnh từ **2 đến 8 người chơi** (mặc định 4 người), tự cấp màu avatar từ bảng 8 màu có sẵn.
- Hỗ trợ bật/tắt **Giới hạn số vòng** (`isRoundLimitEnabled`, mặc định `10` vòng).
- Bắt buộc có tối thiểu **2 người chơi đã nhập tên** mới cho phép bắt đầu.

### 4.3. Ghi điểm & Tổng kết (`GameScreen.tsx` & `NewRoundModal.tsx`)
- **Ẩn/hiện tổng điểm:** Mặc định tổng điểm trên `PlayerHeader` được ẩn đi khi đang chơi; người dùng có thể bấm nút hình con mắt ở góc dưới phải để xem/ẩn nhanh, hoặc tổng điểm sẽ tự hiện khi kết thúc trận.
- **Sửa tên trực tiếp:** Có thể bấm icon chỉnh sửa cạnh tên người chơi ngay trong lúc đang chơi.
- **Nhập điểm Zero-Sum (`NewRoundModal`):**
  - Chấp nhận số nguyên âm và dương (`/^-?\d*$/`).
  - Tính tổng điểm ván hiện tại theo thời gian thực (`currentSum`).
  - Chỉ cho phép nhấn **"Lưu ván"** khi `currentSum === 0`.
- **Quản lý ván:** Danh sách `RoundsList` hiển thị điểm từng ván (màu xanh cho `>= 0`, màu đỏ cho `< 0`), cho phép xóa từng ván (có hộp thoại xác nhận) khi trận chưa kết thúc.
- **Tự động kết thúc & Tổng kết:** Khi bấm **"Kết thúc"** hoặc số ván đạt `roundLimit` (nếu bật), ứng dụng hiện `GameSummary` xếp hạng từ cao đến thấp (`#1`, `#2`...).
- **Tự động lưu (Auto-save):** Mỗi khi `rounds` hoặc `gameEnded` thay đổi (và có ít nhất 1 ván), `GameScreen` tự động gọi `saveCurrentGame()` để cập nhật vào lịch sử.
- **Chơi ván mới:** Nút **"Ván mới"** sau khi kết thúc sẽ lưu trận hiện tại và reset ván về rỗng nhưng **giữ nguyên danh sách tên người chơi**.

### 4.4. Cài đặt Chủ đề & Âm thanh (`SettingScreen.tsx`)
- **Chủ đề (Theme):** Chọn giữa `Dark`, `Light` và `Tet` (mặc định `Tet`). Ảnh nền tương ứng được phủ mờ (`opacity: 0.05`) lên toàn bộ giao diện tab.
- **Âm thanh:** Chọn giữa 2 file nhạc nền MP3 có sẵn (`Ngày xuân long phụng sum vay`, `Ai chuyện cũ bán không`) và bật/tắt nhạc nền qua `CustomSwitch`. Tự động tạm dừng nhạc khi ứng dụng xuống nền (`AppState`).

---

## 5. Mô hình dữ liệu & Lưu trữ (`context/GameContext.tsx`)

### Kiểu dữ liệu cốt lõi
```ts
export interface Player {
  name: string;
  avatar: string; // Mã màu HEX từ bảng 8 màu
}

interface Round {
  id: number;       // Timestamp Date.now()
  scores: number[]; // Mảng điểm tương ứng theo index của players
}

export interface GameSession {
  id: number;       // Timestamp tạo trận
  date: string;     // ISO string cập nhật lần cuối
  players: Player[];
  rounds: Round[];
  isEnded: boolean;
}
```

### Lưu trữ cục bộ (`AsyncStorage`)
- **`@game_data`**: Lưu toàn bộ trạng thái hiện tại gồm `players`, `rounds`, `gameEnded`, `theme`, `currentGameId`, `currentSound`, `isPlaySong`, `roundLimit`, `isRoundLimitEnabled`.
- **`@game_history`**: Lưu mảng `GameSession[]`.
- Toàn bộ thay đổi state (sau khi `isLoaded === true`) đều tự động được đồng bộ xuống `AsyncStorage`.

---

## 6. Tóm tắt trách nhiệm các file chính

| File | Vai trò |
| --- | --- |
| `context/GameContext.tsx` | Trung tâm quản lý state toàn app, audio player (`expo-audio`), đọc/ghi `AsyncStorage`, các hàm `saveCurrentGame`, `resetGame`, `loadGame`, `updatePlayerCount`. |
| `app/_layout.tsx` | Bọc `SafeAreaProvider` & `GameProvider`, giữ `SplashScreen` cho tới khi tải xong dữ liệu từ `AsyncStorage`. |
| `app/(tabs)/_layout.tsx` | Khai báo 2 tab (`Lịch Sử`, `Cài Đặt`) và lớp overlay ảnh nền theme. |
| `app/(tabs)/history/list.tsx` | Màn hình danh sách lịch sử, lọc theo ngày và mở lại trận đấu. |
| `components/SetupScreen.tsx` | Form cấu hình số lượng người chơi, tên người chơi và giới hạn số vòng. |
| `components/GameScreen.tsx` | Điều phối giao diện trận đấu: header, danh sách ván, modal nhập điểm, tổng kết và auto-save. |
| `components/NewRoundModal.tsx` | Nhập điểm từng người chơi và kiểm tra điều kiện tổng điểm bằng `0`. |
| `components/Game/PlayerHeader.tsx` | Hiển thị cột người chơi, chỉnh sửa tên inline và ẩn/hiện tổng điểm. |
| `components/Game/RoundsList.tsx` | Hiển thị điểm chi tiết từng ván và cho phép xóa ván. |
| `components/Game/GameSummary.tsx` | Bảng xếp hạng tổng kết cuối trận. |
| `components/SettingScreen.tsx` | Giao diện chọn theme và bài nhạc nền / tắt mở nhạc. |

---

## 7. Các lỗi tiềm ẩn & Điểm cần cải thiện (Code Review)

Trong quá trình đọc mã nguồn, có một số vấn đề đáng chú ý cần lưu ý khi bảo trì hoặc nâng cấp:

1. **Nguy cơ crash khi để trống tên một số người chơi (`SetupScreen.tsx` -> `ScoreInputRow.tsx` & `list.tsx`):**
   - `SetupScreen` chỉ kiểm tra có ít nhất 2 người chơi đã điền tên (`validPlayers.length >= 2`), nhưng **không loại bỏ các slot bị bỏ trống tên** khỏi mảng `players`.
   - Khi mở `NewRoundModal`, `ScoreInputRow.tsx` gọi `player.name[0].toUpperCase()` — nếu có người chơi tên rỗng (`""`), `player.name[0]` là `undefined` và sẽ gây crash ứng dụng (`TypeError`).
   - Tại `list.tsx`, biểu thức `item.players.filter(p => p.name).map((p, idx) => ... totals[idx])` làm lệch chỉ số `idx` so với mảng `totals` gốc nếu người bị bỏ trống tên không nằm ở cuối danh sách.
2. **Mở lại trận đã kết thúc làm mất trạng thái `Đã xong` (`GameContext.tsx`):**
   - Hàm `loadGame(session)` luôn đặt `setGameEnded(false)` thay vì `setGameEnded(session.isEnded)`. Khi vào `GameScreen`, hiệu ứng auto-save lập tức ghi đè lại `isEnded: false` lên trận đó trong lịch sử.
3. **Logic phát nhạc nền chưa chạy ngay khi mở app (`GameContext.tsx`):**
   - Trong `useEffect` khởi tạo/đổi nhạc, code gọi `player.replace(...)`, đặt `player.loop = false` và `player.muted = !isPlaySong`, nhưng **không gọi `player.play()`**. Nhạc chỉ thực sự bắt đầu phát khi có sự kiện `AppState` chuyển sang `'active'` (ví dụ thu nhỏ app rồi quay lại) và sẽ không tự lặp lại khi hết bài.
4. **Giới hạn vòng có thể bị đặt về `0` (`SetupScreen.tsx`):**
   - `onChangeText` gán `parseInt(text) || 0`. Nếu người dùng bật giới hạn vòng và xóa ô nhập liệu (hoặc nhập `0`), ngay sau ván đầu tiên điều kiện `newRounds.length >= roundLimit` sẽ đúng và kết thúc game ngay lập tức.
5. **Theme mới chỉ áp dụng một phần giao diện:**
   - Lựa chọn `Dark / Light / Tet` hiện chỉ đổi ảnh overlay mờ (`opacity: 0.05`) trong `app/(tabs)/_layout.tsx`; màu sắc nền và header của các màn hình (`#e20035ff`, `#166534`, `#f9fafb`, `Colors.tet`) vẫn đang được gán cứng (hardcode).
6. **Chưa có tính năng xóa lịch sử / sửa điểm ván:**
   - Người dùng hiện chưa thể xóa các trận cũ trong màn Lịch sử hoặc chỉnh sửa điểm của một ván đã lưu (chỉ có thể xóa ván rồi nhập lại).
7. **Bảo mật & Dọn dẹp dự án:**
   - File `my-release-key.keystore` đang nằm trực tiếp trong thư mục dự án, trong khi `.gitignore` mới chỉ chặn `*.jks` mà **chưa chặn `*.keystore`**. Cần thêm `*.keystore` vào `.gitignore` và tuyệt đối không commit lên repository công khai.
   - Các file mẫu từ template Expo (`components/expo-template/*`, `hooks/*`, ảnh `react-logo*.png`, `README.md` mặc định) hiện không được sử dụng trong app, có thể dọn dẹp để source gọn hơn.

---

## 8. Chạy & Build dự án

Thực thi trong thư mục `app-ghi-diem`:

```bash
# Cài đặt dependencies
npm install

# Khởi chạy Expo Dev Server
npm start

# Chạy trực tiếp trên từng nền tảng
npm run android
npm run ios
npm run web

# Kiểm tra lint
npm run lint
```

Build qua EAS (`eas.json`):
```bash
eas build --profile preview --platform android
eas build --profile production --platform android
```
