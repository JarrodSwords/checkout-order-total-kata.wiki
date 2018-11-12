# checkout-order-total-kata wiki
The following is a brief summary of the components of this programming exercise solution.

## Workflow
I chose to use Gitflow for this application.

## Architecture
The checkout order total application is an [Onion Architecture](https://jeffreypalermo.com/2008/07/the-onion-architecture-part-1/) implementation.  Purposefully structured to direct dependencies, all multi-layer coupling is directed from outer to inner layers.  The layers are as follows, from innermost to outermost:

1. Domain
2. ApplicationServices
3. ApplicationServiceImplementations
4. Infrastructure.InMemory, Test, WebApi

I chose to name the projects more verbosely than normal to illustrate a project's contents more clearly to anyone who hasn't utilized this architecture before.

## Domain Notes
The domain contains the core models, relationships, and application business logic.

#### Additional Requirements

I made a few requirements decisions/assumptions outside of what was indicated in [the prompt](https://github.com/PillarTechnology/kata-checkout-order-total).  I would ordinarily consult with team members and/or the client to iron out these issues, but I decided to just make decisions due to the nature of the exercise being a kata.

* No price history for products
* Scanning/entering items during checkout are indistinguishable
* A product shall be sold in only one manner
    * i.e. by `Unit` or by `Weight` but not both
* A product cannot exceed one concurrent special
* Scanned item price priority *always* goes to the best deal for the customer
    * i.e. specials can yield to both markdowns and retail price
* Specials variables (as defined in the prompt) boundaries are as follows:
    * N > 0
    * M > 0
    * 100 >= X > 0
* No markdown/special date validation beyond requiring `StartTime` to be less than `EndTime`, but I worked with a consistent Sunday 00:00 - Saturday 11:59:59 format
* Only the special type designated by the prompt (buy N get M of equal or lesser value at X% off) can be applied to weighted items
* The other two special types are exclusive to "eaches" items
* There shall be only one point of sale
* No additional order functionality shall be supported
    * e.g. create/cancel/complete order
* Only one order (orderId: 0) will be operational for now

#### Models
Since the models/relationships are so simple, there is virtually no commenting.  I believe the code to be fairly self-documenting, but the following might clear some things up with the terminology:

* `Product` - metadata about a good available for sale; a product instance is not *the* good available for sale; the aggregate root of product configuration
* `Order` - the aggregate root of the point of sale
* `ScannedItem` & subclasses - created when a product UID (the product name) is scanned at the point of sale
* `Invoice` - an immutable object created each time an item is scanned or removed; is the record of line items for products, markdowns, and specials as well as the pre-tax total
* `LineItem` & subclasses - a unit of purchase on the invoice; one is always created per scanned item, but items corresponding to products with markdowns or specials may have more than one associated line item

## Application Services Notes
The application service project contains service contracts and their input/output types.  Application services contain coordinating logic and ideally no business logic.

## Application Service Implementations Notes
A basic set of implementations for the application service contracts.

## WebApi Notes
An extremely simple map of the application service contracts to a WebAPI project.  Contains DI configuration and defines two controllers:  `OrderController` and `ProductController`.

## Infrastructure Notes
A basic in-memory storage implementation.  Since there is only in-memory storage, the persistence model is extremely thin.  Orders and Products are the only stored entities and their access is appropriately primitive.  Were this not a kata, there would be several more stored entity types which would likely necessitate the unit of work pattern.

## Test Notes
Frankly, my first significant-scale testing project.  Contains a fair mix of unit and integration tests (heavier on unit tests inside the domain and integration tests outside).

I tried to test the contracts (e.g. `ICheckoutServiceTest`) where implementation-specific details wouldn't matter.  This way, any new implementations won't require recreating those tests.  Implementation-specific tests (e.g. a lot of validation tests) can be found under the implementation (e.g. `CheckoutServiceTest`).