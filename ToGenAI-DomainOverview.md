# Instadrive Domain Models

## Table of Contents
- [Booking Domain Model](#booking-domain-model)
- [Car Domain Model](#car-domain-model)
- [Car Pickup Domain Model](#car-pickup-domain-model)
- [Problem Handling Domain Model](#problem-handling-domain-model)
- [Feedback Domain Model](#feedback-domain-model)
- [Customer Domain Model](#customer-domain-model)
- [Car Types Domain Model](#car-types-domain-model)
- [Location Domain Model](#location-domain-model)

## Booking Domain Model

- **Entities**: 
  - Booking
  - Customer
  - Car
  - Add-ons

- **Value Objects**: 
  - Booking Period
  - Price Details
  - Location Details

- **Events**: 
  - Booking Created
  - Booking Canceled
  - Price Calculated
  - Payment Completed
  - Booking Modified

- **Commands**: 
  - Create Booking
  - Cancel Booking
  - Modify Booking
  - Calculate Price
  - Complete Payment

- **Policies**: 
  - Availability Check
  - Price Calculation
  - Booking Confirmation
  - Payment Validation

- **Bounded Contexts**: 
  - BookingService
  - PriceService
  - AvailabilityService


## Car Domain Model

- **Entities**: 
  - Car
  - Car Features

- **Value Objects**: 
  - License Plate
  - Vehicle Identification Number (VIN)
  - Maintenance History

- **Events**: 
  - Car Added
  - Car Removed
  - Car Features Updated
  - Car Assigned to Location
  - Car Moved to Another Location

- **Commands**: 
  - Add Car
  - Remove Car
  - Update Car Features
  - Assign Car to Location
  - Move Car to Another Location

- **Bounded Contexts**: 
  - CarService
  - FleetManagementService


## Car Pickup Domain Model

- **Entities**: 
  - Car
  - Pickup Location
  - Customer

- **Relationships**:
  - A **Car** is assigned to a specific **Pickup Location**. 

- **Events**: 
  - Notification Sent
  - Car Picked Up
  - Damage Reported

- **Commands**: 
  - Notify Customer
  - Confirm Car Pickup
  - Report Damage

- **Bounded Contexts**: 
  - PickupService
  - CarStatusService


## Problem Handling Domain Model

- **Entities**: 
  - Problem Report
  - Replacement Car
  - Customer

- **Events**: 
  - Problem Reported
  - Replacement Car Assigned
  - Compensation Paid

- **Bounded Contexts**: 
  - ProblemService
  - ReplacementService


## Feedback Domain Model

- **Entities**: 
  - Feedback
  - Customer

- **Events**: 
  - Feedback Given
  - Feedback Analyzed

- **Bounded Contexts**: 
  - FeedbackService
  - AnalyticsService


## Customer Domain Model

- **Entities**: 
  - Customer
  - Customer Preferences
  - Customer Profile

- **Value Objects**: 
  - Contact Information
  - Payment Details

- **Events**: 
  - Customer Registered
  - Customer Updated
  - Customer Deleted

- **Commands**: 
  - Register Customer
  - Update Customer
  - Delete Customer

- **Policies**: 
  - Verify Customer Identity
  - Payment Validation

- **Bounded Contexts**: 
  - CustomerService
  - IdentityVerificationService


## Car Types Domain Model

- **Entities**: 
  - Car Type
  - Car Features

- **Value Objects**: 
  - Fuel Type
  - Transmission Type
  - Capacity

- **Events**: 
  - Car Type Added
  - Car Type Updated
  - Car Type Removed

- **Commands**: 
  - Add Car Type
  - Update Car Type
  - Remove Car Type

- **Bounded Contexts**: 
  - CarTypeService
  - FleetManagementService


## Location Domain Model

- **Entities**: 
  - Location
  - Pickup Location
  - Drop-off Location

- **Value Objects**: 
  - Address
  - Geo Coordinates

- **Relationships**:
  - A **Pickup Location** can have multiple **Cars** assigned to it.

- **Events**: 
  - Location Added
  - Location Updated
  - Location Removed

- **Commands**: 
  - Add Location
  - Update Location
  - Remove Location

- **Bounded Contexts**: 
  - LocationService
  - MappingService


---

Each bounded context focuses on a specific business area, minimizing dependencies. Events should be analyzed to facilitate efficient microservice interactions.


