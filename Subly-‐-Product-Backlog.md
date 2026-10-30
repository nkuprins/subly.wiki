

**Product Owner:** Nikita Kuprins
**Last updated:** 2026-10-30

The backlog is ordered by business value: the most important stories are at the top.
**MVP** stories are what we commit to deliver. **Nice to have** stories are done only if time allows.
**Story points (SP)** are estimated by the development team with Planning Poker during Sprint Planning (`?` = not estimated yet).

---

## Definition of Done

A user story is **done** when:

- [ ] All acceptance criteria are met
- [ ] Code is reviewed and approved by at least 1 other team member (pull request)
- [ ] Unit tests are written and all tests pass
- [ ] Merged into `main`
- [ ] No known bugs in the feature
- [ ] Accepted by the Product Owner at the Sprint Review

---

## Backlog overview

| Rank | ID | Story | Epic | Priority | SP |
|---|---|---|---|---|---|
| 1 | US-01 | Register an account | Accounts | MVP | ? |
| 2 | US-02 | Log in and log out | Accounts | MVP | ? |
| 3 | US-03 | Role-based access (USER / ADMIN) | Accounts | MVP | ? |
| 4 | US-04 | Add a subscription | Subscriptions | MVP | ? |
| 5 | US-05 | View my subscriptions | Subscriptions | MVP | ? |
| 6 | US-06 | Edit a subscription | Subscriptions | MVP | ? |
| 7 | US-07 | Delete a subscription | Subscriptions | MVP | ? |
| 8 | US-08 | See my monthly and yearly total | Dashboard | MVP | ? |
| 9 | US-09 | See cost breakdown by category | Dashboard | MVP | ? |
| 10 | US-10 | See upcoming payments | Dashboard | MVP | ? |
| 11 | US-11 | Next payment date moves forward automatically | Reminders | MVP | ? |
| 12 | US-12 | Highlight renewals in the next 7 days | Reminders | MVP | ? |
| 13 | US-13 | Warn before a free trial becomes paid | Reminders | MVP | ? |
| 14 | US-14 | Admin manages categories | Admin | MVP | ? |
| 15 | US-15 | Admin manages the service catalogue | Admin | MVP | ? |
| 16 | US-16 | Pick a service from the catalogue | Subscriptions | MVP | ? |
| 17 | US-17 | Choose my display currency | Currency | MVP | ? |
| 18 | US-18 | Convert prices with fixed exchange rates | Currency | MVP | ? |
| 19 | US-19 | Cancel a subscription and keep it in history | History & savings | Nice to have | ? |
| 20 | US-20 | See how much I saved since cancelling | History & savings | Nice to have | ? |
| 21 | US-21 | Invite users to a shared subscription | Shared plans | Nice to have | ? |
| 22 | US-22 | Accept or decline a shared plan invitation | Shared plans | Nice to have | ? |
| 23 | US-23 | See my share of a shared subscription | Shared plans | Nice to have | ? |
| 24 | US-24 | Record payment history on each renewal | History & savings | Nice to have | ? |
| 25 | US-25 | See my spending over time | History & savings | Nice to have | ? |
| 26 | US-26 | Live exchange rates from an external API | Currency | Nice to have | ? |
| 27 | US-27 | Admin views platform statistics | Admin | Nice to have | ? |
| 28 | US-28 | Email reminders before renewals | Reminders | Nice to have | ? |

---

## Epics

| Epic | Description |
|---|---|
| Accounts | Registration, login and roles |
| Subscriptions | Adding and managing a user's subscriptions |
| Dashboard | Totals, category breakdown and upcoming payments |
| Reminders | Renewal and free trial warnings, payment date updates |
| Admin | Service catalogue, categories and statistics |
| Currency | Display currency and price conversion |
| Shared plans | Sharing a subscription and splitting its cost |
| History & savings | Cancelled subscriptions, payment history and savings |

---

## User stories – MVP

### US-01 Register an account
**As a** new visitor, **I want to** create an account, **so that** my subscriptions are saved and private.

**Acceptance criteria**
- Registration requires a username, an email and a password
- Email and username must be unique; a duplicate shows an error message
- Password must be at least 8 characters
- Passwords are stored hashed, never in plain text
- New accounts get the USER role

### US-02 Log in and log out
**As a** registered user, **I want to** log in and log out, **so that** only I can see my subscriptions.

**Acceptance criteria**
- A user can log in with email (or username) and password
- Wrong credentials show an error message without saying which field was wrong
- After login the user is taken to their dashboard
- After logout, protected pages are no longer accessible

### US-03 Role-based access (USER / ADMIN)
**As an** admin, **I want** admin pages to be restricted, **so that** normal users cannot change the service catalogue.

**Acceptance criteria**
- Only users with the ADMIN role can open admin pages
- A USER who opens an admin page gets an "access denied" response
- Users can only see and change their own subscriptions

### US-04 Add a subscription
**As a** user, **I want to** add a subscription, **so that** I can track what I pay.

**Acceptance criteria**
- Fields: service name, category, price, currency, billing cycle (monthly / yearly), next payment date
- Optional: free trial end date
- Price must be greater than 0
- Next payment date cannot be in the past
- After saving, the subscription appears in my list and on my dashboard

### US-05 View my subscriptions
**As a** user, **I want to** see a list of all my subscriptions, **so that** I have everything in one place.

**Acceptance criteria**
- The list shows service name, category, price, currency, billing cycle and next payment date
- The list shows only my own subscriptions
- An empty list shows a message with a link to add a subscription

### US-06 Edit a subscription
**As a** user, **I want to** edit a subscription, **so that** I can update it when the price or plan changes.

**Acceptance criteria**
- All fields from US-04 can be changed
- The same validation rules as in US-04 apply
- The dashboard totals update after saving

### US-07 Delete a subscription
**As a** user, **I want to** delete a subscription, **so that** I can remove one I added by mistake.

**Acceptance criteria**
- The app asks for confirmation before deleting
- A deleted subscription disappears from the list and the dashboard totals

### US-08 See my monthly and yearly total
**As a** user, **I want to** see my total monthly and yearly cost, **so that** I know how much I really spend.

**Acceptance criteria**
- Monthly total = monthly subscriptions + (yearly subscriptions ÷ 12)
- Yearly total = (monthly subscriptions × 12) + yearly subscriptions
- Totals are shown in my display currency (see US-17)
- Amounts are rounded to 2 decimal places

### US-09 See cost breakdown by category
**As a** user, **I want to** see how much I spend per category, **so that** I know where my money goes.

**Acceptance criteria**
- The dashboard shows the monthly cost per category (e.g. Streaming, Music, Gym)
- Each category also shows its percentage of the monthly total
- Categories with no subscriptions are not shown

### US-10 See upcoming payments
**As a** user, **I want to** see my upcoming payments, **so that** I know what will be charged soon.

**Acceptance criteria**
- The dashboard lists subscriptions sorted by next payment date, soonest first
- Each item shows service name, price and payment date

### US-11 Next payment date moves forward automatically
**As a** user, **I want** the next payment date to update by itself, **so that** I don't have to change it after every payment.

**Acceptance criteria**
- A daily job checks all subscriptions
- When the next payment date has passed, it moves forward by 1 month (monthly) or 1 year (yearly)
- Dates at the end of the month are handled correctly (e.g. 31 January → 28/29 February)

### US-12 Highlight renewals in the next 7 days
**As a** user, **I want** subscriptions renewing in the next 7 days to be highlighted, **so that** I'm not surprised by a charge.

**Acceptance criteria**
- Subscriptions with a next payment date within 7 days are visually highlighted on the dashboard
- Subscriptions renewing in 8 or more days are not highlighted
- The highlight shows how many days are left

### US-13 Warn before a free trial becomes paid
**As a** user, **I want to** be warned before a free trial ends, **so that** I can cancel it in time if I don't want it.

**Acceptance criteria**
- Subscriptions with a trial end date within 7 days show a "trial ends soon" warning
- The warning shows the trial end date and the price after the trial
- After the trial end date, the warning disappears

### US-14 Admin manages categories
**As an** admin, **I want to** create, edit and delete categories, **so that** subscriptions can be grouped.

**Acceptance criteria**
- An admin can add, rename and delete categories
- Category names must be unique
- A category that is used by subscriptions cannot be deleted (an error message explains why)

### US-15 Admin manages the service catalogue
**As an** admin, **I want to** manage a catalogue of popular services, **so that** users can add subscriptions quickly.

**Acceptance criteria**
- An admin can add, edit and delete catalogue services
- Each service has a name, logo (image URL), category and default price with currency
- Service names must be unique

### US-16 Pick a service from the catalogue
**As a** user, **I want to** pick a service from the catalogue when adding a subscription, **so that** I don't have to type everything myself.

**Acceptance criteria**
- The "add subscription" form lets me search and choose a catalogue service
- Choosing a service pre-fills its name, logo, category, price and currency
- I can still change the pre-filled price
- I can still add a custom subscription that is not in the catalogue

### US-17 Choose my display currency
**As a** user, **I want to** choose the currency my totals are shown in, **so that** I see my spending in the currency I use.

**Acceptance criteria**
- At registration the display currency is EUR by default
- I can change my display currency in my profile settings
- Supported currencies: at least EUR, USD and GBP
- All totals on the dashboard use my display currency

### US-18 Convert prices with fixed exchange rates
**As a** user, **I want** subscriptions in other currencies to be converted, **so that** my totals are correct.

**Acceptance criteria**
- Exchange rates are stored in the database and can be updated by an admin
- A subscription in USD is converted to my display currency in all totals
- The subscription list still shows the original price and currency
- Conversion results are rounded to 2 decimal places

---

## User stories – Nice to have

### US-19 Cancel a subscription and keep it in history
**As a** user, **I want to** mark a subscription as cancelled instead of deleting it, **so that** I keep a record of it.

**Acceptance criteria**
- A "cancel" action stores the cancellation date
- Cancelled subscriptions are no longer included in totals, upcoming payments or reminders
- Cancelled subscriptions are shown in a separate "History" list

### US-20 See how much I saved since cancelling
**As a** user, **I want to** see how much money I saved by cancelling, **so that** I stay motivated to cut unused subscriptions.

**Acceptance criteria**
- Each cancelled subscription shows "You saved X since cancelling"
- Savings = price × number of payments that would have happened since the cancellation date
- The dashboard shows the total savings across all cancelled subscriptions

### US-21 Invite users to a shared subscription
**As a** subscription owner, **I want to** invite other users to a subscription, **so that** we can split the cost.

**Acceptance criteria**
- The owner can invite another registered user by username or email
- The owner cannot invite the same user twice
- The invited user sees a pending invitation

### US-22 Accept or decline a shared plan invitation
**As an** invited user, **I want to** accept or decline an invitation, **so that** I only join plans I really share.

**Acceptance criteria**
- An invited user can accept or decline a pending invitation
- After accepting, the shared subscription appears in my list
- After declining, the invitation disappears and the owner sees it was declined

### US-23 See my share of a shared subscription
**As a** member of a shared plan, **I want to** see my share of the cost, **so that** my totals are correct.

**Acceptance criteria**
- The price is split equally between the owner and all members who accepted
- Each member's dashboard counts only their own share
- The subscription shows the members and each person's share

### US-24 Record payment history on each renewal
**As a** user, **I want** every renewal to be recorded, **so that** I can see what I paid in the past.

**Acceptance criteria**
- When the daily job moves the next payment date forward (US-11), it saves a payment record
- A payment record has the subscription, date, amount and currency
- I can see a list of my past payments

### US-25 See my spending over time
**As a** user, **I want to** see a chart of my spending per month, **so that** I can see whether I spend more or less over time.

**Acceptance criteria**
- A chart shows the total paid per month for the last 12 months
- Amounts are shown in my display currency

### US-26 Live exchange rates from an external API
**As a** user, **I want** exchange rates to be up to date, **so that** my converted totals are accurate.

**Acceptance criteria**
- Rates are fetched from an external API (e.g. Frankfurter) once a day
- Fetched rates replace the stored rates from US-18
- If the API is unavailable, the last stored rates are used and an error is logged

### US-27 Admin views platform statistics
**As an** admin, **I want to** see platform statistics, **so that** I understand how Subly is used.

**Acceptance criteria**
- Shows the most popular services (by number of active subscriptions)
- Shows the average monthly spend per user
- Shows the total number of users and active subscriptions

### US-28 Email reminders before renewals
**As a** user, **I want to** get an email before a renewal, **so that** I'm reminded even when I don't open Subly.

**Acceptance criteria**
- An email is sent 3 days before each renewal
- A user can turn email reminders on or off in their profile settings
- Each renewal sends at most one reminder email
