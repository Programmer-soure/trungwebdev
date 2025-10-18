# Design Guidelines: Union Member Management System

## Design Approach
**Selected Approach**: Design System + Modern Dashboard References  
**Primary Inspiration**: Linear (clean data management) + Notion (database views) + Material Design (components)  
**Rationale**: Utility-focused application requiring efficient data management with modern, visually appealing aesthetics

## Core Design Principles
- **Clarity First**: Information hierarchy prioritizes quick scanning and data comprehension
- **Efficient Workflows**: Minimize clicks for common tasks (add member, search, edit)
- **Visual Polish**: Clean, modern aesthetic that elevates traditional admin interfaces
- **Data Density Balance**: Show sufficient information without overwhelming users

## Color Palette

### Light Mode
- **Background**: 0 0% 98% (primary), 0 0% 100% (cards/surfaces)
- **Primary Brand**: 220 90% 56% (vibrant blue - trust and professionalism)
- **Text**: 220 15% 20% (primary), 220 10% 45% (secondary)
- **Borders**: 220 13% 91%
- **Success**: 142 71% 45%
- **Warning**: 38 92% 50%
- **Error**: 0 84% 60%

### Dark Mode
- **Background**: 222 47% 11% (primary), 217 33% 17% (cards/surfaces)
- **Primary Brand**: 217 91% 60%
- **Text**: 210 40% 98% (primary), 215 20% 65% (secondary)
- **Borders**: 217 33% 23%

## Typography
- **Primary Font**: Inter (via Google Fonts) - exceptional readability for data-heavy interfaces
- **Headings**: Font weights 600-700, sizes from text-2xl (dashboard titles) to text-sm (card headers)
- **Body Text**: Font weight 400-500, text-sm to text-base
- **Data/Numbers**: Font weight 500-600 for emphasis, tabular-nums for alignment

## Layout System
**Tailwind Spacing Units**: Primarily use 2, 4, 6, 8, 12, 16, 20 for consistent rhythm
- **Component Padding**: p-4 to p-6 for cards, p-8 for main content areas
- **Spacing Between Elements**: space-y-4 for forms, space-y-6 for sections
- **Grid Gaps**: gap-4 for tight grids, gap-6 for spacious layouts

## Component Library

### Dashboard Layout
- **Sidebar Navigation**: Fixed left sidebar (w-64) with organization logo, main menu, user profile at bottom
- **Main Content Area**: Max-width container (max-w-7xl) with generous padding (px-8 py-6)
- **Top Bar**: Breadcrumb navigation, search bar, notification bell, user avatar

### Data Display Components
- **Statistics Cards**: Grid layout (grid-cols-1 md:grid-cols-2 lg:grid-cols-4) showing key metrics with icons, numbers (text-3xl font-bold), and trend indicators
- **Member Table**: Striped rows, sticky header, sortable columns, row hover states, action menu per row, pagination controls
- **Table Features**: Search input with icon, filter dropdowns, column visibility toggle, export button, bulk actions toolbar

### Forms
- **Input Fields**: Floating labels, clear focus states with primary color ring, helper text below inputs
- **Form Layout**: Two-column grid on desktop (grid-cols-1 md:grid-cols-2) with full-width for textareas
- **Buttons**: Primary (filled with primary color), Secondary (outline), Destructive (red for delete actions)
- **Validation**: Inline error messages in red, success indicators in green

### Navigation
- **Sidebar Menu Items**: Icon + text, hover background (subtle), active state (primary color background with reduced opacity)
- **Tabs**: Underline style for switching between views (All Members, Active, Inactive, etc.)

### Modals & Overlays
- **Add/Edit Member Modal**: Centered, max-w-2xl, backdrop blur, smooth entry/exit animations
- **Confirmation Dialogs**: Compact, centered, clear action buttons
- **Toast Notifications**: Top-right positioned, auto-dismiss, color-coded by type

## Key Features Layout

### Dashboard Page
- Hero statistics (4 cards): Total Members, Active This Month, New Registrations, Pending Approvals
- Recent Activity feed (list with avatars and timestamps)
- Quick actions section (floating action buttons for common tasks)
- Charts: Member growth over time (line chart), Member distribution by category (donut chart)

### Member List Page
- Search bar and filters in top toolbar (sticky)
- Table with columns: Avatar, Name, Member ID, Join Date, Status, Category, Actions
- Pagination with page size selector
- Floating "Add Member" button (bottom-right, primary color, with plus icon)

### Member Detail Page
- Profile header with large avatar, name, member ID, status badge
- Tab navigation: Overview, Activity Log, Documents, Edit Profile
- Information cards in grid layout showing member details
- Action buttons in header: Edit, Deactivate, Export Profile

## Animations
**Use Sparingly**:
- Subtle fade-in for page transitions (duration-200)
- Smooth slide-down for dropdowns and modals (duration-300)
- Hover lift effect on cards (translate-y-0.5 with shadow increase)
- Loading spinners for async operations

## Images
**No hero image required** - this is a dashboard application focused on data and functionality. Use:
- Placeholder avatars for members (generated with initials on colored backgrounds)
- Empty state illustrations when no data exists (simple, friendly SVG illustrations)
- Organization logo in sidebar header

## Vietnamese Language Considerations
- Ensure sufficient line-height (leading-relaxed) for Vietnamese diacritics
- Form labels accommodate longer Vietnamese text
- Date formats follow Vietnamese conventions (DD/MM/YYYY)

## Accessibility
- Consistent dark mode across all components including form inputs
- Minimum contrast ratio 4.5:1 for text
- Keyboard navigation for all interactive elements
- ARIA labels for icon-only buttons
- Focus indicators clearly visible in both modes