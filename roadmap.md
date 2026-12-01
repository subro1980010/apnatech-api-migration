# Email OTP verification
- [x] Brevo email delivery and expiring OTP storage on the Railway server.
- [x] Require OTP verification before creating customer accounts.
- [x] OTP entry and resend controls on registration; password-only login.
- [x] Forgot-password OTP request, reset, and resend controls.
- [ ] Add Brevo variables in Railway and redeploy (user).

# Daily logo and theme
- [x] Integrate the ten supplied logos with matching site palettes.
- [x] Rotate the daily selection at midnight in India, consistently for every visitor.
- [x] Verify daily rollover, refresh stability, and mobile/desktop rendering.

# Admin panel controls (planned, not started)
- [ ] Customers tab: admin-only list with search, order count, total paid, last order, and per-customer orders/requests.
- [ ] Product photo: image_url column, upload (resized, size-capped) or URL paste, shown on store card and product page.
- [ ] Product order: up/down buttons that swap sort_order so the store order is controllable.
- [ ] Theme and logo control: theme_mode in site_settings, admin picker for daily-auto or one fixed theme/logo.
- [ ] Decide whether admins may manually mark an order as paid (needs user approval).

# Roadmap
- [x] Admin Customers tab (search, totals, per-customer orders, make/remove admin)
- [x] Admin manual "Mark as paid" with UTR note
- [x] Product photos via Cloudinary upload or pasted link
- [x] Theme: auto daily or one fixed theme, set from admin
- [ ] Add Cloudinary cloud name + unsigned preset in admin Theme tab (user)
- [ ] Admin email, FamGateway key, old data export (user)
