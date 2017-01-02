#Tables Relationships

+ **Baptem** 
    + manyToOne with **User** (baptised, a member can buy many baptems)
    + manyToOne with **Price** (price, a price affect all baptems)
    + manyToOne with **ServiceOpening** ()
    + manyToOne with **ServiceOpeningException**
     
+ **Restaurant**
    + manyToOne with **User** (owner of the restaurant, a member can have many restaurants)