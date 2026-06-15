# 📋 TeamTask — Ứng dụng Quản lý Công việc Nhóm

> Ứng dụng Flutter đa nền tảng giúp nhóm lên kế hoạch, theo dõi và hoàn thành công việc một cách hiệu quả.

---

## ✨ Giới thiệu

**TeamTask** là ứng dụng quản lý công việc nhóm được xây dựng bằng **Flutter**, hỗ trợ chạy trên Android, iOS, Web và Windows. Ứng dụng cung cấp giao diện trực quan với nhiều chế độ xem khác nhau (danh sách, Kanban, Timeline), kênh chat nội bộ và bảng thống kê tiến độ nhóm.

---

## 🚀 Tính năng chính

| Màn hình | Mô tả |
|---|---|
| 📊 **Dashboard** | Tổng quan số liệu: tổng công việc, đang thực hiện, hoàn thành, quá hạn; biểu đồ tiến độ sprint |
| ✅ **Công việc** | Danh sách tác vụ với bộ lọc theo trạng thái (Chờ làm / Đang làm / Hoàn thành) và mức ưu tiên |
| 🗂 **Kanban** | Bảng Kanban kéo-thả chia theo cột `Todo → Doing → Done` |
| 👥 **Nhóm** | Quản lý thành viên, xem số công việc và vai trò từng người; lịch sử hoạt động nhóm |
| 📅 **Timeline** | Xem lịch trình và deadline dạng dòng thời gian |
| 💬 **Chat nhóm** | Nhắn tin nội bộ trong nhóm theo thời gian thực |
| 👤 **Tài khoản** | Quản lý thông tin cá nhân và cài đặt |

---

## 🏗 Kiến trúc & Cấu trúc thư mục

```
lib/
├── main.dart            # Điểm khởi động ứng dụng
├── models.dart          # Các model dữ liệu (Task, Message, TeamMember, GroupActivity)
├── theme.dart           # Hệ thống màu sắc, widget dùng chung (AppBadge, AppAvatar, AppCard)
├── responsive.dart      # Tiện ích responsive (isMobile, isCompactBar)
└── screens/
    ├── home_screen.dart       # Màn hình chính: Sidebar + Bottom Nav
    ├── dashboard_screen.dart  # Bảng điều khiển tổng quan
    ├── tasks_screen.dart      # Danh sách công việc
    ├── kanban_screen.dart     # Bảng Kanban
    ├── groups_screen.dart     # Quản lý nhóm & hoạt động
    ├── timeline_screen.dart   # Dòng thời gian / lịch trình
    ├── chat_screen.dart       # Chat nhóm
    └── account_screen.dart    # Tài khoản cá nhân
```

---

## 🎨 Thiết kế & Giao diện

- **Màu chủ đạo**: Tím-Indigo (`#7F77DD`) kết hợp sidebar tối (`#1E1E2E`)
- **Material Design 3** với `ColorScheme.fromSeed`
- **Responsive layout**: Sidebar trên tablet/desktop, Bottom Navigation Bar trên mobile
- **Avatar màu sắc**: Purple (Minh Hoàng), Teal (An Nhiên), Coral (Thu Linh)
- **Badge trạng thái**: Xanh lá = Hoàn thành · Vàng = Đang làm · Tím = Chờ làm · Đỏ = Ưu tiên cao

---

## 🛠 Công nghệ sử dụng

| Công nghệ | Phiên bản | Mô tả |
|---|---|---|
| [Flutter](https://flutter.dev) | SDK 3.x | Framework UI đa nền tảng |
| [Dart](https://dart.dev) | ^3.10.7 | Ngôn ngữ lập trình |
| `cupertino_icons` | ^1.0.8 | Icon bộ iOS |
| `flutter_lints` | ^6.0.0 | Kiểm tra chất lượng code |

---

## ⚡ Hướng dẫn cài đặt & chạy

### Yêu cầu
- [Flutter SDK](https://docs.flutter.dev/get-started/install) **3.x** trở lên
- Dart SDK **^3.10.7**
- Android Studio / VS Code với Flutter extension

### Các bước

```bash
# 1. Clone repository
git clone https://github.com/<your-username>/TeamWorkmanagerApp.git
cd TeamWorkmanagerApp

# 2. Cài đặt dependencies
flutter pub get

# 3. Kiểm tra thiết bị/emulator
flutter devices

# 4. Chạy ứng dụng
flutter run

# Hoặc chỉ định nền tảng cụ thể
flutter run -d chrome          # Web
flutter run -d windows         # Windows desktop
flutter run -d android         # Android emulator / thiết bị thật
```

### Build release

```bash
# Android APK
flutter build apk --release

# Web
flutter build web --release

# Windows
flutter build windows --release
```

---

## 📱 Nền tảng được hỗ trợ

| Nền tảng | Trạng thái |
|---|---|
| 🤖 Android | ✅ Hỗ trợ |
| 🍎 iOS | ✅ Hỗ trợ |
| 🌐 Web | ✅ Hỗ trợ |
| 🪟 Windows | ✅ Hỗ trợ |

---

## 📊 Mô hình dữ liệu

```dart
// Công việc
Task { id, title, status, priority, assignee, deadline, tag }

// Tin nhắn chat
Message { sender, text, isMine }

// Thành viên nhóm
TeamMember { name, initials, role, taskCount, avatarColorIndex }

// Hoạt động nhóm
GroupActivity { actor, action, detail, time, colorIndex }
```

---

## 👤 Thành viên nhóm (demo)

| Tên | Vai trò | Chữ tắt |
|---|---|---|
| Minh Hoàng | Admin | MH |
| An Nhiên | Thành viên | AN |
| Thu Linh | Thành viên | TL |

---

## 📄 Giấy phép

Dự án này được phát triển phục vụ mục đích **học tập và nghiên cứu**.

---

<div align="center">
  Made with ❤️ using Flutter
</div>
