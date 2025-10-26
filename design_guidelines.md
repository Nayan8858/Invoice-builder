# Dilux Global — Design Guidelines

## Design Approach

**Selected Approach:** Reference-Based (Linear + Stripe + Notion)

**Justification:** This SaaS invoicing platform requires the polished professionalism of modern productivity tools while maintaining visual distinctiveness through glassmorphic treatments. Drawing inspiration from Linear's clean interface hierarchy, Stripe's sophisticated use of gradients and depth, and Notion's intuitive content organization.

**Key Design Principles:**
1. **Professional Clarity** — Every element serves business users who need quick, confident interactions
2. **Progressive Disclosure** — Complex features (templates, AI, analytics) revealed contextually
3. **Spatial Depth** — Glassmorphic cards and layered UI create visual hierarchy without clutter
4. **Purposeful Motion** — Micro-interactions guide attention to status changes and confirmations

---

## Typography System

**Font Stack:** Inter for UI, Poppins for headings and emphasis

**Hierarchy:**
- **Display Headers (Dashboard titles, page headers):** text-4xl to text-5xl, font-bold, tracking-tight
- **Section Headers:** text-2xl to text-3xl, font-semibold
- **Card Titles/Labels:** text-lg, font-medium
- **Body Text (forms, descriptions):** text-base, font-normal
- **Metadata/Captions:** text-sm, font-normal
- **Micro-copy (badges, labels):** text-xs, font-medium, uppercase tracking-wide

**Reading Optimization:**
- Invoice form sections: max-w-4xl for comfortable scanning
- Analytics cards: Concise metrics with large numerals (text-3xl, font-bold)
- Email previews: max-w-prose for natural reading

---

## Layout System

**Spacing Primitives:** Use Tailwind units of **2, 4, 8, 12, 16** consistently
- Tight spacing (icons, badges): p-2, gap-2
- Standard component padding: p-4, p-6
- Card/section spacing: p-8, py-12
- Page margins: px-8, px-12

**Grid Structure:**
- **Desktop (lg+):** Persistent sidebar (w-64) + main content area
- **Tablet (md):** Collapsible sidebar with overlay backdrop
- **Mobile:** Bottom navigation bar + hamburger menu

**Container Strategy:**
- Dashboard grid: grid-cols-1 md:grid-cols-2 lg:grid-cols-3 for metric cards
- Invoice line items: Full-width table on desktop, stacked cards on mobile
- Template gallery: grid-cols-2 md:grid-cols-3 lg:grid-cols-4
- Forms: Single column max-w-2xl for optimal completion

---

## Component Library

### Navigation
**Sidebar (Desktop):**
- Fixed position with glassmorphic background treatment
- Navigation items with icon + label, hover state with subtle background fill
- Active state: emphasized background, accent indicator bar (left border)
- User profile card at bottom with avatar, name, plan badge

**Top Navbar:**
- Breadcrumb navigation (Dashboard > Create Invoice)
- Search bar (Premium only) with kbd shortcut indicator
- Notification bell with unread badge
- Currency toggle (₹/$ switcher)

### Dashboard Components

**Metric Cards (4 cards in hero area):**
- Glassmorphic container with subtle backdrop blur
- Large numeral (monthly revenue, invoice count) — text-4xl, font-bold
- Trend indicator (↑12% this month) with inline icon
- Micro chart (sparkline) embedded in card footer
- Grid: grid-cols-1 md:grid-cols-2 lg:grid-cols-4, gap-6

**Recent Invoices Table:**
- Zebra-striped rows with hover highlight
- Columns: Invoice #, Client, Amount, Status, Date, Actions
- Status badges: Pill-shaped with icon prefix (Paid/Pending/Sent)
- Quick action icons (View/Edit/Send/Download) in actions column
- Mobile: Transform to stacked cards with key info

**Analytics Charts:**
- Card containers with header (title + period selector dropdown)
- Chart.js canvas with gradient fills for area charts
- Legend positioned below charts for clarity
- 2-column layout on desktop: Revenue chart (left) + Client distribution pie (right)

### Invoice Builder

**Multi-Step Form Flow:**
- Progress indicator at top (Steps 1-4: Details → Items → Customize → Review)
- Each section in card container with clear header
- Auto-save indicator (floating badge, right corner)

**Invoice Header Section:**
- Two-column layout: Company logo upload (left), Client details (right)
- Logo preview with drag-drop zone (dashed border)
- Input fields with floating labels
- Invoice number auto-generated, displayed as read-only badge

**Line Items Table:**
- Inline editable rows with + Add Item button
- Columns: Description (flexible width), Quantity, Rate, Tax%, Amount (calculated)
- AI sparkle icon next to Description field (Premium) — triggers modal
- Delete icon (trash) appears on row hover
- Subtotal/Tax/Total summary sticky to bottom

**Template Selector:**
- Large preview thumbnails in 4-column grid
- Hover effect: Scale up slightly, show "Use Template" overlay
- Active template: border emphasis with checkmark badge
- Template customization panel slides in from right (logo, accent, footer text)

### Email Delivery Modal

**Composition Interface:**
- To/CC/Subject fields with autocomplete for saved clients
- Rich preview of email body (editable for Premium)
- PDF preview thumbnail with file size indicator
- Send button (prominent) + Schedule for later (secondary)
- Delivery status tracker: Queued → Sending → Delivered with timestamps

### Subscription & Pricing

**Plan Comparison Cards:**
- Side-by-side layout (Free vs Premium)
- Hero pricing (large numeral + /month)
- Feature list with checkmarks (green) and X marks (red/muted)
- CTA button: Upgrade Now (for Free), Current Plan badge (for active)
- Billing toggle: Monthly/Annually with savings badge

**Payment Integration:**
- Razorpay checkout embeds in modal
- Currency auto-detected with manual override toggle
- Payment history table: Date, Amount, Invoice, Receipt download

### Settings & Profile

**Tabbed Interface:**
- Horizontal tabs: Account, Preferences, Templates, Integrations
- Form sections with descriptive helper text below inputs
- Language selector dropdown with flag icons
- Currency preference radio buttons (₹ INR / $ USD)

---

## Animations (Minimal Implementation)

**Strategic Motion Only:**
- Page transitions: Simple fade-in (300ms) for content areas
- Modal entry: Scale from 0.95 to 1 with fade (200ms)
- Button clicks: Subtle scale down (0.98) on active state
- Success states: Checkmark icon draws in (SVG stroke animation)
- Toast notifications: Slide in from top-right, auto-dismiss after 5s

**Avoid:**
- Parallax scrolling
- Complex scroll-triggered animations
- Decorative particle effects
- Auto-playing carousels

---

## Images

**Hero Section (Login/Landing):**
- Full-width background: Abstract gradient mesh illustration suggesting invoices, documents, global connectivity
- Image treatment: Subtle blur overlay for text readability
- Blurred button backgrounds for CTAs overlaid on image

**Dashboard:**
- Empty states: Friendly illustrations (e.g., "No invoices yet" with document icon graphic)
- Premium upgrade prompts: Small badge icons or simple SVG illustrations

**Template Gallery:**
- High-fidelity mockups of each invoice template rendered as preview images
- Consistent aspect ratio (A4 proportions scaled)

**Analytics Page:**
- No hero image required — focus on data visualization

**Profile/Settings:**
- User avatar upload with circular crop preview
- Company logo previews in real-time as uploaded

---

## Responsive Behavior

**Breakpoint Strategy:**
- Mobile-first baseline
- Tablet (md: 768px): Introduce 2-column layouts, expand sidebar
- Desktop (lg: 1024px): Full sidebar, 3-4 column grids, side panels
- Wide (xl: 1280px): Comfortable max-width containers

**Component Adaptations:**
- Tables → Stacked cards on mobile
- Multi-column forms → Single column on mobile
- Sidebar → Bottom nav bar + hamburger on mobile
- Modal dialogs → Full-screen overlays on mobile