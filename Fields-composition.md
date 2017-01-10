#Tables Fields Composition

1. **User** (extends FOSUserBundle, so all of the typical fields like 
email, password, etc... are already created (**be careful : username 
field needs to be an email**))
    + **facebook_api_fields**
    + **google_api_fields** (we need to see how the google api works to define those fields)
    + **firstName**
    + **lastName**
    + **slug**
    + **birthDate**
    + **biography**
    + **signatureDish**
    + **rating** (it's for the gamification)
    + **phone**
    + **level** (it's for the gamification)
    + **participation**
    + **profession**
    
2. **Baptism**
    + **status** 
        - _pending_ : waiting for payment confirmation 
        - _open_ : people can still invite themselves as guest 
        - _closed_ : people can't register as guest, because Day-2 limit has been reached)
    + **date**
    + **places** (how many places are left, defined by the restaurant owner in his service openings)
    
4. **Price** 
    + **value**
    
5. **Product**
    + **name**
    
5. **City**
    + **name**
    + **postalCode**
    
6. **Restaurant**
    + **name**
    + **description**
    + **openingDate** (when the restaurant opened)
    + **address** (only street address, since there is a City Entity)
    + **status** (must be validated by FoodAndYou before being "valid")
    + **webUrl**
    + **tripAdvisorUrl**
    + **facebookUrl**
    + **phone**
    + **phone2** (nullable)
    + **email**
    + **slug**
    + **postalCode**
    + **city**

7. **Service**
    + **name**

8. **FoodType**
    + **name**
    
9. **ServiceOpening**
    + **monday**
    + **tuesday**
    + **wednesday**
    + **thursday**
    + **friday**
    + **saturday**
    + **sunday**
    
10. **ServiceOpeningException**
    + **date**
    + **status** (boolean to state if it's an exceptionnal opening or closing)

11. **Media**
    + **name**
    + **createdAt**
    + **lastUpdatedAt**
    + **context**
    + **type**
    
12. **Payment**
    + **firstName**
    + **lastName**
    + **productName**
    + **status**
    + **confirmationSent**
    
13. **Transaction** (SocgenActif table, need to follow documentation)

14. **BlogCategory**
    + **name**
    + **slug**
    
15. **BlogPost**
    + **title**
    + **description**
    + **keywords**
    + **content**
    + **views**
    + **visibility**
    + **createdAt**
    + **lastUpdatedAt**

16. **BlogTag**
    + **title**
    + **slug**
    
17. **BaptismHasUser** (transition table for manyToMany relationship between Baptism and User)
    + **userId**
    + **baptismId**
    + **role** 