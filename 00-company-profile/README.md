# Hops & Co: Company Profile (Fictional)

*This is a fictional company created for portfolio purposes. It is based on typical small hospitality businesses.*

## 1. Overview

Hops & Co is a craft beer bar with 10-15 staff, one site and a mostly card-based trade. It takes bookings online and holds a small amount of customer and staff data. It has no dedicated IT staff, and the owner handles the technology.

## 2. Business Context

- **Location:** City-centre venue in the Western Algarve, Portugal.
- **Opening hours:** Midday to midnight.
- **Peak days:** Thursday (popular weekly trivia night), Friday, Saturday and Sunday.
- **Revenue:** Under EUR 500k per year.
- **Customers:** Numbers vary by season. In the busy summer months (May to September) the bar serves about 350-400 customers per week.
- **Payments:** Most payments are taken by card.

## 3. People and Roles

The bar is owned by a Portuguese local. The team includes a bar manager, deputy manager, kitchen manager, floor/waiting staff and chef helpers.

- **Owner:** Manages IT, the router and the CCTV system.
- **Owner and bar manager:** Manage the POS and booking platforms.
- **Shared devices:** One shared work phone and tablet.
- **Communication:** All staff use their personal phones and a shared WhatsApp group chat.
- **Turnover:** Core staff turnover is low (long-term contracts). Part-time summer and event staff regularly start and finish.

## 4. Asset Inventory

| Asset | Description | Data held | Criticality |
|---|---|---|---|
| POS system | Takes orders and card payments | Sales data, payment-related data, staff logins | High |
| Public guest Wi-Fi | Customer internet access | Device identifiers, traffic | Medium |
| Private Wi-Fi | Staff devices, POS, CCTV, printer and speakers | Internal traffic | High |
| Calendly | Event and reservation platform | Names, emails, phone numbers | Medium |
| The Fork | Food reservation platform | Names, contact details, booking history | Medium |
| CCTV | 4 cameras and recorder box | Video of staff and customers | Medium-High |
| Shared work phone | Access to shared WhatsApp chats | Supplier information, login credentials | High |
| Staff and owner accounts | Email, booking and POS admin | Credentials | High |

## 5. Data and Legal Context

**Data held:** Customer names and contact details (phone, email); staff records (contracts, contact details, bank details, identity documents); CCTV footage; supplier information (invoicing details, VAT numbers).

**Obligations:** The bar is subject to GDPR and local CCTV regulations. Card security (PCI DSS) is assumed to be handled by the payment providers.

**Third parties:** POS vendor; two payment providers (a national bank and an online-only bank); booking platforms The Fork and Calendly; internet provider; external accountancy firm.

## 6. Network Overview

**Systems:** Router, guest and staff Wi-Fi, POS computer terminal, 2 handheld POS payment devices, 4 CCTV cameras with recorder unit, and 2 Sonos speakers. The POS and booking systems are cloud hosted.

**Current security measures:**

| System | Current control |
|---|---|
| Router | Login required using the owner's credentials for the network provider |
| Guest Wi-Fi | Open; accessible to anyone with a device |
| Staff Wi-Fi | Accessible with a private password |
| POS computer | Locked with a private password; once logged in, anyone can use it |
| CCTV (app) | Accessed only by the owner with his own credentials |
| CCTV recorder | Can be accessed by anyone with a USB drive |
| Sonos speakers | Controlled by an app on the password-protected shared work phone |

## 7. Scope and Assumptions

- **In scope:** The systems listed above.
- **Out of scope:** Supplier premises, the landlord's building systems and staff personal devices.
- **Assumptions:** No formal security policy exists because no incidents have occurred. PCI DSS is handled by the payment providers.
- **Fictional status:** The company is fictional, based on typical small hospitality businesses.
