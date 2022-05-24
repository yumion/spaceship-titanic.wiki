## 各カラムのユニーク

- PassengerId 
    - A unique Id for each passenger. Each Id takes the form gggg_pp where gggg indicates a group the passenger is travelling with and pp is their number within the group. People in a group are often family members, but not always.
- HomePlanet: _categorical_
    - The planet the passenger departed from, typically their planet of permanent residence.
    - `['Europa' 'Earth' 'Mars']`
- CryoSleep: _boolean_
    - Indicates whether the passenger elected to be put into suspended animation for the duration of the voyage. Passengers in cryosleep are confined to their cabins. 
- Cabin
    - The cabin number where the passenger is staying. Takes the form deck/num/side, where side can be either P for Port or S for Starboard.
    - CabinDeck: categorical
        - `['A'. 'B', 'C', 'D', 'E', 'F', 'G', 'T']`
    - CabinNum: int
    - CabinSide: categorical
        - `['P', 'S']`
- Destination: _categorical_
    - The planet the passenger will be debarking to.
    - `['TRAPPIST-1e' 'PSO J318.5-22' '55 Cancri e']`
- Age: _int_
    - The age of the passenger.
- VIP: _boolean_
    - Whether the passenger has paid for special VIP service during the voyage.
- RoomService, FoodCourt, ShoppingMall, Spa, VRDeck: _int_
    - Amount the passenger has billed at each of the Spaceship Titanic's many luxury amenities.
- Name: 
    - The first and last names of the passenger.
- Transported: _boolean_
    - Whether the passenger was transported to another dimension. This is the target, the column you are trying to predict.
    - label

## label比率
```
True: 50.36%
False: 49.64%
```

![image](https://user-images.githubusercontent.com/38414956/170009750-ba231a0e-ce9a-4230-9888-be76fa845fd7.png)
