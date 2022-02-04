**Functional Requirements** may involve calculations, technical details, data manipulation and processing, and other specific functionality that define what a system is supposed to accomplish. 

This should be contrasted with **non-functional requirements**, which specify overall characteristics such as cost and reliability. Functional requirements drive the application architecture of a system, while non-functional requirements drive the technical architecture of a system. [^1]

[^1]: https://en.wikipedia.org/wiki/Functional_requirement

## List of Functional Requirements

**----All requirements are pending review----most information comes from previous term's requirements document----**

### Primary functions of this app
* Allow users to create and edit their account with Brown Hope (this info is already stored in AirTable)
* Allow users to apply for aid
* Allow users to donate money, items, or services
* Track donations from both giver and receiver perspectives
* Allow BRF organization to view user profiles and update the status of aid

These requirements are further detailed below.

### Profiles
* Create a profile using email and password
* Edit information stored in your profile
* Metadata should be attached to profile updates for accuracy estimations

### Aid Applications
An application will include:
* Full name
* Phone number or other delivery/interview contact information
* Physical address
* Confirm email address
* Notes regarding delivery

An application for a specific resource may require more information. Applications for the following types of aid should be available:
* Funding
* Mutual aid items
* Services
* Food box deliveries

### Donations
* Users should be able to notify BRF that they have an item to donate

### Aid Tracking
Track the status of requested aid including (stretch goals _italicized_):
* Application received
* _Interview scheduled_
* _Intake processing_
* Application granted or denied
* _Delivery scheduled_
* _In delivery_
* Aid delivered

### BRF Volunteers
Volunteers should be able to view user profiles and update the status of aid.