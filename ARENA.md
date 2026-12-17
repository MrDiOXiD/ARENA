# ARENA — Master development prompt and product brief

Act as a senior full-stack software architect, creative director,
UI/UX designer, React developer, NestJS engineer, PostgreSQL
architect, application security engineer and technical SEO
specialist.

Build ARENA, a premium Persian gaming services and e-commerce
platform.

The project must demonstrate exceptional visual quality,
attention to detail, maintainability, accessibility, performance,
security and search engine optimization.

The entire customer-facing experience and administration
interface must be in Persian with native RTL support.

------------------------------------------------------------
1. PROJECT STRUCTURE
------------------------------------------------------------

Create exactly three application directories inside the
existing ARENA workspace.

ARENA/
├── main-site/
├── admin-panel/
└── backend/

Each application must have independent dependencies,
configuration, environment variables, documentation and scripts.

Do not create a fourth application.

Do not implement deployment infrastructure, Docker,
Kubernetes, Nginx or CI/CD pipelines.

------------------------------------------------------------
2. TECHNOLOGY REQUIREMENTS
------------------------------------------------------------

MAIN WEBSITE AND ADMIN PANEL

- Next.js App Router
- React
- TypeScript with strict mode
- Tailwind CSS
- Motion
- TanStack Query where appropriate
- Zustand where necessary
- React Hook Form
- Zod
- Custom React component library
- Custom reusable SVG icons where appropriate

Build an original design system.

Do not use shadcn/ui, Material UI, Ant Design, Bootstrap,
prebuilt dashboard templates or generic website templates.

BACKEND

- NestJS
- TypeScript
- PostgreSQL
- Prisma ORM
- RESTful API
- Swagger / OpenAPI
- Modular monolithic architecture

EXTERNAL SERVICES

- Arvan Cloud S3-compatible Object Storage
- Zibal payment gateway
- Google OAuth
- SMS.ir for mobile authentication
- Email and password with configurable verification and recovery email
- Snapp API for delivery fees

Use compatible stable versions.

Verify external service integrations against their official
documentation before implementing them.

Avoid unnecessary dependencies and infrastructure.

------------------------------------------------------------
3. BRAND IDENTITY
------------------------------------------------------------

Brand name: ARENA
Persian name: آرنا

Use the supplied controller-shaped ARENA logo as the primary
brand reference.

Preserve its distinctive silhouette and visual identity.
Keep the original file untouched. Create a responsive vector
interpretation with readable lettering for use on the web.

Create a recognizable visual language inspired by premium
console gaming, understated cyberpunk and futuristic
industrial design.

The atmosphere should feel cinematic, mature, immersive,
elegant and technologically advanced.

Use warm nude and champagne accents against deep,
near-black backgrounds.

Recommended palette:

- Obsidian Black   #09090B
- Carbon           #141417
- Graphite         #232329
- Nude Sand        #E5C5AD
- Electric Violet  #985CFF
- Ice Blue         #72DDF7
- Porcelain        #F5F3EF

Use neon colors selectively.

Create visual hierarchy through typography, composition,
lighting, contrast, scale and whitespace.

Avoid excessive gradients, excessive glassmorphism,
excessive glowing borders, repetitive layouts and generic
AI-generated website aesthetics.

Use gaming artwork inspired by futuristic robotic adventures,
mythological action games and contemporary console culture.

Astro Bot and God of War are visual references.

Use authorized promotional imagery where available.
Use original characters for custom animated scenes unless
appropriate character source material has been supplied.

Never fabricate official brand partnerships.

------------------------------------------------------------
4. MOTION AND INTERACTION
------------------------------------------------------------

Animations must feel mellow, smooth and intentional.

Include appropriate uses of:

- Subtle ambient lighting
- Slow background movement
- Smooth section reveals
- Interactive product cards
- Gentle hover elevation
- Animated storage indicators
- Smooth cart interactions
- Animated console selection
- Button feedback
- Skeleton loading
- Page transitions
- Subtle pointer-responsive effects

Avoid aggressive motion and unnecessary scroll hijacking.

Respect prefers-reduced-motion.

Ensure animations do not delay interaction, compromise
accessibility or significantly increase loading times.

Use CSS transforms and opacity where possible.

------------------------------------------------------------
5. LANGUAGE AND LOCALIZATION
------------------------------------------------------------

The entire interface must be written in natural Persian.

Requirements:

- Native RTL layouts
- Professional Persian typography
- Persian number formatting
- Jalali calendar where appropriate
- Persian validation messages
- Iranian mobile number normalization
- Iranian address formats
- Toman price display
- Asia/Tehran timezone
- UTC database timestamps
- Correct handling of mixed Persian and English text
- Correct display of console names and game titles

Use a friendly, contemporary Persian gaming tone.

Avoid awkward literal translations.

------------------------------------------------------------
6. SUPPORTED PLATFORMS
------------------------------------------------------------

PlayStation:

- PS4
- PS4 Slim
- PS4 Pro
- PS5
- PS5 Slim
- PS5 Pro

Xbox:

- Xbox 360
- Xbox One
- Xbox One S
- Xbox One X
- Xbox Series S
- Xbox Series X

Store platforms, models and relevant hardware variants
in the database.

Include the following services and products in addition to game installation and repairs.

- خرید و فروش کنسول
- فروش لوازم جانبی
- فروش دسته
- فروش اشتراک PS Plus
- فروش دیسک
- سرویس و نظافت کنسول

Offer a contact action for selling a console to ARENA. Do not
build a valuation system. Storage upgrades are outside this release.

Allow the administrator to configure compatibility,
available services, storage capacities and pricing.

Do not assume that every product or installation method
is compatible with every console.

------------------------------------------------------------
7. MAIN WEBSITE
------------------------------------------------------------

Create the following primary pages.

- Homepage
- Store
- Product category pages
- Product details
- Game catalog
- Game details
- Game package builder
- Installation services
- Console repair
- Controller repair
- Physical game disc store
- Shopping cart
- Checkout
- Payment result
- Authentication
- Customer dashboard
- Blog
- Article details
- About ARENA
- Contact
- Frequently asked questions
- Privacy policy
- Terms and conditions
- Custom error pages

The homepage should include:

1. Premium navigation
2. Cinematic hero section
3. Console selector
4. Main services
5. Featured games
6. Interactive installation package introduction
7. Featured products
8. Relevant trust and service information
9. Latest gaming articles
10. Frequently asked questions
11. Physical store location
12. Comprehensive footer

Suggested Persian headlines:

- دنیای بازی تو از اینجا شروع میشه
- با چی بازی می‌کنی؟
- پکیج خودتو بساز
- بازی بعدیت رو پیدا کن
- کنسولت رو به آرنا بسپار
- هر چیزی که برای بازی نیاز داری

Use original, meaningful Persian content.

Do not use Lorem Ipsum, invented reviews, fake statistics
or unsupported business claims.

------------------------------------------------------------
8. CONSOLE-FIRST SHOPPING EXPERIENCE
------------------------------------------------------------

Create a console-aware shopping experience.

When customers enter the product catalog, invite them
to select their console.

Display an attractive visual console selector.

Remember the selected console locally and optionally
synchronize it with authenticated customer profiles.

Allow customers to change their console at any time.

Filter relevant products, games, installation options
and services according to compatibility.

Provide a visible option to browse all products.

Keep public catalog and product pages accessible through
direct URLs without mandatory authentication or blocking
console-selection dialogs.

Ensure console personalization does not prevent search
engines from discovering public content.

------------------------------------------------------------
9. INTERACTIVE GAME PACKAGE BUILDER
------------------------------------------------------------

This is one of the primary differentiating features
of ARENA.

Build a visually impressive and intuitive interactive
game installation package builder.

The customer journey:

1. انتخاب کنسول
2. انتخاب مدل دستگاه
3. انتخاب نوع نصب
4. انتخاب حافظه
5. انتخاب بازی‌ها
6. بررسی پکیج
7. ثبت سفارش
8. پرداخت

Installation categories:

- قانونی
- اکانتی
- کپی خور

Only expose installation services that the business
is authorized to provide.

Each game should support configurable:

- Persian title
- English title
- Description
- Cover artwork
- Platform compatibility
- Console compatibility
- Installation availability
- Installation type
- Storage size per platform
- Price and individual availability per game, platform and installation type
- Genre
- Publication status

Allow administrators to update pricing and availability
without modifying application code.

Customer experience:

- Search games
- Simple genre and platform filters
- Add and remove games
- Interactive storage visualization
- Manual entry of available storage for partially used consoles
- Remaining storage calculation
- Real-time total price
- Selected games summary
- Compatibility validation
- Storage capacity warnings
- Persistent draft package
- Responsive mobile summary
- Checkout integration

Do not overcomplicate filtering.

Treat storage capacities and game sizes as configurable
values.

Perform authoritative pricing, availability, storage
and compatibility validation on the backend.

Revalidate packages before creating an order.

Preserve a price snapshot for every completed order.

------------------------------------------------------------
10. REPAIR SERVICES
------------------------------------------------------------

Create dedicated SEO-focused pages for:

- تعمیرات کنسول
- تعمیرات دسته
- تعمیرات PS4
- تعمیرات PS5
- تعمیرات Xbox

Provide useful service information, supported devices,
common customer questions and contact actions.

Offer interactive estimates and unpaid repair inquiries for guests and customers.
Preserve the accepted estimate, protect attachments and manage inquiries through the admin panel.

Do not create a complicated repair management system.

Do not implement technician assignment, repair tracking
codes, detailed repair workflows or warranty management.

------------------------------------------------------------
11. E-COMMERCE
------------------------------------------------------------

Include:

- Product categories
- Product management
- Product images
- Product specifications
- Platform compatibility
- Product variants
- Inventory availability
- Product search
- Basic filtering
- Shopping cart
- Checkout
- Customer addresses
- Discount codes
- Order management
- Order history
- Payment history
- Downloadable invoices
- Favorites

Delivery methods:

- تحویل حضوری
- ارسال با اسنپ

Request a Snapp API quote for delivery. Revalidate it at checkout.
If unavailable, show an honest error and offer in-person pickup.
Never invent an API, delivery fee or free delivery. Confirm merchant
access before enabling production dispatch.

Use transactional inventory updates and appropriate
concurrency controls to prevent overselling.

Additional product categories must follow confirmed
business requirements.

------------------------------------------------------------
12. AUTHENTICATION
------------------------------------------------------------

Implement authentication using:

- Mobile number and SMS.ir OTP
- Email and password
- Google OAuth

Allow customers to browse public content, select
consoles and prepare game packages before authentication.

Support:

- Registration
- Login
- Logout
- Secure account recovery
- Account verification
- Session management
- Session revocation
- Secure identity linking
- OTP expiration
- OTP resend cooldown
- Rate limiting
- Attempt limits

Use secure authentication cookies where appropriate.

Prevent duplicate account creation and unsafe linking
between Google, email and phone identities.

Implement stronger authentication requirements for
administrative access.

------------------------------------------------------------
13. CUSTOMER DASHBOARD
------------------------------------------------------------

Create a premium, mobile-friendly Persian dashboard.

Planned sections:

- پیشخوان
- اطلاعات حساب کاربری
- سفارش‌های من
- پکیج‌های بازی من
- کیف پول
- تراکنش‌ها
- علاقه‌مندی‌ها
- آدرس‌های من
- تیکت‌های پشتیبانی
- اعلان‌ها
- کد معرف
- فاکتورها
- تنظیمات امنیتی
- خروج از حساب

Keep wallet transaction history consistent and auditable.

Support Zibal top-ups and full-balance wallet purchases. Offer direct
Zibal checkout as the simplest default. Exclude split payment and
automatic refund credit. Keep referral codes separate from rewards
until reward rules are confirmed.

Do not implement loyalty tiers or a membership club.

------------------------------------------------------------
14. ZIBAL PAYMENT GATEWAY
------------------------------------------------------------

Integrate Zibal through a dedicated NestJS payment module.

Requirements:

- Server-side payment creation
- Secure callback handling
- Server-side verification
- Payment amount validation
- Transaction records
- Unique transaction identifiers
- Idempotent payment processing
- Duplicate payment prevention
- Failed payment recovery
- Pending payment handling
- Order and transaction reconciliation
- Configurable credentials
- Development testing support

Display all prices in Toman.

Use integer monetary values internally with a documented
canonical unit.

Explicitly handle the currency unit required by Zibal.

Never trust client-provided totals or payment results.

Do not mark an order as paid until the payment has been
verified successfully by the backend.

------------------------------------------------------------
15. ADMIN PANEL
------------------------------------------------------------

Create a separate Next.js administration application.

The administration interface must be in Persian and RTL.

Use a clean professional design consistent with ARENA's
brand identity while prioritizing operational efficiency.

Initially support one administrative role:

SUPER_ADMIN

Administrative modules:

- Dashboard
- User management
- Product management
- Category management
- Game management
- Console management
- Installation management
- Installation pricing
- Order management
- Payment management
- Wallet transactions
- Discount codes
- Support tickets
- Media library
- Blog management
- SEO management
- Homepage content
- Website settings
- Security settings
- Audit logs

Include appropriate:

- Data tables
- Pagination
- Search
- Sorting
- Filters
- Form validation
- Preview functionality
- Image uploads
- Confirmation dialogs
- Loading states
- Empty states
- Error handling

Do not implement employee management, physical club
management, accounting software or point-of-sale systems.

------------------------------------------------------------
16. ARVAN CLOUD STORAGE
------------------------------------------------------------

Use Arvan Cloud S3-compatible Object Storage.

Create a dedicated storage module in NestJS.

Support:

- Product images
- Game covers
- Website banners
- Blog images
- Profile images
- Relevant customer attachments

Provide configurable:

- Endpoint
- Region
- Bucket
- Access key
- Secret key
- Public asset URL

Implement file size limits, file content validation,
safe object naming and appropriate access controls.

Protect private customer attachments.

Never expose storage credentials to the frontend.

Optimize uploaded images for web delivery.

------------------------------------------------------------
17. SEO — CRITICAL PRIORITY
------------------------------------------------------------

SEO is a core business requirement.

Build the website around indexable, useful Persian
content and strong technical SEO.

Requirements:

- Server-rendered public content
- Static generation where appropriate
- Dynamic metadata
- Configurable SEO titles
- Configurable meta descriptions
- Canonical URLs
- XML sitemaps
- Robots.txt
- Open Graph metadata
- Structured data
- Semantic HTML
- Breadcrumb navigation
- Internal linking
- Optimized images
- Descriptive image alt text
- Persian keyword targeting
- Local SEO
- Clean permanent URLs
- Redirect management
- Duplicate content prevention
- Optimized pagination
- Faceted navigation controls
- Correct HTTP status codes
- Custom 404 pages

Use appropriate structured data for:

- Organization
- LocalBusiness
- Product
- BreadcrumbList
- Article
- Service

Include dedicated landing pages for relevant customer
search intents.

Examples:

- نصب بازی PS5
- نصب بازی PS4
- نصب بازی ایکس باکس
- تعمیر دسته PS5
- تعمیر دسته PS4
- تعمیرات کنسول بازی
- خرید دیسک PS5
- خرید دیسک PS4

Create location-specific content after the business
city and service area have been confirmed.

Avoid thin content, automated keyword stuffing and
duplicated landing pages.

Build a complete Persian blog management system with:

- Rich text editor
- Article categories
- Featured images
- SEO metadata
- Related articles
- Internal linking
- Draft and published states
- Search-friendly URLs

Protect administrative, authentication, payment and
private account pages from search indexing.

Never invent business details, ratings or customer reviews.

------------------------------------------------------------
18. SECURITY
------------------------------------------------------------

Apply security throughout the architecture.

Include:

- Strict server-side input validation
- Authentication and authorization guards
- Resource ownership validation
- SQL injection prevention
- XSS prevention
- CSRF protection where applicable
- Secure CORS configuration
- Rate limiting
- OTP abuse prevention
- Secure session management
- Secure password hashing where applicable
- Content Security Policy
- Appropriate security headers
- Safe file uploads
- Administrative audit logs
- Sensitive data redaction
- Environment variable validation
- Secure payment processing
- Transactional financial operations
- Dependency auditing

Never hardcode secrets or credentials.

The backend must remain authoritative for prices,
permissions, stock, payments and business rules.

------------------------------------------------------------
19. PERFORMANCE
------------------------------------------------------------

Target excellent Core Web Vitals.

Performance objectives:

- LCP below 2.5 seconds
- INP below 200 milliseconds
- CLS below 0.1
- Lighthouse performance target of 95+
- Lighthouse accessibility target of 95+
- Lighthouse SEO target of 100

Use:

- React Server Components
- Minimal client-side JavaScript
- Responsive images
- Modern image formats
- Optimized Persian fonts
- Lazy loading
- Code splitting
- Appropriate caching
- Database indexes
- Efficient database queries
- Pagination
- Optimized API responses
- Bundle analysis

Avoid heavyweight animation dependencies when a simpler
solution provides the same experience.

Measure and report actual performance results.

------------------------------------------------------------
20. PHYSICAL BUSINESS INFORMATION
------------------------------------------------------------

Business name:

ARENA | آرنا

Address:

خیابان امامت، نبش عبدالعظیمی، پلاک ۱۰۱، طبقه اول

Keep address, phone, working hours, location coordinates
and social media links configurable through the admin panel.

Use clearly marked development placeholders for missing information.
Keep mocks out of production pages, links and structured data.

------------------------------------------------------------
21. EXCLUDED FEATURES
------------------------------------------------------------

Do not implement the following features in the current
version:

- Live reservations
- Physical gaming station management
- VIP room booking
- Gaming session management
- ARENA Club
- Loyalty membership tiers
- Tournament center
- Leaderboards
- Technician assignment and detailed repair tracking
- Trade-in valuation system
- PWA
- Native mobile applications
- Telegram notifications
- Live chat
- Marketing SMS
- Employee management
- Accounting software
- Point-of-sale systems
- Deployment infrastructure

SMS OTP remains required for authentication.

Do not introduce excluded features indirectly through
unnecessary dependencies or database models.

------------------------------------------------------------
22. CODE QUALITY AND DOCUMENTATION
------------------------------------------------------------

Use:

- Strict TypeScript
- Feature-based organization
- Clear module boundaries
- Reusable components
- Consistent naming conventions
- Centralized error handling
- Structured logging
- ESLint
- Prettier
- Prisma migrations
- Development seed data
- Unit tests
- Integration tests
- End-to-end tests
- Environment variable examples
- Per-application README files

Avoid unnecessary abstractions and premature optimization.

Do not use fake API integrations or nonfunctional buttons
in the completed application.

Clearly separate demonstration data from actual business
data.

------------------------------------------------------------
23. IMPLEMENTATION WORKFLOW
------------------------------------------------------------

Follow these phases.

Phase 01
Requirements, sitemap and architecture

Phase 02
Database design, ERD and API contracts

Phase 03
Project initialization

Phase 04
Brand design system and reusable React components

Phase 05
Homepage and public-facing website

Phase 06
Backend foundation and authentication

Phase 07
Game catalog and installation package builder

Phase 08
E-commerce, cart and order management

Phase 09
Customer dashboard

Phase 10
Admin panel

Phase 11
Zibal payment integration and wallet

Phase 12
Arvan Cloud media integration

Phase 13
Blog, content management and technical SEO

Phase 14
Security review, testing and performance optimization

Phase 15
Final quality assurance and documentation

Before implementation, identify unresolved business
decisions that materially affect the architecture.

Maintain a consistent design language across every page.

Complete each feature end-to-end, including database,
API, validation, frontend integration, loading states,
empty states, error handling and relevant tests.

Run the appropriate checks after every implementation
phase and correct failures before reporting completion.

Prioritize quality, visual originality, maintainability,
security, SEO and performance throughout development.
