# Shaifali Singh - Developer Portfolio

[![Live Portfolio](https://img.shields.io/badge/Live-Portfolio-00f0ff?style=for-the-badge)](https://shaifali-singh1208.github.io/my-portfolio/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=111827)](https://react.dev/)
[![Laravel](https://img.shields.io/badge/Laravel-PHP-F05340?style=for-the-badge&logo=laravel&logoColor=white)](https://laravel.com/)

A responsive developer portfolio showcasing my projects, technical skills, coding profiles, and professional experience.

**Live website:** https://shaifali-singh1208.github.io/my-portfolio/

## Highlights

- Modern, responsive single-page interface
- Animated sections powered by Framer Motion and Anime.js
- Project cards with detailed feature and technology views
- Coding profile links for LeetCode, HackerRank, and CodeChef
- Email-enabled contact form
- Resume download
- Mobile, tablet, and desktop layouts

## Featured Projects

### E-Commerce Product Marketplace

A multi-vendor e-commerce platform with admin and seller roles.

- Seller registration and admin approval workflow
- Product, category, variant, and inventory management
- Cart, checkout, coupons, discounts, and offers
- Order tracking and payment workflows
- Returns, refunds, and exchange management
- Real-time notifications with Socket.IO
- Product image storage with AWS S3

**Stack:** Laravel, PHP, React, MongoDB, MySQL, Socket.IO, AWS S3

### Clinic & Telemedicine Platform

A multi-role healthcare platform for doctors and patients.

- Separate doctor and patient authentication
- Schedule, holiday, and appointment management
- Doctor search and appointment booking
- WebRTC video consultation
- Real-time updates and notifications
- Ratings, reviews, payments, and reporting

**Stack:** Laravel, PHP, React, MySQL, WebSocket, WebRTC, Redis

### Travel Booking Platform

A unified platform for flight, bus, and hotel booking.

- Multi-provider search and filtering
- PNR and ticket status tracking
- Wallet, UPI, and payment gateway flows
- Caching, retries, and reconciliation

**Stack:** React, Laravel, REST APIs, Redis

### Recharge & Bill Payments

A system for mobile recharges, DTH recharge, and utility bill payments.

- Transaction history and receipts
- Payment gateway integration
- Dispute management and reconciliation

**Stack:** Laravel, React, REST APIs, MySQL

### Online Mock Test Platform

A learning management platform with course management and assessment features.

- Role-based access
- Course and mock test creation
- AJAX-based test experience
- Progress tracking and certificate generation

**Stack:** Laravel, React, MySQL, JWT, Bootstrap

## Technologies

- **Frontend:** React, JavaScript, HTML5, CSS3
- **Backend:** PHP, Laravel, REST APIs
- **Databases:** MySQL, MongoDB
- **Real-time:** Socket.IO, WebSocket
- **Cloud:** AWS S3
- **Other:** Node.js, Redis, WebRTC, Git

## Run Locally

### Requirements

- Node.js 16 or later
- npm

### Installation

```bash
git clone https://github.com/shaifali-singh1208/my-portfolio.git
cd my-portfolio
npm install
npm start
```

Open `http://localhost:3000`.

### Production Build

```bash
npm run build
```

The optimized build is created in the `build/` directory.

## Contact Configuration

The contact form uses EmailJS. Configure the service ID, template ID, and public key in `src/components/Contact.js`.

## Project Structure

```text
src/
  components/       Portfolio sections and project data
  styles/           Images and shared styles
  App.js            Main application
  index.js          Application entry point
public/
  resume.pdf        Downloadable resume
  sitemap.xml       Search engine sitemap
```

## Coding Profiles

- [LeetCode](https://leetcode.com/u/shaifali-singh1208/)
- [HackerRank](https://www.hackerrank.com/profile/h22000309391)
- [CodeChef](https://www.codechef.com/users/klu_2200030939)

## Connect

- LinkedIn: https://www.linkedin.com/in/shaifali-singh-software-developer-ai
- GitHub: https://github.com/shaifali-singh1208
- Email: shaifalisingh1208@gmail.com
