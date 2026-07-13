# Frontend Design System Document

## Project: Maringa
**Version:** 1.0.0  
**Date:** July 10, 2026  

---

## 1. Visual Identity & Brand Philosophy
Maringa’s design is **premium, robust, and highly technical**. The UI must feel like a mission-control dashboard for financial operations.
*   **Colors:** High-contrast dark mode. Sleek slate tones combined with vibrant electric accents.
*   **Typography:** Modern geometric sans-serif fonts (e.g., *Inter* or *Outfit*), with high readability for numerical data.
*   **Aesthetic Style:** Glassmorphism, sharp borders, clean dividers, and smooth micro-animations.

---

## 2. Design Tokens (CSS Variables)

```css
:root {
  /* Color Palette - Dark Theme */
  --bg-primary: #0A0B0D;
  --bg-secondary: #12141C;
  --bg-tertiary: #1A1D28;
  
  --border-color: #262936;
  --border-focus: #4F46E5;

  --text-primary: #F3F4F6;
  --text-secondary: #9CA3AF;
  --text-muted: #6B7280;

  /* Accents */
  --accent-primary: #6366F1;     /* Electric Indigo */
  --accent-secondary: #10B981;   /* Emerald Green for Credits/Payments */
  --accent-warning: #F59E0B;     /* Amber for Escrows/Pending */
  --accent-error: #EF4444;       /* Crimson for Failed/Debits */

  /* Typography */
  --font-sans: 'Outfit', 'Inter', system-ui, sans-serif;
  --font-mono: 'JetBrains Mono', 'Fira Code', monospace;

  /* Border Radii */
  --radius-sm: 6px;
  --radius-md: 10px;
  --radius-lg: 16px;

  /* Transitions */
  --transition-fast: 150ms cubic-bezier(0.4, 0, 0.2, 1);
  --transition-normal: 250ms cubic-bezier(0.4, 0, 0.2, 1);
}
```

---

## 3. Layout Structure
The dashboard utilizes a persistent multi-pane layout:
1.  **Sidebar (Workspace Navigation):** Left-aligned, collapsible. Controls workspace selection (switching between organizations) and access to Wallets, Payments, Invoices, Escrow, and Analytics.
2.  **Top Header:** Global search, environment toggle (Sandbox vs. Live), Stellar network connection status, and user profile menu.
3.  **Main Content Area:** Centered workspace with auto-scroll and grid systems for visual elements.

```
┌─────────────────────────────────────────────────────────────┐
│ Sidebar  │ Top Header (Sandbox Toggle, Stellar Status)      │
├──────────┼──────────────────────────────────────────────────┤
│ - Home   │                                                  │
│ - Wallets│  ┌──────────────┐ ┌──────────────┐ ┌───────────┐  │
│ - Ledger │  │ NGN Balance  │ │ USDC Balance │ │ Escrow    │  │
│ - Invc   │  └──────────────┘ └──────────────┘ └───────────┘  │
│ - Escrow │  ┌─────────────────────────────────────────────┐  │
│ - Config │  │ Financial Event Feed (Websocket Stream)     │  │
│          │  └─────────────────────────────────────────────┘  │
└──────────┴──────────────────────────────────────────────────┘
```

---

## 4. Key Interactive Components

### 4.1 Balance Card
Displays current currency balances with an integrated small sparkline chart of cash flow trends. Hovering scales the card slightly (`transform: translateY(-2px)`) and glows the border using `--accent-primary`.

### 4.2 Real-time Event Stream Feed
A live-updating table displaying events (e.g., `PaymentReceived`, `WalletFunded`). 
*   New events slide in from the top with a subtle fade-in.
*   Pills indicate event categories (e.g., Success, Alert, Pending).

### 4.3 Double-Entry Ledger Inspector
A table showing Journal Entries in Debit/Credit format. Selecting an entry expands it to show the full transaction path and audit correlation IDs.
*   Credits highlighted in green (`var(--accent-secondary)`) with a `+` prefix.
*   Debits highlighted in red (`var(--accent-error)`) with a `-` prefix.

---

## 5. Micro-Animations & Responsiveness
*   **Transitions:** Fade-in on mount for page changes. Buttons use CSS transitions for scale and background-color adjustments.
*   **Responsive Breakpoints:**
    *   Mobile (< 768px): Sidebar collapses into a hamburger overlay. Cards stack vertically.
    *   Tablet (768px - 1024px): Grid layout collapses from 3-columns to 2-columns.
    *   Desktop (> 1024px): Full dashboard layout with side panels enabled.
