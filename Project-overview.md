An application to manage users, families, and hours for a babysitting co-op.

# Apps
As a Django project, we ought to split this into reasonable apps
* Family
  * Contains Adults, Children, Families and Households
* Babysitting
  * Contains Babysits, GroupSits, and BabysitTimeBlocks

# Modals and associations
* Adult (proxy of User)
  * Primary authenticate-able unit
  * Contains fields related to website access and preferences, as well as personal, individual-level information
  * Associations:
    * Has many Babysits
    * Belongs to a Family
* Family
  * Owns hours
  * Associations:
    * Has many Users
    * Has many Children
    * Has many Households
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
    * Has one User
    * Has one Child
    * Has many BabysitTimeBlocks
    * May belong to a GroupSit
* GroupSit
  * Represents a group of related Babysits in which one or more Users babysat one or more Children
  * Aggregates Babysit hours calculations
  * Associations:
    * Has many Babysits
* BabysitTimeBlock (name subject to change)
  * Represents a block of time during a Babysit that is subject to hours calculation rules
  * Handles hours calculations for the time it represents
  * Associations:
    * Has one Babysit