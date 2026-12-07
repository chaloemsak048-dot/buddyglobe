# BuddyGlobe — Database Schema Proposal
Version 1.0 | Proposed only; not implemented  
Database direction: PostgreSQL (initial recommendation: Supabase)

## Purpose and conventions
This is a starting relational model for architecture review, not an executed migration. Prefer UUID primary keys, foreign keys, timestamps, indexes, unique constraints, and explicit authorization policies. Common fields: `id`, `created_at`, `updated_at`.

## Identity and profiles
### users
- `id` UUID PK, mapped to auth user ID where applicable
- `role`: member, organizer, moderator, admin
- `account_status`: active, suspended, pending, closed
- timestamps

### profiles
- `user_id` UUID PK/FK → users.id
- `display_name`, `avatar_path`, `bio`
- `date_of_birth` or privacy-preserving age field (policy pending)
- `general_location`
- `travel_preferences`, `activity_preferences`, `connection_preferences`
- `visibility_settings`
- `verification_status`
- timestamps

Do not expose date of birth, exact location, phone, or private fields publicly by default.

### interests
- `id` UUID PK
- `name` unique
- `category`

### user_interests
- `user_id` FK → users.id
- `interest_id` FK → interests.id
- unique (`user_id`, `interest_id`)

## Trips and organizers
### trip_categories
- `id` UUID PK
- `name` unique
- `description`

### trips
- `id` UUID PK
- `organizer_id` FK → users.id
- `category_id` FK → trip_categories.id
- `title`, `description`
- `destination_name`, `destination_region`
- `meeting_point` (do not expose sensitive details publicly too early)
- `start_at`, `end_at`
- `price_amount`, `currency`
- `min_participants`, `max_participants`
- `status`: draft, pending_review, published, full, cancelled, completed
- `itinerary` (JSONB or normalized itinerary table; decide before migration)
- `included_items`, `excluded_items`, `rules`, `cancellation_policy`
- `cover_image_path`
- timestamps

### trip_members
- `id` UUID PK
- `trip_id` FK → trips.id
- `user_id` FK → users.id
- `membership_status`
- unique (`trip_id`, `user_id`) where appropriate

### organizer_verifications
- `id` UUID PK
- `organizer_id` FK → users.id
- `status`: pending, approved, rejected, expired
- `document_storage_path` (private storage only)
- `reviewed_by` FK → users.id
- `reviewed_at`, `review_notes`
- timestamps

Verification documents must not be stored in a publicly readable bucket.

## Bookings and payments
### bookings
- `id` UUID PK
- `trip_id` FK → trips.id
- `user_id` FK → users.id
- `quantity`, `total_amount`, `currency`
- `status`: pending, confirmed, paid, cancelled, refunded, completed
- `organizer_decision_at`
- timestamps

Add checks for valid quantity and duplicate active bookings as appropriate. Seat allocation must be transaction-safe.

### payments
- `id` UUID PK
- `booking_id` FK → bookings.id
- `provider`, `provider_transaction_id`
- `amount`, `currency`
- `status`: initiated, pending, succeeded, failed, refunded
- `verified_at`
- minimal provider metadata/reference
- timestamps

Never store card numbers, CVV, or payment secrets. Verify webhooks server-side and use idempotency to prevent duplicate processing.

## Connections and messaging
### connections
- `id` UUID PK
- `requester_id`, `recipient_id` FK → users.id
- `connection_type`: friendship, travel_buddy, activity_partner, dating_interest
- `status`: pending, accepted, rejected, cancelled, blocked
- timestamps

Prevent self-connections and define uniqueness for unordered user pairs.

### conversations
- `id` UUID PK
- `conversation_type`: private, trip_group
- nullable `trip_id` FK → trips.id
- timestamps

### conversation_members
- `conversation_id` FK → conversations.id
- `user_id` FK → users.id
- composite PK (`conversation_id`, `user_id`)
- `joined_at`, `left_at`

### messages
- `id` UUID PK
- `conversation_id` FK → conversations.id
- `sender_id` FK → users.id
- `body`, `attachment_path`, `read_at`
- `created_at`

Enforce membership for every read/write. Private conversations must follow consent and safety rules.

## Community
### communities
- `id` UUID PK
- `name`, `description`, `cover_image_path`
- `created_by` FK → users.id
- `visibility`
- timestamps

### community_members
- `community_id` FK → communities.id
- `user_id` FK → users.id
- `membership_role`, `joined_at`
- composite PK (`community_id`, `user_id`)

### posts
- `id` UUID PK
- `community_id` FK → communities.id
- `author_id` FK → users.id
- `body`
- timestamps

### comments
- `id` UUID PK
- `post_id` FK → posts.id
- `author_id` FK → users.id
- `body`
- timestamps

## Reviews, reports, notifications
### reviews
- `id` UUID PK
- `booking_id` FK → bookings.id
- `trip_id` FK → trips.id
- `reviewer_id`, `organizer_id` FK → users.id
- `rating` integer with 1–5 check
- `comment`, `created_at`
- unique (`booking_id`, `reviewer_id`)

Only eligible participants of completed trips can review.

### reports
- `id` UUID PK
- `reporter_id` FK → users.id
- `target_type`: user, trip, post, message
- `target_id` UUID
- `reason`, `details`
- `status`: pending, under_review, resolved, rejected
- `assigned_to` nullable FK → users.id
- `resolution_notes`
- timestamps

Validate target existence and authorization in server-side logic or use a more normalized reporting design.

### notifications
- `id` UUID PK
- `user_id` FK → users.id
- `type`, `title`, `body`
- `resource_type`, `resource_id`
- `read_at`, `created_at`

## Administration
### audit_logs
- `id` UUID PK
- `actor_id` FK → users.id
- `action`, `entity_type`, `entity_id`
- `metadata` JSONB (exclude secrets and unnecessary sensitive data)
- `created_at`

Record sensitive actions such as role changes, suspensions, verification decisions, and moderation outcomes.

## Main relationships
- users 1:1 profiles
- users M:N interests via user_interests
- users 1:M trips as organizer
- trips 1:M bookings
- users 1:M bookings
- trips M:N users via trip_members
- users 1:M connections as requester/recipient
- conversations M:N users via conversation_members
- conversations 1:M messages
- communities M:N users via community_members
- communities 1:M posts
- posts 1:M comments
- bookings 0:1 reviews, subject to eligibility
- users 1:M notifications and reports

## Indexes and constraints to plan
- `trips(status, start_at, destination_region, category_id)`
- `bookings(user_id, status, created_at)`
- `bookings(trip_id, status)`
- `connections(requester_id, status)` and `connections(recipient_id, status)`
- `messages(conversation_id, created_at)`
- `notifications(user_id, read_at, created_at)`
- `reports(status, created_at)`

Add deliberate foreign-key delete behavior, checks for dates/prices/participant limits/ratings, unique membership and review constraints, transaction-safe seat allocation, and payment webhook idempotency.

## Authorization and RLS
If using Supabase:
- Enable RLS on every table exposed through the API.
- Members may access only permitted profile fields.
- Public profile reads must respect visibility settings.
- Users may read only their own bookings and payment records.
- Organizers may manage only their trips and relevant bookings.
- Conversation members may read only their conversations.
- Moderators may access only authorized moderation data.
- Admin actions must be restricted and audited.
- Verification documents and private attachments must use protected storage.

Never rely only on hiding UI controls; enforce authorization in database policies and server-side code.

## Decisions required before migration
Confirm auth identity mapping, profile visibility, age policy, itinerary structure, group bookings, approval workflow, payment provider/webhook model, connection uniqueness/blocking, message retention, account deletion/PDPA workflows, and organizer types.

## Implementation rule
Review this proposal before creating migrations. Claude must explain the final schema, constraints, indexes, RLS policies, and trade-offs. This proposal is not a production-ready security policy until implemented and tested.
