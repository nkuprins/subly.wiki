**Product Owner:** Nikita Kuprins
**Last updated:** 10.11.2026

**Product Goal:** Help people who pay for several recurring subscriptions see what they really spend, avoid surprise renewals and fairly split the plans they share, all in one place.

The backlog is ordered by business value: the most important stories are at the top.
Priorities use **MoSCoW**:

- **Must have**: without it Subly doesn't work. We commit to delivering all of these
- **Should have**: important
- **Could have**: nice extras, only if time allows
- **Won't have**: agreed to leave out of this project

**Story points (SP)** are estimated by the development team (`?` = not estimated yet).

---

## Definition of Done

A user story is **done** when:

- [ ] All acceptance criteria are met
- [ ] Code is reviewed and approved by at least 1 other team member (pull request)
- [ ] Unit tests cover new logic, integration tests cover new pages/endpoints, and all tests pass
- [ ] Merged into `main`
- [ ] No open bugs reported against this story
- [ ] Accepted by the Product Owner

---

## Backlog overview

| Rank | ID              | Issue                                                | Story                                        | Epic              | Priority | SP |
| ---- | --------------- | ---------------------------------------------------- | -------------------------------------------- | ----------------- | -------- | -- |
| 1    | [US-01](#us-01) | [#4](https://github.com/nkuprins/subly/issues/4)     | Register an account                          | Accounts          | Must     | 3  |
| 2    | [US-02](#us-02) | [#5](https://github.com/nkuprins/subly/issues/5)     | Log in and log out                           | Accounts          | Must     | 3  |
| 3    | [US-03](#us-03) | [#6](https://github.com/nkuprins/subly/issues/6)     | Role-based access (USER / ADMIN)             | Accounts          | Must     | 2  |
| 4    | [US-04](#us-04) | [#7](https://github.com/nkuprins/subly/issues/7)     | Add a subscription                           | Subscriptions     | Must     | 5  |
| 5    | [US-05](#us-05) | [#8](https://github.com/nkuprins/subly/issues/8)     | View my subscriptions                        | Subscriptions     | Must     | 2  |
| 6    | [US-06](#us-06) | [#9](https://github.com/nkuprins/subly/issues/9)     | Edit a subscription                          | Subscriptions     | Must     | 3  |
| 7    | [US-07](#us-07) | [#10](https://github.com/nkuprins/subly/issues/10)   | Delete a subscription                        | Subscriptions     | Must     | 2  |
| 8    | [US-08](#us-08) | [#11](https://github.com/nkuprins/subly/issues/11)   | See my monthly and yearly total              | Dashboard         | Must     | 2  |
| 9    | [US-10](#us-10) | [#12](https://github.com/nkuprins/subly/issues/12)   | See upcoming payments                        | Dashboard         | Must     | 2  |
| 10   | [US-11](#us-11) | [#13](https://github.com/nkuprins/subly/issues/13)   | Always show the correct next payment date    | Subscriptions     | Must     | 3  |
| 11   | [US-12](#us-12) | [#14](https://github.com/nkuprins/subly/issues/14)   | Highlight renewals in the next 7 days        | Reminders         | Must     | 1  |
| 12   | [US-14](#us-14) | [#15](https://github.com/nkuprins/subly/issues/15)   | Admin manages categories                     | Admin             | Must     | 3  |
| 13   | [US-15](#us-15) | [#16](https://github.com/nkuprins/subly/issues/16)   | Admin manages the service catalogue          | Admin             | Must     | 5  |
| 14   | [US-16](#us-16) | [#17](https://github.com/nkuprins/subly/issues/17)   | Pick a service from the catalogue            | Subscriptions     | Must     | 3  |
| 15   | [US-21](#us-21) | [#18](https://github.com/nkuprins/subly/issues/18)   | Invite users to a shared subscription        | Shared plans      | Must     | 5  |
| 16   | [US-22](#us-22) | [#19](https://github.com/nkuprins/subly/issues/19)   | Accept or decline a shared plan invitation   | Shared plans      | Must     | 3  |
| 17   | [US-23](#us-23) | [#20](https://github.com/nkuprins/subly/issues/20)   | See the split of a shared subscription       | Shared plans      | Must     | 5  |
| 18   | [US-09](#us-09) | [#103](https://github.com/nkuprins/subly/issues/103) | See cost breakdown by category               | Dashboard         | Should   | ?  |
| 19   | [US-13](#us-13) | [#106](https://github.com/nkuprins/subly/issues/106) | Warn before a free trial becomes paid        | Reminders         | Should   | ?  |
| 20   | [US-33](#us-33) | [#109](https://github.com/nkuprins/subly/issues/109) | Profile settings page                        | Accounts          | Should   | ?  |
| 21   | [US-34](#us-34) | [#112](https://github.com/nkuprins/subly/issues/112) | Change my password                           | Accounts          | Should   | ?  |
| 22   | [US-30](#us-30) | [#121](https://github.com/nkuprins/subly/issues/121) | Leave a shared plan                          | Shared plans      | Should   | ?  |
| 23   | [US-31](#us-31) | [#124](https://github.com/nkuprins/subly/issues/124) | Owner removes a member from a shared plan    | Shared plans      | Should   | ?  |
| 24   | [US-19](#us-19) | [#127](https://github.com/nkuprins/subly/issues/127) | Cancel a subscription and keep it in history | History & savings | Should   | ?  |
| 25   | [US-20](#us-20) | [#130](https://github.com/nkuprins/subly/issues/130) | See how much I saved since cancelling        | History & savings | Should   | ?  |
| 26   | [US-29](#us-29) | [#133](https://github.com/nkuprins/subly/issues/133) | Set a custom split for a shared subscription | Shared plans      | Could    | ?  |
| 27   | [US-24](#us-24) | [#136](https://github.com/nkuprins/subly/issues/136) | Record payment history on each renewal       | History & savings | Could    | ?  |
| 28   | [US-25](#us-25) | [#139](https://github.com/nkuprins/subly/issues/139) | See my spending over time                    | History & savings | Could    | ?  |
| 29   | [US-26](#us-26) | [#142](https://github.com/nkuprins/subly/issues/142) | See one combined summary in my currency      | Currency          | Could    | ?  |
| 30   | [US-18](#us-18) | [#145](https://github.com/nkuprins/subly/issues/145) | Fixed exchange rates as a fallback           | Currency          | Could    | ?  |
| 31   | [US-32](#us-32) | [#146](https://github.com/nkuprins/subly/issues/146) | Admin updates fixed exchange rates           | Currency          | Could    | ?  |
| 32   | [US-27](#us-27) | [#149](https://github.com/nkuprins/subly/issues/149) | Admin views platform statistics              | Admin             | Could    | ?  |
| 33   | [US-35](#us-35) | [#152](https://github.com/nkuprins/subly/issues/152) | Reset a forgotten password                   | Accounts          | Could    | ?  |
| 34   | [US-28](#us-28) | [#155](https://github.com/nkuprins/subly/issues/155) | Email reminders before renewals              | Reminders         | Could    | ?  |
| 35   | [US-36](#us-36) | [#158](https://github.com/nkuprins/subly/issues/158) | Delete my account                            | Accounts          | Could    | ?  |

---

## Epics

| Epic              | Description                                                                  |
| ----------------- | ---------------------------------------------------------------------------- |
| Accounts          | Registration, login, roles, profile and time zone settings                   |
| Subscriptions     | Adding and managing a user's subscriptions and keeping payment dates current |
| Dashboard         | Totals, category breakdown and upcoming payments                             |
| Reminders         | Renewal and free trial warnings                                              |
| Admin             | Service catalogue, categories and statistics                                 |
| Currency          | Dashboard currency selector, combined summary and exchange rates             |
| Shared plans      | Sharing a subscription and splitting its cost                                |
| History & savings | Cancelled subscriptions, payment history and savings                         |

---

## User stories: Must have

### <a id="us-01"></a>US-01 Register an account

**As a** new visitor, **I want to** create an account, **so that** my subscriptions are saved and private.

**Acceptance criteria**

- Registration requires a username, a name, an email and a password
- The password is entered twice, and both entries must match
- Email and username must be unique. A duplicate shows an error message
- Password must be 15 to 64 characters long
- New accounts get the USER role and the time zone Europe/Riga

### <a id="us-02"></a>US-02 Log in and log out

**As a** registered user, **I want to** log in and log out, **so that** only I can see my subscriptions.

**Acceptance criteria**

- A user can log in with username and password
- Wrong credentials show an error message without saying which one was wrong
- After login the user is taken to their dashboard
- A visitor who is not logged in (or has logged out) is sent to the login page when opening any protected page

### <a id="us-03"></a>US-03 Role-based access (USER / ADMIN)

**As an** admin, **I want** admin pages to be restricted to admins, **so that** normal users cannot change categories or the service catalogue.

**Acceptance criteria**

- An admin can log in from the first start without registering
- An admin home page exists (a placeholder until [US-14](#us-14) and [US-15](#us-15) add content)
- Only users with the ADMIN role can open admin pages
- A USER who opens an admin page sees an "access denied" page

### <a id="us-04"></a>US-04 Add a subscription

**As a** user, **I want to** add a subscription, **so that** I can track what I pay.

**Acceptance criteria**

- Fields: service name, category, price, billing cycle (monthly / yearly), next payment date
- All fields above are required
- Different users can have custom services with the same name (e.g. "My gym")
- Categories are chosen from a predefined list (e.g. Streaming, Music, Software, Gym, News, Other. The exact list can differ a little) until admins manage them ([US-14](#us-14))
- Prices are in EUR
- Optional: a "Free trial" checkbox. If ticked, the trial ends on the next payment date
- Optional: "Max participants" (default 1). 2 or more makes the subscription shared ([US-21](#us-21)). It cannot be changed after saving
- Price must be greater than 0 and have at most 2 decimal places
- Price must be at least 0.01 per participant (e.g. at least 0.05 for 5 participants)
- Next payment date cannot be before today in my time zone
- After saving, the subscription appears in my list

### <a id="us-05"></a>US-05 View my subscriptions

**As a** user, **I want to** see a list of all my subscriptions, **so that** I have everything in one place.

**Acceptance criteria**

- The list shows service name, price, my share ([US-23](#us-23)), currency, billing cycle and next payment date
- The list shows only my own subscriptions
- An empty list shows a message with a link to add a subscription

### <a id="us-06"></a>US-06 Edit a subscription

**As a** user, **I want to** edit a subscription, **so that** I can update it when the price or plan changes.

**Acceptance criteria**

- Price, billing cycle, next payment date and free trial can always be changed
- The service (name and category) cannot be changed after the subscription is added
- The same validation rules as in [US-04](#us-04) apply
- The dashboard totals update after saving
- I can only edit my own subscriptions. Trying to edit someone else's gives "access denied"

### <a id="us-07"></a>US-07 Delete a subscription

**As a** user, **I want to** delete a subscription, **so that** I can remove one I added by mistake.

**Acceptance criteria**

- The app asks for confirmation before deleting
- A deleted subscription disappears from the list and the dashboard totals
- I can only delete my own subscriptions. Trying to delete someone else's gives "access denied"

### <a id="us-08"></a>US-08 See my monthly and yearly total

**As a** user, **I want to** see my total monthly and yearly cost, **so that** I know how much I really spend.

**Acceptance criteria**

- Monthly total = monthly subscriptions + (yearly subscriptions divided by 12)
- Yearly total = (monthly subscriptions times 12) + yearly subscriptions
- Totals are shown in EUR by default. The dashboard has a currency selector (e.g. EUR, USD, GBP, the exact list can differ)
- When another currency is selected, all dashboard amounts (totals, upcoming payments, category breakdown, savings) are converted with fixed exchange rates ([US-18](#us-18))
- Totals are calculated at full precision and rounded to 2 decimal places only when shown (e.g. a yearly plan of 100.00 € counts as 8.33 € per month)
- Subscriptions still in a free trial are included at their after-trial price

### <a id="us-10"></a>US-10 See upcoming payments

**As a** user, **I want to** see my upcoming payments, **so that** I know what will be charged soon.

**Acceptance criteria**

- The dashboard lists subscriptions with a next payment date in the next 30 days, soonest first
- Each item shows service name, price and payment date
- If nothing is due in the next 30 days, a "No payments in the next 30 days" message is shown

### <a id="us-11"></a>US-11 Always show the correct next payment date

**As a** user, **I want** the next payment date to update by itself, **so that** I don't have to change it after every payment.

**Acceptance criteria**

- The next payment date shown is always today or later, without me editing it
- It follows the payment date I entered ([US-04](#us-04)): the same day every month (monthly) or the same date every year (yearly)
- The original day of the month is kept: 31 Jan, then 28/29 Feb, then 31 Mar, then 30 Apr
- A yearly plan on 29 Feb moves to 28 Feb in non-leap years
- "Today" is the date in my time zone ([US-33](#us-33)): the next payment date moves on the day it passes in my time zone

### <a id="us-12"></a>US-12 Highlight renewals in the next 7 days

**As a** user, **I want** subscriptions renewing in the next 7 days to be highlighted, **so that** I'm not surprised by a charge.

**Acceptance criteria**

- Items in the upcoming payments list ([US-10](#us-10)) with a payment date within 7 days are highlighted
- Subscriptions renewing in 8 or more days are not highlighted
- The highlight shows how many days are left

### <a id="us-14"></a>US-14 Admin manages categories

**As an** admin, **I want to** create, edit and delete categories, **so that** subscriptions can be grouped.

**Acceptance criteria**

- An admin can add, rename and delete categories
- Category names must be unique
- Renaming a category changes it for all services that use it
- A category that is used by any service (catalogue or custom) cannot be deleted (an error message explains why)
- The predefined categories from [US-04](#us-04) can be renamed and deleted like any other

### <a id="us-15"></a>US-15 Admin manages the service catalogue

**As an** admin, **I want to** manage a catalogue of popular services, **so that** users can add subscriptions quickly.

**Acceptance criteria**

- An admin can add, edit and delete catalogue services
- The admin sees and manages only catalogue services, not users' custom services
- Each service has a name, logo and category. The catalogue has no prices or billing cycles
- Catalogue service names must be unique
- A service that is used by subscriptions cannot be deleted (an error message explains why)

### <a id="us-16"></a>US-16 Pick a service from the catalogue

**As a** user, **I want to** pick a service from the catalogue when adding a subscription, **so that** I don't have to type everything myself.

**Acceptance criteria**

- The "add subscription" form lets me choose a catalogue service from a list that shows each service's logo and name
- Choosing a service links my subscription to it. The name and category come from the catalogue service
- I always type the price and choose the billing cycle myself
- I can still add a custom subscription that is not in the catalogue

### <a id="us-21"></a>US-21 Invite users to a shared subscription

**As a** subscription owner, **I want to** invite other users to a subscription, **so that** we can split the cost.

**Acceptance criteria**

- Only a shared subscription (max participants 2 or more, [US-04](#us-04)) can have invitations
- The owner can invite another registered user by username or email
- When all places are taken (members including the owner = max participants), the invite form is hidden
- Inviting an unknown user, or yourself, shows an error message
- The owner cannot invite someone who is already a member or has a pending invitation. Someone who declined can be invited again
- The invited user sees the pending invitation on their dashboard (service, owner, full price)
- The owner sees the list of pending invitations
- Only the owner can invite people to the subscription

### <a id="us-22"></a>US-22 Accept or decline a shared plan invitation

**As an** invited user, **I want to** accept or decline an invitation, **so that** I only join plans I really share.

**Acceptance criteria**

- An invited user can accept or decline a pending invitation
- Accepting shows an error message if all places in the plan are already taken
- After accepting, the shared subscription appears in my list
- After declining, the invitation disappears for me
- After I accept or decline, the invitation leaves the owner's pending list. An accepted user shows in the plan's members
- Members cannot edit or delete the shared subscription. Only the owner can
- If the owner deletes the subscription, it disappears for all members

### <a id="us-23"></a>US-23 See the split of a shared subscription

**As a** member of a shared plan, **I want to** see how the cost is split, **so that** everyone knows who pays how much.

**Acceptance criteria**

- The price is split equally between the owner and all members who accepted
- If the price can't be split into equal cents, the owner pays the leftover cent(s) (e.g. 10.00 € split 3 ways: the owner pays 3.34 €, members 3.33 € each)
- Shares are in whole cents, and totals use each person's share (e.g. a 100.00 € yearly plan split 3 ways: a member's share is 33.33 € per year, shown as 2.78 € per month)
- The owner and all members see the full split: the full price, every person in the plan and each person's share
- Each person's dashboard totals count only their own share
- The subscription list shows both the full price and my share, and upcoming payments show my share
- Pending and declined invitations are not part of the split

---

## User stories: Should have

### <a id="us-09"></a>US-09 See cost breakdown by category

**As a** user, **I want to** see how much I spend per category, **so that** I know where my money goes.

**Acceptance criteria**

- The dashboard shows the monthly cost per category (e.g. Streaming, Music, Gym)
- Each category also shows a bar. The largest category has the full bar, and the other bars are scaled to it
- Categories with no subscriptions are not shown
- For shared subscriptions, only my own share counts ([US-23](#us-23))

### <a id="us-13"></a>US-13 Warn before a free trial becomes paid

**As a** user, **I want to** be warned before a free trial ends, **so that** I can cancel it in time if I don't want it.

**Acceptance criteria**

- Free trial subscriptions with a next payment date within 7 days show a "trial ends soon" warning
- The warning shows the date the trial ends and the price after the trial
- A free trial shows only this warning, not the renewal highlight ([US-12](#us-12))
- After the trial ends, the subscription is no longer a free trial, so the warning does not come back

### <a id="us-33"></a>US-33 Profile settings page

**As a** user, **I want** a profile settings page, **so that** I can see and change my account details in one place.

**Acceptance criteria**

- A logged-in user can open the profile settings page by clicking their username in the header
- The page shows my username, name, email and time zone
- I can change my username, name, email and time zone
- Username and email must stay unique (a duplicate shows an error message)
- The time zone is chosen from a list
- After saving, I am logged out and log in again with my new details
- Only I can see and change my own profile

### <a id="us-34"></a>US-34 Change my password

**As a** user, **I want to** change my password, **so that** I can keep my account secure.

**Acceptance criteria**

- In profile settings I can change my password by entering my current password and a new one
- A wrong current password shows an error message
- The new password follows the [US-01](#us-01) rules and must differ from the current one
- After changing, I am logged out and can log in only with the new password

### <a id="us-30"></a>US-30 Leave a shared plan

**As a** member of a shared plan, **I want to** leave it, **so that** I stop paying a share of a plan I no longer use.

**Acceptance criteria**

- A member can leave a shared plan they accepted
- Someone who left can be invited again ([US-21](#us-21))
- The app asks for confirmation before leaving
- After leaving, the subscription disappears from my list and my totals
- The split is recalculated for the remaining people
- The owner cannot leave their own subscription (they can delete it instead, or cancel it once [US-19](#us-19) is done)

### <a id="us-31"></a>US-31 Owner removes a member from a shared plan

**As a** subscription owner, **I want to** remove a member, **so that** the split matches who really shares the plan.

**Acceptance criteria**

- The owner can remove any member who accepted, and cancel any pending invitation
- The app asks for confirmation before removing
- The removed member no longer sees the subscription in their list or totals
- A removed member can be invited again ([US-21](#us-21))
- The split is recalculated for the remaining people

### <a id="us-19"></a>US-19 Cancel a subscription and keep it in history

**As a** user, **I want to** mark a subscription as cancelled instead of deleting it, **so that** I keep a record of it.

**Acceptance criteria**

- The app asks for confirmation before cancelling
- After cancelling, no more payments are expected: it is no longer included in totals, the category breakdown, upcoming payments, renewal highlights or trial warnings
- It moves straight away to a separate "Cancelled" tab on the subscriptions page. The tab shows the date it ends (the end of the period I already paid for, its next payment date)
- Only the owner can cancel a shared subscription. It is then no longer counted for members either
- The owner can reactivate a cancelled subscription: it counts in totals again, and its next payment date is recalculated from the original payment date ([US-11](#us-11))

### <a id="us-20"></a>US-20 See how much I saved since cancelling

**As a** user, **I want to** see how much money I saved by cancelling, **so that** I stay motivated to cut unused subscriptions.

**Acceptance criteria**

- Each cancelled subscription shows "You saved X since cancelling"
- Savings = price times the number of payments that would have happened from the end date on (the end date counts, because that payment was skipped. E.g. a 10.00 € monthly plan that ended on 5 Feb shows 20.00 € saved on 6 Mar)
- For a shared subscription, savings use my own share instead of the full price
- The dashboard shows the total savings across all cancelled subscriptions

---

## User stories: Could have

### <a id="us-29"></a>US-29 Set a custom split for a shared subscription

**As a** subscription owner, **I want to** set a custom percentage for each member, **so that** the cost is split the way we actually pay.

**Acceptance criteria**

- The split is equal by default ([US-23](#us-23)). The owner can switch to a custom split
- The owner sets a percentage for each accepted member
- The owner's share is 100% minus the members' percentages
- The members' percentages together cannot be more than 100%
- When the price changes, the percentages stay the same and the amounts are recalculated
- When a member leaves or is removed ([US-30](#us-30), [US-31](#us-31)), their percentage goes back to the owner

### <a id="us-24"></a>US-24 Record payment history on each renewal

**As a** user, **I want** every renewal to be recorded, **so that** I can see what I paid in the past.

**Acceptance criteria**

- My payment history has one entry per past payment date, at the price I paid then
- I can see a list of my past payments. Each shows service, date, amount and currency
- For a shared subscription, each person's history shows their own share as the amount

### <a id="us-25"></a>US-25 See my spending over time

**As a** user, **I want to** see a chart of my spending per month, **so that** I can see whether I spend more or less over time.

**Acceptance criteria**

- A chart shows the total paid per month for the last 12 months, based on my payment history ([US-24](#us-24))
- Amounts are converted to the currency selected on the dashboard ([US-08](#us-08))

### <a id="us-26"></a>US-26 See one combined summary in my currency

**As a** user, **I want** all my costs combined into one summary in my currency, **so that** I see my real total in one number.

**Acceptance criteria**

- The dashboard shows one summary of all my costs
- Amounts in other currencies are converted to my currency with exchange rates from an external API (e.g. Frankfurter)
- Exchange rates update automatically once a day. If the update fails, the last known rates are used
- Converted amounts also show the original (e.g. "≈ 43.50 zł (10.00 €)")
- Converted amounts follow the rounding rule in [US-08](#us-08) (full precision, rounded only when shown)
- All other totals (category breakdown, savings, spending chart) are also converted and shown as one number

### <a id="us-18"></a>US-18 Fixed exchange rates as a fallback

**As a** user, **I want** conversion to work even when the external API is not available, **so that** my combined summary is always shown.

**Acceptance criteria**

- Fixed exchange rates for every supported currency are stored in the app
- The fixed rates are used when the external API ([US-26](#us-26)) has never returned rates
- Live rates from the API replace the fixed rates as soon as they are available

### <a id="us-32"></a>US-32 Admin updates fixed exchange rates

**As an** admin, **I want to** update the fixed exchange rates, **so that** the fallback conversion stays realistic.

**Acceptance criteria**

- An admin can view and edit the fixed rate to EUR for each supported currency
- A rate must be greater than 0
- When fixed rates are in use ([US-18](#us-18)), users' totals use the new rate straight away

### <a id="us-27"></a>US-27 Admin views platform statistics

**As an** admin, **I want to** see platform statistics, **so that** I understand how Subly is used.

**Acceptance criteria**

- Shows the top 5 most popular services (by number of active subscriptions)
- Popularity counts only subscriptions picked from the catalogue ([US-16](#us-16)). Custom ones are not counted
- Shows the average monthly spend per user (counting each user's own share of shared plans). All accounts count as users, including the admin
- Shows the total number of users and active subscriptions

### <a id="us-35"></a>US-35 Reset a forgotten password

**As a** registered user who forgot my password, **I want to** reset it by email, **so that** I can get back into my account.

**Acceptance criteria**

- The login page has a "Forgot password?" link where I enter my email
- If the email belongs to an account, a reset link is sent to it. The page shows the same message either way (it doesn't reveal whether the email exists)
- The reset link works only once and expires after 1 hour
- The new password follows the [US-01](#us-01) rules

### <a id="us-28"></a>US-28 Email reminders before renewals

**As a** user, **I want to** get an email before a renewal, **so that** I'm reminded even when I don't open Subly.

**Acceptance criteria**

- An email is sent 3 days before each renewal
- A user can turn email reminders on or off in their profile settings
- Each renewal sends at most one reminder email
- Cancelled subscriptions ([US-19](#us-19)) get no reminder emails

### <a id="us-36"></a>US-36 Delete my account

**As a** user, **I want to** delete my account, **so that** my data is removed when I stop using Subly.

**Acceptance criteria**

- In profile settings I can delete my account after confirming with my password
- All my subscriptions, custom services, payment history and invitations are deleted
- Shared subscriptions I own are deleted for all members. For plans I'm a member of, the split is recalculated (as in [US-30](#us-30))
- After deleting, I'm logged out and can no longer log in

---

## Won't have

- Automatic detection of subscriptions from bank data
- Mobile app
- Real payments between users (Subly only tracks who pays how much)
- Each user choosing their own currency (was US-17, [#115](https://github.com/nkuprins/subly/issues/115)). The dashboard currency selector is used instead ([US-08](#us-08))
- Separate individual and shared summaries with one line per currency (was US-37, [#118](https://github.com/nkuprins/subly/issues/118)). The dashboard shows one converted total instead ([US-08](#us-08))

