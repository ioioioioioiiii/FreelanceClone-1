# Overview

This is a personal portfolio website for "Mee" (Max), a creative designer and web developer. The site is a single-page application built with vanilla HTML, CSS, and JavaScript, featuring smooth animations and modern web design principles. It showcases the developer's services, portfolio, and contact information through multiple sections including hero, about, services, portfolio, pricing, and contact.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Single-Page Application (SPA)**: Built with vanilla HTML, CSS, and JavaScript without any framework dependencies
- **Responsive Design**: Mobile-first approach with hamburger menu navigation for smaller screens
- **Typography Strategy**: Uses Korean web fonts (SUITE Variable and Pretendard) for enhanced visual appeal and international support
- **Animation System**: Heavily relies on GSAP (GreenSock Animation Platform) for smooth scrolling, page transitions, and interactive elements

## Styling Approach
- **CSS Architecture**: Custom CSS with CSS custom properties and modern layout techniques
- **Font Loading**: Uses Google Fonts CDN and GitHub-hosted font files for Korean typography
- **Responsive Breakpoints**: Implements mobile-responsive design with hamburger navigation
- **Visual Effects**: Backdrop blur effects, smooth transitions, and scroll-based animations

## JavaScript Architecture
- **Event-Driven Design**: Uses DOM event listeners for user interactions
- **Animation Management**: GSAP timeline-based animations with ScrollTrigger plugin for scroll-based effects
- **Navigation System**: Smooth scrolling implementation using GSAP's ScrollToPlugin
- **Mobile Interaction**: Touch-friendly hamburger menu with state management

## Performance Considerations
- **CDN Resources**: Leverages CDNs for GSAP libraries and font files
- **Lazy Loading**: Implements scroll-triggered animations to optimize initial page load
- **Minimal Dependencies**: Uses only essential libraries (GSAP) to keep bundle size small

# External Dependencies

## Animation Libraries
- **GSAP Core (v3.13.0)**: Main animation engine via CDN
- **GSAP ScrollTrigger**: Scroll-based animation triggers
- **GSAP ScrollToPlugin**: Smooth scrolling functionality

## Typography
- **SUITE Variable Font**: Korean typography via GitHub CDN
- **Pretendard Font**: Korean web font via GitHub CDN
- **Google Fonts**: Font loading infrastructure

## Content Delivery
- **CDN Services**: Uses cdnjs.cloudflare.com for GSAP libraries
- **GitHub CDN**: For Korean font files hosting

## Browser APIs
- **Intersection Observer**: For scroll-based animations (via GSAP ScrollTrigger)
- **CSS Backdrop Filter**: For navbar blur effects
- **Smooth Scrolling**: Via GSAP instead of native CSS scroll-behavior