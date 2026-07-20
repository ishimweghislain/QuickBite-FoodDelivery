# 🍔 QuickBite – Food Delivery Application
### Group Assignment IV-a | INSY 8313 – Management Information System (MIS)

---

## 👥 Group Members

| Name | Registration Number |
|------|-------------------|
| ISHIMWE GHISLAIN | 20251SEN170 |
| NGANJI DANIEL ARMAND | 20251NET050 |

**Instructor:** Eric Maniraguha  
**Course:** INSY 8313 – Management Information System (MIS)  
**Assessment:** Group Assignment IV-a  
**Submission Deadline:** Tuesday, 28 July 2026 at 11:59 PM

---

## 📱 Selected Application

**Food Delivery Application – QuickBite**

---

## 1. 📌 Problem Statement

### What problem does the application solve?
Many people in urban areas struggle to find fast, reliable, and affordable food delivery from local restaurants. Traditional ordering methods such as phone calls and walk-ins are slow, error-prone, and offer no real-time tracking or order history. **QuickBite** solves this by providing a seamless mobile platform where users can browse nearby restaurants, place orders, pay digitally, and track their delivery in real time — all from one app.

### Who are the target users?
- Busy working professionals aged 20–45 who have limited time to cook or go out
- University students who prefer ordering food to their campus or home
- Families who want convenient meal delivery on weekends and evenings
- Restaurant owners who want a digital platform to expand their customer reach

### Why is the system important?
As smartphones become essential tools in daily life, food delivery apps reduce time wasted on food preparation and travel. They provide convenience, variety, and transparency in pricing. They also support local restaurants by expanding their digital presence and increasing customer reach, which in turn boosts the local economy.

---

## 2. 🧑 User Persona

### Persona 1 – The Busy Student

| Field | Details |
|-------|---------|
| **Name** | Kevin Mugisha |
| **Age** | 22 years old |
| **Occupation** | University Student (Computer Science, Year 3) |
| **Location** | Kigali, Rwanda |
| **Tech Comfort** | High – uses smartphone daily |

**Goals:**
- Order affordable meals quickly between classes
- Discover new restaurants near campus
- Track his order without calling the restaurant
- Pay easily using mobile money (MTN MoMo / Airtel Money)

**Challenges / Frustrations:**
- Long waiting times when ordering by phone
- Restaurants don't always answer calls during busy hours
- No way to know when food will actually arrive
- Sometimes receives wrong orders with no easy way to report it

---

### Persona 2 – The Working Professional

| Field | Details |
|-------|---------|
| **Name** | Amina Uwase |
| **Age** | 34 years old |
| **Occupation** | Marketing Manager |
| **Location** | Kigali, Rwanda |
| **Tech Comfort** | Medium – uses apps for banking and communication |

**Goals:**
- Order lunch to her office without leaving her desk
- Re-order her favorite meals quickly
- Get food delivered on time during her lunch break
- Have access to professional receipts for expense reports

**Challenges / Frustrations:**
- Difficulty finding restaurants that deliver to her office area
- No saved favorites — has to search from scratch every time
- Lack of estimated delivery times makes planning hard
- Limited payment options on some platforms

---

## 3. 🔄 User Flow Diagram

### Main User Flow – Ordering Food

```
[App Launch]
     │
     ▼
[Splash Screen / Onboarding]
     │
     ▼
[Login / Register]
     │
     ├── New User → [Register with Name, Email, Phone, Password]
     │                        │
     │                        ▼
     │              [Verify Phone Number (OTP)]
     │
     └── Existing User → [Login with Email & Password]
                                  │
                                  ▼
                         [Home Screen]
                         (Search bar, Categories, Featured Restaurants, Promotions)
                                  │
                                  ▼
                    [Browse / Search Restaurants]
                                  │
                                  ▼
                    [Select Restaurant]
                    (View menu, ratings, delivery time, fees)
                                  │
                                  ▼
                    [Browse Menu & Select Items]
                                  │
                                  ▼
                    [Add to Cart]
                    (Customize item: size, extras, notes)
                                  │
                                  ▼
                    [View Cart & Review Order]
                                  │
                                  ▼
                    [Enter Delivery Address]
                                  │
                                  ▼
                    [Choose Payment Method]
                    (Mobile Money / Card / Cash on Delivery)
                                  │
                                  ▼
                    [Order Confirmation Screen]
                                  │
                                  ▼
                    [Real-Time Order Tracking]
                    (Order Placed → Preparing → On the Way → Delivered)
                                  │
                                  ▼
                    [Rate & Review the Order]
                                  │
                                  ▼
                    [Order History / Profile]
```

---

## 4. 📐 Wireframes (Low-Fidelity Design)

### Screens Designed (Wireframes):
1. **Login Screen** – Email, password fields, login button
2. **Home Screen** – Search bar, category chips, restaurant card placeholders
3. **Restaurant Menu Screen** – Menu item placeholders with price boxes
4. **Cart Screen** – Order summary, item list placeholders, checkout button

> **Note:** Wireframes use simple box layouts, placeholder text, and basic shapes to focus on structure and user flow without visual styling.

---

## 5. 🎨 High-Fidelity UI Design

### Screens Designed (High-Fidelity):
1. **Splash / Onboarding Screen**
2. **Login Screen**
3. **Home Screen** (with featured restaurants and categories)
4. **Restaurant Menu Screen**
5. **Cart Screen**
6. **Order Tracking Screen**

### Design System:
| Element | Specification |
|---------|--------------|
| **Primary Color** | #FF6B35 (Vibrant Orange) |
| **Secondary Color** | #1E1E2E (Dark Navy) |
| **Accent Color** | #FFD700 (Gold for ratings/highlights) |
| **Background** | #F9F9F9 (Light) |
| **Font Family** | Poppins (Headings), Inter (Body) |
| **Border Radius** | 12px (Cards), 24px (Buttons) |
| **Icon Set** | Material Design Icons / Heroicons |

---

## 6. 🔗 Interactive Figma Prototype

### Prototype Link:
🔗 **[QuickBite Figma Prototype](https://www.figma.com/design/IeFm8Vch8lq3C1bq6z8mTm/QuickBite-%E2%80%93-Food-Delivery-App-%7C-ISHIMWE---NGANJI?node-id=0-1&t=396Sm41gzKxJt8bq-1)**

### Interactions Implemented:
- ✅ Splash screen → Onboarding → Login flow
- ✅ Login → Home screen navigation
- ✅ Home → Browse restaurants → Restaurant menu
- ✅ Add to cart → Cart review → Checkout
- ✅ Payment selection → Order confirmation
- ✅ Order tracking status animation
- ✅ Bottom navigation bar (Home, Search, Orders, Profile)
- ✅ Back button navigation on all screens

---

## 7. ♿ Accessibility Considerations

| Consideration | Implementation |
|--------------|---------------|
| **Font Size** | Minimum 14px for body text, 18px+ for headings |
| **Color Contrast** | Minimum 4.5:1 contrast ratio for all text |
| **Touch Targets** | All buttons minimum 48x48px for easy tapping |
| **Navigation** | Clear bottom navigation bar always visible |
| **Error States** | Clear error messages with red indicators and descriptive text |
| **Images** | All images have descriptive alt text |
| **Forms** | All input fields have visible labels (not just placeholders) |
| **Consistent Layout** | Same UI patterns used across all screens |

---

## 8. ✨ Features Implemented

- 🔐 User Authentication (Login)
- 🏠 Home Feed with featured restaurants and promotional banners
- 🔍 Search and Filter by category (Burgers, Pizza, Sushi, etc.)
- 🍽️ Restaurant Menu with items and prices
- 🛒 Shopping Cart with item customization
- 💳 Payment Method selection
- 📍 Real-Time Order Tracking with status updates

---

## 9. 🧗 Challenges Faced

1. **Designing a consistent color scheme** – Balancing a vibrant, appetizing color palette while maintaining accessibility contrast ratios required multiple iterations.

2. **User flow complexity** – Mapping all possible user paths (new user vs returning user, different payment methods) made the flow diagram complex. We simplified it by focusing on the primary happy path.

3. **Responsive design** – Ensuring layouts worked on different phone screen sizes (small Android phones vs large iPhones) required careful use of Figma's Auto Layout feature.

4. **Prototype connections** – Linking all screens correctly in Figma's prototype mode was time-consuming, especially for the navigation bar which needed to be connected from every screen.

5. **Prototyping plan limitations** – We initially attempted to build a fully functional, typeable login form using Figma Variables (so users could type real text into the email/password fields during preview). However, this feature is restricted to Figma's paid Professional/Collab plans and isn't available on the free Starter plan. We worked around this by using a screen-swap technique (tapping a field navigates to a pre-filled version of the screen with a smooth dissolve animation), which still gives testers a realistic sense of the login interaction.

---

## 10. 🏁 Conclusion

QuickBite is a modern, user-centered food delivery application designed to solve the real-world problem of slow, unreliable food ordering. Through careful user research, persona development, and iterative design, we created an intuitive and visually appealing prototype that prioritizes speed, clarity, and accessibility.

The design follows modern UI/UX principles including consistent typography, a vibrant but accessible color system, smooth navigation flows, and responsive layouts. The interactive Figma prototype demonstrates a complete end-to-end user journey from registration to food delivery.

This project helped us practice the full UI/UX design process — from problem identification and user research to wireframing, high-fidelity design, and interactive prototyping — which are critical skills for modern software and information systems development.

---

## 📁 Project Structure

```
QuickBite-FoodDelivery/
│
├── README.md                        ← This documentation file
│
├── wireframes/
│   ├── login_wireframe.png
│   ├── home_wireframe.png
│   ├── restaurant_menu_wireframe.png
│   └── cart_wireframe.png
│
├── high-fidelity-designs/
│   ├── splash_onboarding.png
│   ├── login.png
│   ├── home_screen.png
│   ├── restaurant_menu.png
│   ├── cart.png
│   └── order.png
│
└── prototype/
    └── figma-prototype-link.txt
```

---

*Submitted for INSY 8313 – Management Information System (MIS) | AUCA | July 2026*
