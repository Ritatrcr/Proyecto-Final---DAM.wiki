Welcome to the Proyecto-Final-DAM wiki!

# Success Criteria

A standard or condition that indicates when a part of the project has met the established objectives.

### Objective: Ensure smooth trip creation, booking, and notifications.
- **Success Criterion**: 
  - 95% of trips should be booked with at least 2 hours of advance notice.
  - Notifications about status changes (acceptance, cancellation, trip start, and end) must be sent within 5 seconds of triggering.

---

# User Stories

What a user needs or wants to achieve with the software, expressed from their perspective.

## 1. Passenger User Stories:
- **Booking a Trip**:  
  *As a passenger, I want to book a trip to or from the university, so I can get transportation.*  
  I need the ability to filter trips by the sector of departure and arrival.
  
- **Receiving Notifications**:  
  *As a passenger, I want to receive timely notifications about the status of my trip (accepted, trip started, trip ended, canceled), so I know what to expect.*
  
- **Tracking the Driver**:  
  *As a passenger, I want to track the driver’s location in real-time, so I know when they’ll arrive.*
  
- **Rating the Driver**:  
  *As a passenger, I want to rate my driver at the end of the trip, so I can provide feedback about my experience.*

## 2. Driver User Stories:
- **Creating a Trip**:  
  *As a driver, I want to create trips in advance, so passengers can book them and I can manage my time.*
  
- **Receiving Trip Requests**:  
  *As a driver, I want to receive requests from passengers and have the option to accept or reject them based on my availability.*
  
- **Notifying Passengers**:  
  *As a driver, I want to notify passengers when I arrive at their pickup location, and if they don’t show up within 5 minutes, I can cancel the trip.*
  
- **Route Management**:  
  *As a driver, I want the app to generate a route with all stops for passengers, so I know the exact points where I need to stop and pick them up.*

---

# Requirements

Detailed specifications of what the software must do to meet the project’s goals.

## Functional Requirements:
1. **User Authentication**:  
   The app must allow users (passengers and drivers) to log in securely, with the option to select their university.

2. **Trip Management**:  
   Drivers should be able to create trips at least 2 hours before the scheduled departure. Passengers should be able to filter and book trips based on their selected sector.

3. **Notifications**:  
   Real-time notifications should be sent to both passengers and drivers when a trip is accepted, canceled, or started. Additionally, updates on the driver's location should be pushed to passengers.

4. **QR Code Verification**:  
   Drivers must verify passengers using QR codes at the time of pick-up to ensure they match the booking.

5. **Rating System**:  
   Passengers should be able to rate their drivers after completing the trip, influencing driver reputation.

## Non-Functional Requirements:
1. **Security**:  
   Sensitive user data, such as payment details and trip data, must be securely stored and transmitted (using encryption).

2. **Performance**:  
   The app must handle up to 10,000 users simultaneously without degradation in performance, especially during peak times (beginning and end of academic days).

3. **Cross-Platform**:  
   The app must run smoothly on both iOS and Android platforms.

4. **Scalability**:  
   The app should scale to support growth, including adding new universities and more users as the service expands.

---

# Risks

Possible events or conditions that could negatively affect the success of the project.

1. **Data Vulnerability**:  
   Users’ personal information (names, locations, payment methods) might be at risk if not properly encrypted or if there are security flaws.  
   **Mitigation**: Use best practices for encryption and ensure compliance with privacy regulations (GDPR, etc.).

2. **Driver Availability**:  
   The supply of available drivers during peak hours might be insufficient to meet demand, leading to delays or cancellations.  
   **Mitigation**: Provide incentives for drivers to be available during high-demand hours (e.g., early morning, late evening), and encourage surge pricing to balance demand and supply.

3. **Malicious Agents**:  
   Users may attempt to impersonate other passengers or drivers, compromising the system’s integrity.  
   **Mitigation**: Use QR code verification, GPS tracking, and manual verification processes to ensure legitimacy.

---

# Constraints

Limitations or conditions that must be met and that may influence the system’s development and design.

1. **Time Constraints**:  
   The app needs to be ready for deployment by the start of the academic semester, meaning it must be developed within the next 4 months.

2. **Budget**:  
   The project has a limited budget, so development must be prioritized to focus on core features (booking system, notifications, and QR verification).

3. **Technology**:  
   The app must integrate with existing university databases to verify student and staff information, which might require additional development time for API connections.
