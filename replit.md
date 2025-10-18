# Hệ Thống Quản Lý Đoàn Viên

## Tổng Quan
Ứng dụng web hiện đại để quản lý thông tin đoàn viên với giao diện đẹp mắt, chuyên nghiệp và hỗ trợ tiếng Việt đầy đủ. Hệ thống cung cấp các tính năng quản lý toàn diện bao gồm thống kê, tìm kiếm, lọc dữ liệu và xuất báo cáo.

## Mục Tiêu
- Quản lý thông tin đoàn viên một cách hiệu quả và chuyên nghiệp
- Cung cấp giao diện trực quan, dễ sử dụng với thiết kế hiện đại
- Theo dõi và phân tích thống kê đoàn viên
- Hỗ trợ tìm kiếm, lọc và xuất dữ liệu linh hoạt

## Trạng Thái Hiện Tại
**Giai đoạn**: Phát triển MVP
- ✅ Hoàn thành thiết kế schema và giao diện người dùng
- 🚧 Đang triển khai backend API
- ⏳ Chưa tích hợp frontend-backend

## Thay Đổi Gần Đây
- **2025-10-18**: Khởi tạo dự án với schema đầy đủ và tất cả components React
- Tạo bảng điều khiển với thống kê và biểu đồ
- Xây dựng trang danh sách đoàn viên với tìm kiếm, lọc và xuất CSV
- Triển khai trang thống kê chi tiết với nhiều loại biểu đồ
- Thiết lập theme provider cho chế độ sáng/tối

## Kiến Trúc Dự Án

### Tech Stack
**Frontend**:
- React với TypeScript
- Wouter (routing)
- TanStack Query (data fetching)
- Shadcn UI + Tailwind CSS (UI components)
- Recharts (data visualization)
- React Hook Form + Zod (form validation)

**Backend**:
- Express.js
- In-memory storage (MemStorage)
- Drizzle ORM schemas for type safety

### Cấu Trúc Thư Mục
```
├── client/
│   ├── src/
│   │   ├── components/       # Reusable UI components
│   │   │   ├── ui/           # Shadcn components
│   │   │   ├── app-sidebar.tsx
│   │   │   ├── member-form-dialog.tsx
│   │   │   ├── theme-provider.tsx
│   │   │   └── theme-toggle.tsx
│   │   ├── pages/            # Page components
│   │   │   ├── dashboard.tsx
│   │   │   ├── members.tsx
│   │   │   ├── statistics.tsx
│   │   │   └── not-found.tsx
│   │   ├── lib/              # Utilities
│   │   ├── App.tsx           # Main app with routing
│   │   └── index.css         # Global styles
├── server/
│   ├── routes.ts             # API routes
│   └── storage.ts            # Data storage interface
├── shared/
│   └── schema.ts             # Shared type definitions
└── design_guidelines.md      # UI/UX design specifications
```

## Data Model

### Member Schema
```typescript
{
  id: string (auto-generated UUID)
  fullName: string
  memberId: string (unique)
  email: string
  phone: string
  dateOfBirth: string (YYYY-MM-DD)
  joinDate: string (YYYY-MM-DD)
  status: 'active' | 'inactive' | 'pending'
  category: string ('Đoàn viên chính thức' | 'Đoàn viên dự bị' | 'Đoàn viên mới')
  address: string
  notes: string (optional)
}
```

## Tính Năng Chính

### 1. Bảng Điều Khiển
- Thẻ thống kê tổng quan (tổng đoàn viên, hoạt động, mới tham gia, chờ duyệt)
- Biểu đồ tăng trưởng theo tháng
- Biểu đồ phân loại đoàn viên
- Empty state khi chưa có dữ liệu

### 2. Danh Sách Đoàn Viên
- Bảng hiển thị đầy đủ thông tin
- Tìm kiếm theo tên, mã, email
- Lọc theo trạng thái và phân loại
- Thêm/sửa/xóa đoàn viên
- Xuất danh sách ra CSV
- Avatar với chữ cái đầu tên

### 3. Thống Kê Chi Tiết
- Thống kê tổng hợp với 4 chỉ số chính
- Biểu đồ xu hướng tăng trưởng 12 tháng
- Biểu đồ phân bố theo trạng thái
- Biểu đồ phân loại đoàn viên
- Biểu đồ phân bố độ tuổi

### 4. Giao Diện
- Sidebar navigation với logo và menu
- Dark/Light mode với transition mượt mà
- Responsive design cho mobile và desktop
- Loading states và skeleton screens
- Toast notifications cho actions
- Vietnamese language support

## API Routes (Planned)
- `GET /api/members` - Lấy danh sách tất cả đoàn viên
- `POST /api/members` - Tạo đoàn viên mới
- `PATCH /api/members/:id` - Cập nhật thông tin đoàn viên
- `DELETE /api/members/:id` - Xóa đoàn viên

## Storage Interface
```typescript
interface IStorage {
  getAllMembers(): Promise<Member[]>
  getMember(id: string): Promise<Member | undefined>
  getMemberByMemberId(memberId: string): Promise<Member | undefined>
  createMember(member: InsertMember): Promise<Member>
  updateMember(id: string, member: Partial<InsertMember>): Promise<Member>
  deleteMember(id: string): Promise<void>
}
```

## Design Tokens
- Primary color: Blue (220, 90%, 56%) - Professional and trustworthy
- Font: Inter - Clean and modern
- Border radius: Small (6px for md) - Contemporary look
- Spacing: Consistent padding (p-4 to p-6 for cards)
- Charts: Multi-color palette for data visualization

## Workflow
- `Start application`: Chạy `npm run dev` để khởi động Vite dev server và Express backend

## Ghi Chú
- Ứng dụng sử dụng in-memory storage cho development
- Tất cả text trong UI đều bằng tiếng Việt
- Form validation toàn diện với Zod
- Responsive và accessibility được ưu tiên
- Dark mode hoàn chỉnh cho tất cả components
