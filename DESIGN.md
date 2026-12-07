# BuddyGlobe — UI Design System
Version 1.0 | Initial specification; refine and approve in Google Stitch

## Design objective
Create a premium, modern, welcoming social travel platform inspired by high-end travel editorial websites: cinematic photography, minimal navigation, clear typography, spacious layouts, and restrained premium accents.

Communicate travel and discovery first, new friendships and shared experiences, trust, clarity, and safety. Do not make the experience look like a conventional dating app.

## Brand tokens
```css
:root {
  --color-deep-navy: #172C3C;
  --color-champagne-gold: #B18A55;
  --color-warm-ivory: #F5F1E9;
  --color-white: #FFFFFF;
}
```
Use Inter/Manrope for English and Anuphan/IBM Plex Sans Thai for Thai. Use an 8-point spacing rhythm where practical, generous whitespace, consistent grid alignment, and accessible contrast.

## Navigation
Desktop: BuddyGlobe logo; Home, Explore Trips, Find Buddies, Community, About Us; Login, Sign Up; primary CTA “Travel With Us”.

Mobile: compact header, accessible menu control, clear touch targets, and an easy-to-find primary CTA. Keep navigation consistent across pages.

## Homepage
### Hero
- Large cinematic travel image, approximately 75–85% of the initial desktop viewport as a starting point.
- Subtle dark overlay if white text is placed over imagery.
- Headline: “MEET NEW PEOPLE. EXPLORE THE WORLD. CREATE MEMORIES TOGETHER.”
- Supporting line: “More than just a trip. Discover new destinations, meaningful friendships, and unforgettable shared experiences.”
- CTAs: “TRAVEL WITH US” and “EXPLORE TRIPS”.

### Brand value strip
Deep Navy background with restrained gold accents. Show: Travel Together; Meet New People; Create Friendships; Discover Experiences. Do not use invented press logos, partner logos, or trust claims.

### Explore Trips preview
Editorial cards with large images, destination, title, category, date, price, available seats, organizer details where available, and a clear View Details action.

### Find Buddies preview
Member cards should feel like a travel community, not a dating app. Show only information members chose to make public. Highlight shared interests and travel preferences where permitted.

### Why BuddyGlobe
Three feature blocks: New Friendships; Shared Experiences; Meaningful Connections.

### Final CTA
Headline: “YOUR NEXT STORY STARTS HERE.” Button: “JOIN BUDDYGLOBE”.

## Reusable page templates
Homepage; Explore Trips; Trip Details; Find Buddies; Public Member Profile; Login/Register; Member Dashboard; My Bookings; Organizer Dashboard; Create/Edit Trip; Admin Dashboard; Community and Post Details.

## Reusable components
Header/navigation, footer, primary/secondary/text buttons, search and filters, trip card, member card, avatar, category chip, rating display (only with real data), booking status, form field/validation, dialog, toast, empty state, loading skeleton, error state, pagination/load-more.

## Interaction states
Define default, hover, focus, active/selected, disabled, loading, and error/validation states. Support keyboard focus and sufficient contrast.

## Responsive behavior
Design desktop, tablet, and mobile. On mobile, stack content logically, keep headlines readable, avoid text over busy imagery, use comfortable touch targets, and prevent horizontal overflow.

## Trust, safety, privacy
Provide clear verification status, report/block actions, privacy settings, trip rules, cancellation terms, organizer information, and booking/payment status. Do not expose private phone numbers, exact home addresses, verification documents, or sensitive account details publicly.

## Stitch-to-development handoff
For every approved screen preserve screen name/purpose, desktop/mobile variants, component states, design tokens, image assets and usage rights, navigation destinations, interaction notes, and unresolved questions. Keep this file synchronized with the latest approved design. Claude should implement the approved design rather than inventing a different visual direction.

## Approval checklist
- [ ] Homepage
- [ ] Navigation
- [ ] Explore Trips
- [ ] Trip Details
- [ ] Find Buddies
- [ ] Public Profile
- [ ] Authentication
- [ ] Member dashboard
- [ ] Organizer pages
- [ ] Admin pages
- [ ] Mobile layouts
- [ ] Accessibility and contrast
