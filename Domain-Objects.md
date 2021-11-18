# Domain Objects
This is the current design of the domain objects.

### Apartment Ads

* [ApartmentAd](https://github.com/viktor111/ApartmentRentingSystem/blob/master/src/ApartmentRentingSystem.Domain/Models/ApartmentAds/ApartmentAd.cs) - Entity, AggregateRoot
* [Options](https://github.com/viktor111/ApartmentRentingSystem/blob/master/src/ApartmentRentingSystem.Domain/Models/ApartmentAds/Options.cs) - ValueObject
* [Rooms](https://github.com/viktor111/ApartmentRentingSystem/blob/master/src/ApartmentRentingSystem.Domain/Models/ApartmentAds/Rooms.cs) - ValueObject
* [Address](https://github.com/viktor111/ApartmentRentingSystem/blob/master/src/ApartmentRentingSystem.Domain/Models/ApartmentAds/Address.cs) - ValueObject

### Landlords

* [Landlord](https://github.com/viktor111/ApartmentRentingSystem/blob/master/src/ApartmentRentingSystem.Domain/Models/Landlords/Landlord.cs)  - Entity, AggregateRoot
* [PhoneNumber](https://github.com/viktor111/ApartmentRentingSystem/blob/master/src/ApartmentRentingSystem.Domain/Models/Landlords/PhoneNumber.cs) - ValueObject