# Order-Management-System

# SmartMenu SaaS: Enterprise QR-Ordering & Career Ecosystem

A high-performance, scalable SaaS platform designed for the restaurant industry. Featuring real-time ordering, an automated affiliate (Career) system, and a subscription-based revenue model with 10-order free trial logic.



## 🚀 Key Features
- **Smart QR Ordering:** Instant menu access via QR with category filtering (Veg/Non-Veg/Beverages).
- **First 10 Orders Free:** Built-in trial logic that automatically locks the dashboard and triggers the subscription paywall upon reaching the limit.
- **Affiliate/Career Portal:** A professional "Work with Us" section allowing partners to register and earn 40% commission on referrals.
- **Super Admin Control:** Exclusive dashboard for platform-wide monitoring of revenue, fraud scores, and job applications.
- **WhatsApp Integration:** Zero-cost order notifications sent directly to restaurant owners.

## 🛠️ Technical Stack
- **Frontend:** React.js (Vite), Tailwind CSS, Apollo Client (GraphQL).
- **Backend:** Node.js (TypeScript), Express, GraphQL Yoga.
- **Database:** PostgreSQL (Primary), Redis (Caching), Kafka (Message Queue).
- **Auth & Security:** OAuth 2.0, Magic Links, JWT, Anti-Fraud Middleware.
- **Storage & CDN:** Cloudinary (Dynamic Image Optimization).

## ⚡ Performance Optimizations
- **GraphQL Selective Fetching:** Reduces bandwidth by fetching only required data fields.
- **Redis Caching:** Minimizes database hits for frequently accessed public menus.
- **Lazy & Skeleton Loading:** Enhances UX by rendering UI placeholders during data transitions.
- **Cloudinary CDN:** Automated image resizing and WebP conversion based on user device.

## 🔒 Security & Fraud Prevention
- **Magic Link Auth:** Passwordless entry to eliminate credential stuffing attacks.
- **Rate Limiting:** Redis-backed request throttling to prevent API abuse.
- **Fraud Detection:** Real-time monitoring of user behavior to block trial-limit bypass attempts.

## 📂 System Architecture
1. **Customer:** Scans QR → Loads Cached Menu (Redis) → Places Order → Kafka Queue → WhatsApp Notification.
2. **Owner:** Registration → 10 Free Orders → Payment (Webhook) → Status Update → Worker Commission Credit.
3. **Admin:** Manage Job Listings → Review Applications → Track Platform Analytics.

## 🛠️ Installation & Setup
1. Clone the repo: `git clone https://github.com/yourusername/smartmenu-saas.git`
2. Install dependencies: `npm install`
3. Set up environment variables (.env): `DATABASE_URL`, `REDIS_URL`, `KAFKA_BROKER`, `CLOUDINARY_URL`, `RAZORPAY_SECRET`.
4. Run migrations: `npx prisma migrate dev`
5. Start development server: `npm run dev`

---
Developed with focus on **Scalability, Security, and Performance.**
