#Tables Relationships

+ **Baptism** 
    + manyToMany with **User** (user, a member can be a part of many baptisms)
    + manyToOne with **Service** (service time, a service can have multiple baptisms)
    + manyToOne with **Restaurant** (restaurant, a restaurant can have multiple baptisms)
     
+ **Restaurant**
    + manyToOne with **User** (owner of the restaurant, a member can have many restaurants)
    + oneToMany with **Media** (pictures of a restaurant, many pictures can be uploaded by a restaurant)
    + oneToMany with **ServiceOpening** (time slot, many service openings can be created by a single restaurant)
    + oneToMany with **ServiceOpeningException** (time slot exception, many service opening exceptions can be created by a single restaurant)
    + oneToMany with **Baptism** (baptism, many baptisms can happen in the same restaurant)
    
+ **User**
    + manyToMany with **Baptism** (baptism, a baptism can have 1..n user)
    + oneToMany with **Payment** (payment, many payments can be done by a single user)
    + oneToMany with **Restaurant** (restaurant, many restaurants can be owned by a single user)
    + oneToMany with **Media** (picture of a user, a user can have only one picture)

+ **ServiceOpening** 
    + manyToOne with **Restaurant** (restaurant, a restaurant can have multiple service openings)
    + manyToOne with **Service** (service time, a service can have multiple service openings)
    
+ **ServiceOpeningException**
    + manyToOne with **Restaurant** (restaurant, a restaurant can have multiple service opening exceptions)
    + manyToOne with **Service** (service time, a service can have multiple service opening exceptions)
    
+ **Service**
    + oneToMany with **Baptism** (baptism, multiple baptisms can have the same service)
    + oneToMany with **ServiceOpening** (baptism, multiple service openings can have the same service)
    + oneToMany with **ServiceOpeningException** (baptism, multiple service opening exceptions can have the same service)
    
+ **Payment**
    + manyToOne with **User** (user, a user can pay multiple times, for different products)
    + oneToOne with **BaptismHasUser** (baptism and user, baptismHasUser has a payment attached)
    + oneToOne with **Transaction** (transaction-socgenactif, a transaction can have only one payment)

+ **Price**
    + manyToOne with **Product** (product, a product can have different prices)
    
+ **Product**
    + oneToMany with **Price** (price, many prices can be affected to the same product)
    
+ **Media**
    + manyToOne with **User** (user, a user can have many pictures)
    + manyToOne with **Restaurant** (restaurant, a restaurant can have many pictures)
    + manyToMany with **BlogPost** (post, many posts can have many pictures)
    
+ **BlogCategory**
    + oneToMany with **BlogPost** (post, many post can belong to a same category)
    
+ **BlogPost**
    + manyToOne with **BlogCategory** (category, a category can have many posts)
    + manyToMany with **BlogTag** (tag, many tags can have many posts)
    + manyToMany with **Media** (media, many pictures can have many posts)
    
+ **BlogTag**
    + manyToMany with **BlogPost** (post, many posts can have many tags)