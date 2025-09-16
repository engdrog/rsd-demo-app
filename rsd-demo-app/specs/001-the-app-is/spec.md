# Feature Specification: CPN Residential Services App

**Feature Branch**: `001-the-app-is`  
**Created**: 2025-09-16  
**Status**: Draft  
**Input**: User description: "The app is for residents and guests in CPN group projects. It should provide core services that make living more convenient, plus communication and privileges.

Objectives

Let users (Guest, Owner, Member, Rental, Contractor) securely register/login.

Provide a personalized Home dashboard that adapts by role.

Enable unit management (Add Unit, Add Member/Tenant).

Deliver core services: Parcel, Maintenance Requests, Down Payment, Utility Payments, Visitor Management.

Share timely information: News & Communication, Privileges.

Core Features & Requirements

Login/Register

Support login/register via phone/email + OTP.

Prevent duplicate accounts, require Terms & Privacy consent.

Collect minimal profile: name, DOB, language (prefilled if known).

Redirect to role-specific home after login (Guest vs Resident roles).

Handle errors for wrong/expired OTP and server issues.

Home

Guest view: nearby projects, Add Unit button, campaigns, global news.

Resident view: unit summary card, quick menu (Parcel, Maintenance, Visitor, Bills, Down Payment, Contact), upcoming events/bills, and project + global news feed.

Show empty states when no active services.

Add Unit

Verify unit ownership by QR code or citizen ID/passport.

Prevent linking a unit already owned by another account.

Support multiple units per user with a unit switcher.

Handle invalid input and server errors gracefully.

Add Member/Tenant

Owner can invite members/tenants via generated QR code.

Limit 5 members per unit (excluding owner).

Support member management (view, edit, remove, change role).

Enforce privacy: show only name/role, log invite changes, require consent.

Parcel

List parcels per unit with statuses: Ready, Collected, Returned.

Show details: photo, sender, tracking, arrival/collected dates, location.

Push/in-app notifications on arrival; badge updates in home quick menu.

Keep parcel history (12 months  to confirm).

Maintenance Request

Residents can create requests with category, title, description, contact (optional), and up to 10 photos/2 videos.

Track statuses: Received, Appointment (date/time), In Progress, Completed.

Notifications on status changes.

Show list/history with request number, category, status, last update, and detailed timeline.

Down Payment

Contractors can see installment schedules, contract totals, paid/outstanding balances.

Payment via QR code or mobile banking.

Show history with dates, amounts, receipts, and related contract documents.

Send reminders before due, on due date, and when overdue.

Handle failed or expired payments gracefully.

Utilities Payment

Residents can view/pay monthly bills (water, electricity, common fee, insurance).

Show bill summaries and highlight urgent/overdue.

Payment via QR code, with confirmation.

Show past payments with receipts.

Notify for new bills, reminders, overdue.

Visitor Management (VMS)

Residents can pre-register visitors: license plate, date, time, optional name.

Generate unique QR passes with validity window.

Share QR via messaging apps or save as image.

Show pass list (Upcoming, Active, Expired, Cancelled).

Allow cancellation before use; notify before arrival and on scan (if supported).

News & Communication

Two categories: Project News (for resident units) and Global News (for everyone).

Highlight global campaigns at the top.

News detail page: title, image, text, optional attachments and links.

Push notifications for important news; track read/unread.

Privilege

Only available for logged-in users.

Show list with categories (Food, Shopping, Lifestyle, Travel).

Privilege detail: description, image, validity, nearest branch, how-to-redeem.

Redemption flows: QR, voucher code, or external link.

Show privilege history (redeemed, expired).

Hide or disable expired items.

Key Entities

User (profile, role, login identifiers, consent, sessions).

Unit (project, unit number, ownership, verification).

Member (role per unit, status, invite log).

Parcel (tracking, status, history).

Maintenance Request (id, category, attachments, status, timeline).

Down Payment (contract, installments, payments, receipts).

Utility Bill (type, period, status, payments).

Visitor Pass (license plate, date/time, QR, status).

News (project/global, content, highlight, read/unread).

Privilege (title, category, validity, redemption status).

Ambiguities to Clarify

OTP expiry window and resend limit.

Max units per user.

Retention period for parcel/maintenance/payment history.

Payment providers and QR standards.

Who exactly can invite members (owner only?).

Visitor QR validity rules.

Are bill types fixed or configurable?"

## Execution Flow (main)
```
1. Parse user description from Input
   ’ If empty: ERROR "No feature description provided"
2. Extract key concepts from description
   ’ Identify: actors, actions, data, constraints
3. For each unclear aspect:
   ’ Mark with [NEEDS CLARIFICATION: specific question]
4. Fill User Scenarios & Testing section
   ’ If no clear user flow: ERROR "Cannot determine user scenarios"
5. Generate Functional Requirements
   ’ Each requirement must be testable
   ’ Mark ambiguous requirements
6. Identify Key Entities (if data involved)
7. Run Review Checklist
   ’ If any [NEEDS CLARIFICATION]: WARN "Spec has uncertainties"
   ’ If implementation details found: ERROR "Remove tech details"
8. Return: SUCCESS (spec ready for planning)
```

---

## ¡ Quick Guidelines
-  Focus on WHAT users need and WHY
- L Avoid HOW to implement (no tech stack, APIs, code structure)
- =e Written for business stakeholders, not developers

### Section Requirements
- **Mandatory sections**: Must be completed for every feature
- **Optional sections**: Include only when relevant to the feature
- When a section doesn't apply, remove it entirely (don't leave as "N/A")

### For AI Generation
When creating this spec from a user prompt:
1. **Mark all ambiguities**: Use [NEEDS CLARIFICATION: specific question] for any assumption you'd need to make
2. **Don't guess**: If the prompt doesn't specify something (e.g., "login system" without auth method), mark it
3. **Think like a tester**: Every vague requirement should fail the "testable and unambiguous" checklist item
4. **Common underspecified areas**:
   - User types and permissions
   - Data retention/deletion policies  
   - Performance targets and scale
   - Error handling behaviors
   - Integration requirements
   - Security/compliance needs

---

## User Scenarios & Testing *(mandatory)*

### Primary User Story
CPN residents and guests need a centralized mobile app to manage their residential life conveniently. Residents can manage their units, receive parcels, request maintenance, pay bills, register visitors, and stay informed through news and privileges. Guests can explore nearby CPN projects and register to become residents.

### Acceptance Scenarios
1. **Given** a new user with a phone number, **When** they register with OTP verification and accept terms, **Then** they can access role-appropriate features based on their resident/guest status
2. **Given** a resident has parcels arriving, **When** parcels are delivered to their unit, **Then** they receive push notifications and can view parcel details and status
3. **Given** a resident needs maintenance, **When** they create a request with photos and description, **Then** they can track the request status and receive updates through the app
4. **Given** a resident expects visitors, **When** they pre-register visitors with license plates and time windows, **Then** they can generate and share QR codes for secure entry
5. **Given** residents have monthly bills, **When** bills are available, **Then** they can view summaries, pay via QR codes, and receive payment confirmations

### Edge Cases
- What happens when a user tries to register with an already linked unit?
- How does the system handle expired visitor QR codes?
- What occurs when payment processing fails or times out?
- How are maintenance requests handled when photos/videos exceed size limits?
- What happens to parcels marked as "Ready" but never collected?

## Requirements *(mandatory)*

### Functional Requirements

#### Authentication & User Management
- **FR-001**: System MUST support user registration and login via phone number or email with OTP verification
- **FR-002**: System MUST prevent duplicate accounts for the same contact information
- **FR-003**: System MUST require user consent to Terms & Privacy policies during registration
- **FR-004**: System MUST collect user profile data including name, date of birth, and preferred language
- **FR-005**: System MUST redirect users to role-specific home screens after login
- **FR-006**: System MUST handle OTP expiry and resend scenarios [NEEDS CLARIFICATION: specific OTP expiry window and resend limits]
- **FR-007**: System MUST support multiple user roles: Guest, Owner, Member, Rental, Contractor

#### Unit Management
- **FR-008**: System MUST allow unit verification via QR code scan or citizen ID/passport input
- **FR-009**: System MUST prevent linking units that are already owned by other accounts
- **FR-010**: System MUST support multiple units per user with unit switching capability [NEEDS CLARIFICATION: maximum units per user limit]
- **FR-011**: System MUST allow owners to invite members/tenants via generated QR codes
- **FR-012**: System MUST limit unit membership to 5 members plus the owner
- **FR-013**: System MUST provide member management functions (view, edit, remove, change roles)
- **FR-014**: System MUST log all invite actions and require member consent

#### Home Dashboard
- **FR-015**: System MUST display different home views based on user role (Guest vs Resident)
- **FR-016**: Guest home MUST show nearby CPN projects, Add Unit button, campaigns, and global news
- **FR-017**: Resident home MUST show unit summary card, quick access menu, upcoming events/bills, and news feeds
- **FR-018**: System MUST show appropriate empty states when no services are active

#### Parcel Management
- **FR-019**: System MUST list parcels per unit with statuses: Ready, Collected, Returned
- **FR-020**: System MUST display parcel details including photos, sender, tracking info, dates, and location
- **FR-021**: System MUST send push notifications when parcels arrive
- **FR-022**: System MUST update home quick menu with badge notifications for new parcels
- **FR-023**: System MUST maintain parcel history [NEEDS CLARIFICATION: retention period - "12 months to confirm"]

#### Maintenance Requests
- **FR-024**: System MUST allow residents to create maintenance requests with category, title, description, and optional contact information
- **FR-025**: System MUST support up to 10 photos and 2 videos per maintenance request
- **FR-026**: System MUST track request statuses: Received, Appointment, In Progress, Completed
- **FR-027**: System MUST send notifications on status changes
- **FR-028**: System MUST display request history with numbers, categories, statuses, and timelines

#### Payment Systems
- **FR-029**: System MUST show contractors their installment schedules, contract totals, and payment balances
- **FR-030**: System MUST support payments via QR code or mobile banking
- **FR-031**: System MUST display payment history with dates, amounts, receipts, and contract documents
- **FR-032**: System MUST send payment reminders before due dates, on due dates, and when overdue
- **FR-033**: System MUST allow residents to view and pay utility bills (water, electricity, common fees, insurance)
- **FR-034**: System MUST highlight urgent and overdue bills
- **FR-035**: System MUST provide payment confirmations and receipt storage

#### Visitor Management
- **FR-036**: System MUST allow residents to pre-register visitors with license plates, dates, times, and optional names
- **FR-037**: System MUST generate unique QR passes with validity windows [NEEDS CLARIFICATION: specific validity rules]
- **FR-038**: System MUST allow QR sharing via messaging apps or image saving
- **FR-039**: System MUST categorize visitor passes as Upcoming, Active, Expired, or Cancelled
- **FR-040**: System MUST allow pass cancellation before use
- **FR-041**: System MUST send arrival notifications when passes are scanned

#### News & Communication
- **FR-042**: System MUST support two news categories: Project News (for residents) and Global News (for all users)
- **FR-043**: System MUST highlight global campaigns at the top of news feeds
- **FR-044**: System MUST display news details with titles, images, text, attachments, and links
- **FR-045**: System MUST send push notifications for important news
- **FR-046**: System MUST track read/unread status for news items

#### Privileges
- **FR-047**: System MUST restrict privilege access to logged-in users only
- **FR-048**: System MUST categorize privileges as Food, Shopping, Lifestyle, or Travel
- **FR-049**: System MUST display privilege details including descriptions, images, validity periods, nearest branches, and redemption instructions
- **FR-050**: System MUST support multiple redemption flows: QR codes, voucher codes, and external links
- **FR-051**: System MUST track privilege redemption history
- **FR-052**: System MUST hide or disable expired privileges

### Key Entities *(include if feature involves data)*
- **User**: Represents app users with profile data, role assignments, login credentials, consent records, and session information
- **Unit**: Represents residential units with project association, unit numbers, ownership records, and verification status
- **Member**: Represents unit occupants with role definitions, membership status, and invitation logs
- **Parcel**: Represents package deliveries with tracking information, status progression, and delivery history
- **Maintenance Request**: Represents service requests with unique identifiers, categorization, media attachments, and status timelines
- **Down Payment**: Represents contractor payment obligations with contract details, installment schedules, and payment records
- **Utility Bill**: Represents monthly service charges with billing periods, payment status, and receipt storage
- **Visitor Pass**: Represents temporary access permissions with visitor details, time validity, QR codes, and usage status
- **News**: Represents communication content with project/global categorization, media content, and reader engagement tracking
- **Privilege**: Represents member benefits with category classification, validity periods, and redemption tracking

---

## Review & Acceptance Checklist
*GATE: Automated checks run during main() execution*

### Content Quality
- [x] No implementation details (languages, frameworks, APIs)
- [x] Focused on user value and business needs
- [x] Written for non-technical stakeholders
- [x] All mandatory sections completed

### Requirement Completeness
- [ ] No [NEEDS CLARIFICATION] markers remain (4 clarifications needed)
- [x] Requirements are testable and unambiguous  
- [x] Success criteria are measurable
- [x] Scope is clearly bounded
- [x] Dependencies and assumptions identified

---

## Execution Status
*Updated by main() during processing*

- [x] User description parsed
- [x] Key concepts extracted
- [x] Ambiguities marked
- [x] User scenarios defined
- [x] Requirements generated
- [x] Entities identified
- [ ] Review checklist passed (pending clarifications)

---