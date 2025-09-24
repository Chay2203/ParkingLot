# Parking Lot Management System

A comprehensive Java-based parking lot management system that demonstrates object-oriented design principles, design patterns, and clean architecture. This system efficiently manages vehicle parking with support for multiple vehicle types, electric charging stations, and flexible pricing strategies.

## Overview

This parking lot system provides a robust solution for managing vehicle parking operations with features including intelligent spot allocation, multi-gate entry/exit systems, electric vehicle charging support, and flexible pricing models. The system is designed with extensibility in mind, making it easy to add new vehicle types, pricing strategies, and allocation algorithms.

## Features

### Core Functionality
- **Intelligent Spot Allocation**: Distance-based parking spot assignment for optimal space utilization
- **Multi-Vehicle Support**: Handles cars, bikes, electric vehicles, and trucks with appropriate spot sizing
- **Electric Vehicle Integration**: Dedicated charging stations with additional fee structures
- **Multi-Gate System**: Separate entry and exit gates with location-based optimization
- **Flexible Pricing**: Time-based pricing with charging station fees
- **Real-time Status Tracking**: Live monitoring of parking lot occupancy and availability

### Advanced Capabilities
- **Dynamic Spot Assignment**: Larger vehicles can utilize bigger spots when smaller ones are unavailable
- **Distance Optimization**: Spots are allocated based on proximity to entry gates
- **Comprehensive Ticket System**: Detailed tracking of vehicle entry, exit, and charging usage
- **Extensible Architecture**: Easy integration of new vehicle types and pricing models

## Project Structure

```
ParkingLot/
├── enums/                    # Enumeration definitions
│   ├── VehicleType.java      # Vehicle type classifications
│   ├── SpotType.java         # Parking spot size categories
│   └── SpotStatus.java       # Spot availability states
├── vehicles/                 # Vehicle class hierarchy
│   ├── Vehicle.java          # Abstract base vehicle class
│   ├── Car.java              # Standard car implementation
│   ├── Bike.java             # Motorcycle implementation
│   ├── ElectricCar.java      # Electric car with charging needs
│   └── ElectricBike.java     # Electric motorcycle implementation
├── models/                   # Core data models
│   ├── ParkingSpot.java      # Individual parking spot representation
│   ├── Ticket.java           # Parking transaction record
│   └── Gate.java             # Entry/exit gate management
├── strategies/               # Strategy pattern implementations
│   ├── SlotAllocationStrategy.java      # Interface for allocation algorithms
│   ├── PricingStrategy.java             # Interface for pricing models
│   ├── NearestSlotAllocationStrategy.java  # Distance-based allocation
│   └── StandardPricingStrategy.java     # Time-based pricing implementation
├── ParkingLot.java           # Main system controller
├── Demo.java                 # System demonstration and testing
└── README.md                 # Project documentation
```

## System Architecture

### Class Hierarchy

The system follows a well-structured object-oriented design with clear separation of concerns:

#### Core Management
- **ParkingLot**: Central controller managing all parking operations
- **Gate**: Entry and exit point management
- **Ticket**: Transaction and billing record system

#### Vehicle System
- **Vehicle**: Abstract base class defining common vehicle properties
- **Car/Bike**: Standard vehicle implementations
- **ElectricCar/ElectricBike**: Electric vehicles with charging requirements

#### Parking Infrastructure
- **ParkingSpot**: Individual parking space with type, status, and charging capabilities
- **SpotType**: Size categories (BIKE, COMPACT, REGULAR, LARGE)
- **SpotStatus**: Availability states (AVAILABLE, OCCUPIED, OUT_OF_SERVICE)

#### Strategy Implementations
- **SlotAllocationStrategy**: Pluggable algorithms for spot assignment
- **PricingStrategy**: Flexible pricing model implementations

## UML Class Diagram

```
┌─────────────────┐
│   ParkingLot    │
├─────────────────┤
│ - name: String  │
│ - floors: int   │
│ - allSpots: List<ParkingSpot>│
│ - gates: List<Gate>│
│ - gateSpotLists: Map<Integer,List<ParkingSpot>>│
│ - activeTickets: Map<String,Ticket>│
│ - allocationStrategy: SlotAllocationStrategy│
│ - pricingStrategy: PricingStrategy│
├─────────────────┤
│ + addGate(Gate) │
│ + addSpot(ParkingSpot)│
│ + parkVehicle(Vehicle,int): Ticket│
│ + exitVehicle(String,int): double│
│ + getStatus(): String│
└─────────────────┘
         │
         │ uses
         ▼
┌─────────────────┐     ┌─────────────────┐
│SlotAllocation   │◄────┤ NearestSlot     │
│Strategy         │     │AllocationStrategy│
├─────────────────┤     ├─────────────────┤
│<<interface>>    │     │ + findSpot()    │
│+ findSpot()     │     └─────────────────┘
└─────────────────┘

┌─────────────────┐     ┌─────────────────┐
│PricingStrategy  │◄────┤ StandardPricing │
├─────────────────┤     │Strategy         │
│<<interface>>    │     ├─────────────────┤
│+ calculatePrice()│     │ + calculatePrice()│
└─────────────────┘     └─────────────────┘

┌─────────────────┐
│   ParkingSpot   │
├─────────────────┤
│ - id: String    │
│ - type: SpotType│
│ - status: SpotStatus│
│ - hasCharging: boolean│
│ - parkedVehicle: Vehicle│
│ - floor: int    │
│ - distanceFromGates: Map<Integer,Double>│
├─────────────────┤
│ + isAvailable() │
│ + canAccommodate()│
│ + getDistanceFromGate()│
└─────────────────┘

┌─────────────────┐           ┌─────────────────┐
│    Vehicle      │◄──────────┤      Car        │
├─────────────────┤           ├─────────────────┤
│ - licensePlate: String│     │ + needsCharging(): boolean│
│ - type: VehicleType│        └─────────────────┘
├─────────────────┤
│ + getLicensePlate()│        ┌─────────────────┐
│ + getType()     │◄──────────┤   ElectricCar   │
│ + needsCharging()│           ├─────────────────┤
└─────────────────┘           │ + needsCharging(): boolean│
         ▲                    └─────────────────┘
         │
         │                    ┌─────────────────┐
         └───────────────────►│      Bike       │
                              ├─────────────────┤
                              │ + needsCharging(): boolean│
                              └─────────────────┘
                              
                              ┌─────────────────┐
                              │  ElectricBike   │
                              ├─────────────────┤
                              │ + needsCharging(): boolean│
                              └─────────────────┘

┌─────────────────┐
│     Ticket      │
├─────────────────┤
│ - id: String    │
│ - vehicleLicensePlate: String│
│ - vehicleType: VehicleType│
│ - spotId: String│
│ - entryGateId: int│
│ - entryTime: LocalDateTime│
│ - exitTime: LocalDateTime│
│ - usedCharging: boolean│
├─────────────────┤
│ + getDurationInMinutes()│
└─────────────────┘

┌─────────────────┐
│      Gate       │
├─────────────────┤
│ - id: int       │
│ - location: String│
│ - isEntry: boolean│
│ - isExit: boolean│
├─────────────────┤
│ + getId(): int  │
│ + isEntry(): boolean│
│ + isExit(): boolean│
└─────────────────┘

ENUMS:
┌─────────────────┐
│   VehicleType   │
├─────────────────┤
│ BIKE            │
│ CAR             │
│ ELECTRIC_BIKE   │
│ ELECTRIC_CAR    │
│ TRUCK           │
└─────────────────┘

┌─────────────────┐
│    SpotType     │
├─────────────────┤
│ BIKE(1)         │
│ COMPACT(2)      │
│ REGULAR(3)      │
│ LARGE(4)        │
├─────────────────┤
│ + canAccommodate()│
└─────────────────┘

┌─────────────────┐
│   SpotStatus    │
├─────────────────┤
│ AVAILABLE       │
│ OCCUPIED        │
│ OUT_OF_SERVICE  │
└─────────────────┘
```

## Design Patterns

This system implements several key design patterns to ensure maintainability and extensibility:

### Strategy Pattern
- **SlotAllocationStrategy**: Enables different algorithms for parking spot assignment
- **PricingStrategy**: Allows flexible pricing models without modifying core logic

### Template Method Pattern
- **Vehicle Abstract Class**: Defines common vehicle behavior while allowing specific implementations

### Factory Pattern (Extensible)
- Ready for vehicle creation through factory methods
- Supports easy addition of new vehicle types

## SOLID Principles Implementation

The system adheres to all five SOLID principles:

### Single Responsibility Principle
Each class has a single, well-defined purpose:
- `ParkingLot` manages overall operations
- `ParkingSpot` represents individual spaces
- `Ticket` handles transaction records
- `Gate` manages entry/exit points

### Open/Closed Principle
The system is open for extension but closed for modification:
- New vehicle types can be added without changing existing code
- New pricing strategies can be implemented through the strategy pattern
- Additional allocation algorithms can be plugged in seamlessly

### Liskov Substitution Principle
All vehicle subclasses are fully interchangeable with their base class:
- Any `Vehicle` implementation can be used wherever the base class is expected
- Polymorphic behavior is maintained across all vehicle types

### Interface Segregation Principle
Interfaces are focused and minimal:
- `SlotAllocationStrategy` contains only allocation-related methods
- `PricingStrategy` handles only pricing calculations
- No client is forced to depend on unused methods

### Dependency Inversion Principle
High-level modules depend on abstractions:
- `ParkingLot` depends on strategy interfaces, not concrete implementations
- Easy to swap different strategies without code changes

## Key Features Deep Dive

### Distance-Based Allocation
The system optimizes parking by assigning spots closest to entry gates, reducing walking distance for customers and improving overall efficiency.

### Electric Vehicle Support
Dedicated charging infrastructure with:
- Specialized charging spots for electric vehicles
- Additional fees for charging services
- Automatic detection of charging requirements

### Multi-Gate System
Comprehensive gate management supporting:
- Separate entry and exit gates
- Location-based optimization
- Gate-specific distance calculations

### Flexible Slot Assignment
Intelligent space utilization:
- Larger vehicles can use bigger spots when smaller ones are unavailable
- Prevents unnecessary space waste
- Maintains efficient parking lot capacity

### Time-Based Pricing
Dynamic pricing model featuring:
- Hourly rate calculations
- Additional charges for charging station usage
- Extensible pricing strategies

## Getting Started

### Prerequisites
- Java 8 or higher
- Maven or Gradle (for dependency management)

### Running the Demo
Execute the `Demo.java` class to see the system in action with various vehicle types and parking scenarios.

### Extending the System
1. **Adding New Vehicle Types**: Extend the `Vehicle` class and add corresponding enum values
2. **Implementing New Pricing**: Create a new class implementing `PricingStrategy`
3. **Custom Allocation**: Implement `SlotAllocationStrategy` for different allocation algorithms

## Future Enhancements

Potential areas for system expansion:
- **Reservation System**: Pre-booking parking spots
- **Payment Integration**: Multiple payment methods and processing
- **Analytics Dashboard**: Usage statistics and optimization insights
- **Mobile Application**: Customer-facing mobile interface
- **IoT Integration**: Real-time sensor data for spot availability
- **Machine Learning**: Predictive allocation and pricing optimization
