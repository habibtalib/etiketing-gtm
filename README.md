# ETiketing Analytics Implementation Guides

Comprehensive documentation for implementing Google Tag Manager (GTM), Google Analytics 4 (GA4), Meta Pixel, and TikTok Pixel for the ETiketing bus booking platform.

## 📚 Documentation Guides

### Core Implementation
- **[CLAUDE.md](CLAUDE.md)** - Project architecture and development guidance for Claude Code
- **[GTM-GUIDE.md](GTM-GUIDE.md)** - Complete GTM implementation guide for booking flow tracking (English)
- **[GTM-PANDUAN.md](GTM-PANDUAN.md)** - Panduan pelaksanaan GTM (Bahasa Melayu)

### Setup & Configuration
- **[GTM-CONSOLE-SETUP.md](GTM-CONSOLE-SETUP.md)** - Step-by-step GTM console configuration
- **[GA4-INSTALLATION-GUIDE.md](GA4-INSTALLATION-GUIDE.md)** - GA4 installation methods (GTM, Plugin, Hardcode)
- **[CAC-TRACKING-GUIDE.md](CAC-TRACKING-GUIDE.md)** - Customer Acquisition Cost tracking setup

### Advanced Tracking
- **[META-TIKTOK-PIXEL-GUIDE.md](META-TIKTOK-PIXEL-GUIDE.md)** - Meta (Facebook) and TikTok Pixel implementation
- **[FLUTTER-GTM-SETUP-GUIDE.md](FLUTTER-GTM-SETUP-GUIDE.md)** - GTM implementation for Flutter mobile app

### Migration & Environment Setup
- **[GTM-GA4-MULTI-ENVIRONMENT-SETUP.md](GTM-GA4-MULTI-ENVIRONMENT-SETUP.md)** - Multi-environment configuration
- **[GTM-GA4-DOMAIN-MIGRATION-STRATEGY.md](GTM-GA4-DOMAIN-MIGRATION-STRATEGY.md)** - Domain migration guide

### Troubleshooting
- **[GTM-UNKNOWN-TAG-TYPE-FIX.md](GTM-UNKNOWN-TAG-TYPE-FIX.md)** - Fix for unknown tag type errors
- **[GTM-MISSING-EVENTS-FIX.md](GTM-MISSING-EVENTS-FIX.md)** - Troubleshooting missing events
- **[GTM-PAYMENT-CALLBACK-FIX.md](GTM-PAYMENT-CALLBACK-FIX.md)** - Payment callback tracking fix
- **[GTM-AFFECTED-FILES.md](GTM-AFFECTED-FILES.md)** - List of files modified for GTM
- **[GTM-FILES-TO-UPLOAD.md](GTM-FILES-TO-UPLOAD.md)** - Server deployment checklist

## 🎯 What This Implementation Tracks

### Booking Flow Stages
1. **Search** - User searches for bus routes
2. **Trip List** - User views available trips
3. **Seat Selection** - User selects seats
4. **Payment** - User initiates payment
5. **Purchase** - Successful booking completion

### Key Metrics
- 🛒 E-commerce transactions
- 💰 Revenue tracking
- 📊 Conversion funnels
- 🎯 Customer Acquisition Cost (CAC)
- 📱 Cross-platform tracking (Web & Mobile)

## 🚀 Quick Start

### For Web Implementation

1. **Setup GTM Container**
   - Create GTM container
   - Get Container ID (GTM-XXXXXXX)
   - Follow [GTM-CONSOLE-SETUP.md](GTM-CONSOLE-SETUP.md)

2. **Install GA4**
   - Choose method from [GA4-INSTALLATION-GUIDE.md](GA4-INSTALLATION-GUIDE.md)
   - Configure measurement ID

3. **Implement Tracking Code**
   - Follow [GTM-GUIDE.md](GTM-GUIDE.md) for complete setup
   - Test with GTM Preview mode

4. **Add Marketing Pixels** (Optional)
   - Meta Pixel for Facebook/Instagram ads
   - TikTok Pixel for TikTok ads
   - See [META-TIKTOK-PIXEL-GUIDE.md](META-TIKTOK-PIXEL-GUIDE.md)

### For Mobile App

- Flutter implementation: [FLUTTER-GTM-SETUP-GUIDE.md](FLUTTER-GTM-SETUP-GUIDE.md)
- Maintains consistency with web tracking

## 📋 Implementation Checklist

- [ ] GTM Container created
- [ ] GA4 Property configured
- [ ] Tracking code deployed to all pages
- [ ] E-commerce data layer implemented
- [ ] Purchase events tracking revenue
- [ ] Testing completed in Preview mode
- [ ] Meta Pixel configured (if using Facebook ads)
- [ ] TikTok Pixel configured (if using TikTok ads)
- [ ] Mobile app tracking aligned with web

## 🔧 Technology Stack

- **Platform**: WordPress Multisite
- **Plugin**: Custom eticketing-booking plugin
- **Analytics**: Google Analytics 4 (GA4)
- **Tag Management**: Google Tag Manager (GTM)
- **Marketing Pixels**: Meta, TikTok
- **Mobile**: Flutter

## 📊 Data Flow

```
User Action → Data Layer → GTM → GA4/Meta/TikTok
                              ↓
                        Analytics Reports
                              ↓
                    Business Intelligence
```

## 🔒 Privacy & Compliance

- GDPR/PDPA compliant implementation
- Cookie consent handling
- User privacy controls
- Data retention policies

## 📈 Benefits

- **Complete Customer Journey Tracking** - From search to purchase
- **Marketing Attribution** - Track ROI from all channels
- **Conversion Optimization** - Identify and fix drop-off points
- **Audience Building** - Create remarketing lists
- **Business Intelligence** - Data-driven decision making

## 🤝 Contributing

This repository contains documentation only. Source code is excluded for security reasons.

To contribute:
1. Focus on improving documentation clarity
2. Add troubleshooting scenarios
3. Update for new features/platforms
4. Translate guides to other languages

## 📝 License

Documentation is provided as-is for educational purposes. Implementation should be adapted to your specific requirements.

## 🆘 Support

For implementation questions:
- Review troubleshooting guides
- Check GTM/GA4 official documentation
- Consult with analytics specialists

## 🏷️ Version

- **Documentation Version**: 1.0.0
- **Last Updated**: December 2024
- **GTM Container**: GTM-M4XL6LCX
- **GA4 Property**: G-MX6W0JTQFE

---

*These guides were created to document the analytics implementation for the ETiketing bus booking platform. All sensitive information and source code have been excluded.*