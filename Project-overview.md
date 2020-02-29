An application to manage users, families, and hours for a babysitting co-op.

# Modals and associations
* Adult (proxy of User)
  * Primary authenticate-able unit
  * Contains fields related to website access and preferences, as well as personal, individual-level information
  * Associations:
    * Has many Babysits (through AdultBabysit)
    * Belongs to a Family
* Family
  * Owns hours
  * Associations:
    * Has many Users
    * Has many Children
    * Has many Households
    * Has many Babysits
* Household
  * Representation of a location where a babysit may occur
  * Contains fields related to the household environment
  * Associations:
    * Belongs to a Family
* Child
  * Represents a sit-able child
  * Contains fields related to the child's individual needs, preferences, and traits
  * Associations:
    * Belongs to a Family
    * Has many Babysits
* Babysit
  * Represents a single User to Child babysit
  * Aggregates BabysitTimeBlock hours calculations
  * Associations:
    * Has many Users (through AdultBabysit)
    * Has one Child
    * Has many BabysitTimeBlocks
    * May belong to a GroupSit
* AdultBabysit
    * Junction table joining Adults to their Babysits and vice versa
* GroupSit
  * Represents a group of related Babysits in which one or more Users babysat one or more Children
  * Aggregates Babysit hours calculations
  * Associations:
    * Has many Babysits
* BabysitTimeBlock (name subject to change)
  * Represents a block of time during a Babysit that is subject to hours calculation rules
  * Handles hours calculations for the time it represents
     * Hours can be overridden by input value
  * Associations:
    * Has one Babysit