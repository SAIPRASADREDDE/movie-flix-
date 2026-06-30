# MovieFlix – Spring Boot Project

## Original problem statement
User shared GitHub repo `https://github.com/SAIPRASADREDDE/Moviefilx` saying "these no working just update and give me as zip file". Then requested option (c): "Add Spring Security with admin/user roles".

## Architecture
Java 17 + Spring Boot 3.2.5 + Spring Security 6 + Spring Data JPA + Thymeleaf + H2 (default) / MySQL (optional). Razorpay Java SDK for payments.

## Done (2026-06-27)
### Build fix
- Added `pom.xml` and switched default DB to H2 so the app runs out-of-the-box.
- Mapped `User` entity to `users` table (reserved-keyword safe).
- Normalized line endings.

### Spring Security with role-based access (option c)
- Added `spring-boot-starter-security` + thymeleaf-extras-springsecurity6.
- Added `role` field to User entity (USER / ADMIN).
- `CustomUserDetailsService` loads users by email and maps role → granted authority.
- `SecurityConfig`: BCrypt encoder; form login at `/loginMadu` with `email`/`password`; per-path authorization (public, ADMIN-only, authenticated); CSRF disabled for legacy form/REST endpoints; GET-style logout.
- `RoleBasedAuthSuccessHandler` redirects ADMIN → `/map-admin`, USER → `/userhome`; sets session `email` for legacy controllers.
- `AdminSeeder` (CommandLineRunner) creates `admin@gmail.com / Admin@123` on first boot.
- `UserController`: registration BCrypts passwords + assigns role USER; forgot-password also encodes.
- Removed the hard-coded `admin@gmail.com` check.

### Verified
- Build: `mvn compile` ✓
- Boot: starts in ~3s on H2 ✓
- Public pages return 200; protected URLs redirect anonymous to `/map-login` (302) ✓
- USER login → `/userhome`; cannot access admin URLs (403) ✓
- ADMIN login → `/map-admin`; can access `/view-users`, `/add-movies`, `/view-movies` (200) ✓
- Bad credentials → `/map-login` ✓
- Logout invalidates session and redirects to `/map-login?logout` ✓

## Deliverables
- Source: `/app/Moviefilx/`
- Zip: `/app/Moviefilx.zip` (~17 MB)
- Credentials: `/app/memory/test_credentials.md`

## Backlog (P1)
- Externalize Razorpay keys into `application.properties` (currently hard-coded in `PaymentController.java` and `payment.html`).
- Token-based forgot-password email flow (current implementation just sets a new password).
- Add login rate-limiting / brute-force protection.
- Show username + logout button in headers via `sec:authorize` (Thymeleaf Spring Security tags are now available).

## Backlog (P2)
- Real Razorpay subscription plans (monthly/yearly) + webhook auto-upgrade.
- Add Spring Boot Actuator + structured logging.
- Move from H2 default to a real DB profile (`-Dspring.profiles.active=prod`).
