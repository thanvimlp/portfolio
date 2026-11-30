# Sports Booking Platform

A business analysis case study for a proposed multi-vendor app that brings football and badminton facility discovery, booking, and payment into one customer journey. The proposed launch covers supported locations in Kerala, with customer apps for Android and iOS and a vendor application for facility owners.

## Business problem

Customers may need to contact several venues to confirm prices and availability, especially when booking in another locality. Facility owners need a reliable way to update their listings and see whether the platform generates paid bookings. The project documents the booking process and the rules needed to avoid overlapping reservations and ambiguous payment outcomes.

## Proposed booking journey

1. Use the customer’s current location with permission, or let them choose a supported district and locality.
2. Filter facilities by sport and location. Compare amenities, reviews, prices, and available playing formats.
3. Choose a date, start time, and one or more consecutive whole hours. Check that the same court or pitch is free for the full period.
4. Hold the court or pitch during checkout, accept UPI or card, and confirm the booking after payment is verified and the playing time is secured.

Facility owners would use the vendor application to maintain listing details, photos, amenities, and prices. Monthly confirmed booking counts and values by vendor would help the business measure participation and booking activity.

## Deliverables

| Artifact | What it covers |
| --- | --- |
| [Business Requirements Document (BRD)](Sports-Booking-Platform-BRD.pdf) | Business objectives, release scope, current and future processes, business rules, risks, and traceability for 13 business requirements. |
| [Functional Requirements Document (FRD)](Sports-Booking-Platform-FRD.pdf) | 13 functional requirements with user stories, acceptance criteria, alternate flows, and links to the corresponding business requirements. It also covers non-functional requirements and sign-off. |

## Process diagrams

The diagrams reproduce the flows included in the BRD. The current-state flow illustrates direct facility booking. The proposed flow spans two parts, linked by the **A — Facility selected** connector.

- [Current process — Direct facility booking](diagrams/current-booking-process.png)
- [Future state A — Location and facility selection](diagrams/future-booking-location-and-facility.png)
- [Future state B — Booking, payment, and confirmation](diagrams/future-booking-payment-and-confirmation.png)

## Proposed success measures

| Measure | Target |
| --- | --- |
| Paid booking volume | 100 confirmed paid bookings per month across vendors |
| Checkout conversion | At least 60% of customers who start checkout complete a paid booking |
| Booking effort | Median of 2 minutes or less and 6 taps or fewer from facility selection to payment initiation |
| Booking reliability | Zero overlapping confirmed bookings for the same court or pitch |

These are requirements and targets for the proposed platform. The PDFs document a student case study at the requirements stage.
