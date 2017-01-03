#Tables Fields Composition

1. **User** (extends FOSUserBundle, so all of the typical fields like 
email, password, etc... are already created (**be careful : username 
field needs to be an email**))
    + **facebookId**
    + **facebookAccessToken**
    + **google** (we need to see how the google api works to define those fields)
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
    
2. **Baptem**
    + **status** (purpose : to know if guests can still register themselves to a restaurant (Day-2 limit))
    + **date**
    + **places** (how many places are left, defined by the restaurant owner in his service openings)

3. **BaptemHasBaptised** (transition table many-to-many User-Baptem, renamed to be more meaningful)
    + **userId**
    + **baptemId**

3. **BaptemHasGuest** (transition table many-to-many User-Baptem, renamed to be more meaningful)
    + **userId**
    + **baptemId**
    
4. **Price** 
    + **value**
    
5. **City**
    + **name**
    + **postalCode**
    
6. **Restaurant**
    + **name**
    + **description**
    + **openingDate** (when the restaurant opened)
    + **adress** (only street adress, since there is a City Entity)
    + **status** (must be validated by FoodAndYou before being "valid")
    + **webUrl**
    + **tripAdvisorUrl**
    + **facebookUrl**
    + **phone**
    + **phone2** (nullable)
    + **email**
    + **slug**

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

11. **RestaurantGallery**
    + **pictureName**
    + **createdAt**
    + **lastUpdatedAt**

12. **UserGallery**
    + **pictureName**
    + **createdAt**
    + **lastUpdatedAt**
    
13. **Payment**
    + **status**
    + **confirmationSent**
    
14. **Transation** (SocgenActif table, need to follow instructions)

15. **BlogCategory**
    + **name**
    + **slug**
    
16. **BlogPost**
    + **title**
    + **description**
    + **keywords**
    + **content**
    + **views**
    + **visibility**
    + **createdAt**
    + **lastUpdatedAt**

17. **BlogTag**
    + **title**
    + **slug**