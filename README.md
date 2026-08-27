# Java-OOP-LibrarySystem
# 📚 Library Management System (Java OOP Implementation)

A comprehensive Object-Oriented Programming (OOP) demonstration system written in Java. This project showcases core software engineering concepts including Encapsulation, Inheritance, Polymorphism, Method Overloading & Overriding, Abstract Classes, Interfaces, and Static State Tracking.

---

## 🌟 Key Features & OOP Concepts

- **Encapsulation & Validation:** 
  - All attributes in `Member` are `private`.
  - Input validation is applied (e.g., `booksBorrowed` is constrained between 0 and 10).
  
- **Immutability & Final Keywords:** 
  - `membershipId` and `libraryName` are marked as `final`, ensuring they cannot be modified after object creation.

- **Inheritance & Polymorphism:**
  - `PremiumMember` extends `Member` to add custom attributes (`membershipLevel`).
  - Polymorphism demonstrated using base class (`Member`) references to execute subclass implementations dynamically.

- **Method Overloading & Overriding:**
  - **Overloading:** `calculateFine()` (default) and `calculateFine(int days)` (custom overdue calculation).
  - **Overriding:** Subclass `PremiumMember` overrides `displayDetails()` to include membership tier details.

- **Abstraction & Interfaces:**
  - `LibraryService` abstract class implemented by `FineService`.
  - `Reportable` interface implemented by `PremiumMember` to facilitate system report generation and printing.

- **Static State Tracking:**
  - Tracks total created members across all object instances via `totalMembers` static field.

---

## 📁 Project Structure

```text
.
├── Main.java             # Entry point / Execution demonstration
├── Member.java           # Main encapsulated base class
├── PremiumMember.java    # Subclass implementing Reportable interface
├── LibraryService.java   # Abstract service class
├── FineService.java      # Concrete class extending LibraryService
└── Reportable.java       # Interface for report processing
