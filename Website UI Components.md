\# Website UI Anatomy (Mental Model)



When you break down a website UI, you're really talking about \*\*reusable layout regions + functional components\*\*.



Think in layers:



> \*\*Structure → Navigation → Content → Interaction → System Elements\*\*



\---



\## 🧱 1. Core Layout Structure (The Skeleton)



These are the \*\*main regions every page is built from\*\*.



\### 🔝 Header (Navbar)



\* Logo / brand

\* Navigation links

\* Search

\* Auth (login/profile)



\*\*Example (EcomHub):\*\*



\* `layout.html` → platform navbar

\* `store\_layout.html` → store navbar



\---



\### 🧭 Main Content Area



\* The \*\*actual page content\*\*

\* Changes per route



\*\*Examples:\*\*



\* Product grid

\* Store homepage

\* Dashboard tables



\---



\### 🔚 Footer



\* Copyright

\* Links (terms, contact)

\* Secondary navigation



\*\*Example:\*\*



```

© Super Star

```



\---



\## 🧭 2. Navigation Systems



How users move around:



\### Primary Navigation



\* Top navbar (Home, Products, Cart)



\### Secondary Navigation



\* Sidebar (dashboard)

\* Tabs (e.g. Products | Orders)



\### Breadcrumbs (Optional)



```

Home > Products > iPhone

```



\---



\## 🧩 3. Content Components (Building Blocks)



Reusable UI pieces:



\### Cards



\* Product card

\* Store card



\### Lists / Tables



\* Product list

\* Orders table



\### Media



\* Images

\* Videos



\---



\## 🎛️ 4. Input \& Interaction Components



Where users \*\*do things\*\*:



\### Forms



\* Login form

\* Create product form



\### Inputs



\* Text fields

\* Dropdowns

\* Sliders



\### Buttons



\* Add to cart

\* Submit

\* Delete



\---



\## 🔔 5. Feedback \& State UI



System feedback to users:



\### Alerts



\* Success / error messages



\### Loading States



\* Spinners

\* Skeleton loaders



\### Empty States



\* “No products yet”



\---



\## 🧠 6. Overlay \& Utility UI



Temporary or floating elements:



\### Modals



\* Edit product popup



\### Dropdowns



\* User menu



\### Tooltips



\* Hover hints



\---



\## 🎨 7. Design System Layer (Your “DNA”)



Controls the \*\*feel\*\*, not the structure.



\* Colors (`primary\_color`, `accent\_color`)

\* Typography

\* Spacing

\* Border radius (rounding DNA)

\* Shadows



\---



\## 🧠 Architecture View



```

Page

&#x20;├── Header (Navbar)

&#x20;├── Main Content

&#x20;│    ├── Components (cards, lists, etc.)

&#x20;│    └── Interactions (forms, buttons)

&#x20;└── Footer

```



\---



\## ⚡ Applying This to EcomHub



\### Platform UI



```

layout.html

&#x20;├── Navbar (EcomHub)

&#x20;├── Main (hub, dashboard)

&#x20;└── Footer (platform)

```



\### Storefront UI



```

store\_layout.html

&#x20;├── Store Navbar (brand-focused)

&#x20;├── Main (products, cart)

&#x20;└── Store Footer

```



\---



\## 🚨 Key Insight



> A \*\*storefront is NOT a page inside your app\*\*

> It is a \*\*mini-website inside your platform\*\*



That’s why:



\* Different navbar

\* Different footer

\* Different identity



\---



\## ➕ Next Steps



\* Design a \*\*production-ready `store\_layout.html`\*\*

\* Build a \*\*high-conversion product card system\*\*



