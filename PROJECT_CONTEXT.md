# BuddyGlobe — Project Context
Version 1.0 | Working project brief

## Overview
BuddyGlobe is a **Premium Social Travel Platform** that helps people step outside their comfort zones, discover destinations, meet new people, and create shared experiences.

It welcomes:
- People who want to travel but have no companion.
- People who want to make new friends.
- People looking for travel buddies or activity partners.
- People open to romantic connections that may develop naturally.

BuddyGlobe is **not a conventional dating app**. Travel and shared activities are the primary experience. Dating interest is optional and must be based on mutual consent.

**Slogan:** Travel Beyond Your Comfort Zone.  
**Supporting line:** Travel. Connect. Discover.  
**Thai message:** โลกกว้างกว่าที่คิด มิตรภาพใหม่อยู่ระหว่างทาง

## Goals
1. Help people discover and join group trips.
2. Help members find compatible travel buddies and friends.
3. Provide trustworthy tools for organizers and participants.
4. Support optional connections without making dating the core product.
5. Build sustainable revenue through bookings, memberships, organizer services, and partnerships.

## Initial target-user hypotheses
These personas must be validated through research:
- **Solo Explorer:** wants to travel but has no one available to go with.
- **Social Explorer:** enjoys travel and activities and wants to meet new friends.
- **Connection Seeker:** wants to meet like-minded people and may be open to romance.

Do not assume all members are single or looking for romance. Decide minimum age and age-verification requirements before launch.

## Product principles
- Travel first.
- Connection by consent.
- Safety by design.
- Transparent trip prices, itinerary, inclusions, exclusions, organizer details, and cancellation rules.
- Privacy by default; never expose private contact details or exact home locations publicly.
- Production features must use real backend operations, not hard-coded mock data.

## Roles
- Guest: browse public information.
- Member: profile, trip discovery, bookings, connections, messaging where permitted, community.
- Organizer: create/manage trips and booking requests.
- Moderator: review reports and community content.
- Admin: manage platform operations and permissions.

Use least-privilege authorization and audit sensitive admin actions.

## Core features
### Trips
Search by destination, date, category, price, trip type, and available seats. Categories may include Adventure, Cafe Hopping, Nature, Beach, Camping, Photography, Food, Cultural, Friendship Trips, and Singles Trips.

Trip details should include description, itinerary, dates, destination, meeting point, price, inclusions/exclusions, participant limits, organizer, rules, and cancellation policy.

### Organizer tools
Create, edit, publish, and manage trips; review booking requests; manage participants. Organizer verification requirements must be defined.

### Booking
Member selects a trip and submits a booking. Organizer approval may be required. Verify payment server-side through provider webhooks. Booking states: Pending, Confirmed, Paid, Cancelled, Refunded, Completed. Prevent overbooking with transaction-safe database logic.

### Find Buddies and matching
Profiles may include display name, profile image, age or age range, general location, bio, interests, travel/activity preferences, and connection preferences.

Connection intentions: Friendship, Travel Buddy, Activity Partner, Dating Interest.

Initial matching-score hypothesis:
- Shared interests: 40%
- Travel preferences: 25%
- Activity preferences: 20%
- Destination preferences: 15%

This is an unvalidated starting point. Make it configurable and evaluate using feedback. Do not match solely on gender, appearance, or single status.

### Connections and messaging
Support send/accept/reject/cancel requests, block/report, private messages with appropriate consent, and trip group chat for authorized participants. Users must only access conversations they belong to.

### Community and reviews
Groups, posts, comments, image uploads, and reporting. Reviews should only be available to eligible verified participants after completed trips, with duplicate-review prevention.

### Safety
Email/phone verification, risk-based identity and organizer verification, reporting, blocking, moderation, account suspension, community guidelines, safety guidelines, and an urgent-report process.

## Main pages
Public: Homepage, Explore Trips, Trip Details, Find Buddies, Public Member Profile, Community, About, Contact, FAQ, Terms, Privacy, Community Guidelines, Safety Guidelines, Cancellation/Refund Policy.

Authentication: Register, Login, Forgot Password, Email Verification, Account Recovery.

Member: My Profile, Edit Profile, My Trips, My Bookings, Messages, Notifications, My Connections, My Reviews, Settings.

Organizer: Create/Edit Trip, Manage Trips, Manage Participants, Booking Management, Organizer Profile, Trip Analytics.

Admin: Dashboard, User Management, Organizer Verification, Trip Management, Booking/Payment Management, Community Moderation, Reports, Reviews, Revenue Analytics, Settings, Audit Logs.

## Business model hypotheses
- Commission on bookings.
- Optional premium membership.
- Organizer fees or paid tools.
- Sponsored placements/advertising.
- Partnerships with hotels, cafes, transport, and activity providers.
- Special events and curated experiences.

Any proposed price (for example, 99 THB/month) is only a hypothesis and must be tested for willingness to pay.

## MVP
**Must-have:** registration/login, profile, trip discovery/details, organizer trip creation, booking workflow, basic buddy discovery/matching, connection requests, basic secure messaging, admin tools, reporting/blocking.

**Should-have:** community, reviews, automated payment integration, advanced notifications, premium membership.

**Future:** AI matching, mobile app, QR check-in, location recommendations, international expansion.

## KPIs
Registered users, monthly active users, trips created, booking conversion, completed bookings/trips, repeat booking and retention, successful connections, ratings, satisfaction, revenue, report-resolution time, safety incidents.

## Legal and operational considerations
Assess Thailand PDPA obligations. Prepare terms, privacy notice, cookie notice where applicable, community/safety rules, and cancellation/refund terms. Confirm whether the actual operating model triggers Thai tour operator, travel business, consumer protection, payment, or other licensing requirements. Obtain qualified local legal advice. Do not launch payments until provider requirements, refunds, and webhook verification are configured.

## Decisions still to validate
Launch geography; minimum age; platform vs direct tour-operator model; organizer verification; booking approval rules; payment provider; cancellation/refund policy; dating-interest launch policy; moderation staffing and emergency escalation.

## AI collaboration rule
Read this file and the latest PROJECT_STATUS.md before work. Do not silently change the product concept, approved brand identity, core scope, or architecture. Ask before major decisions and document changes.
