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

## 欠損率
```
HomePlanet 0.023122052225928908
CryoSleep 0.02496261359714713
Cabin 0.02289198205452663
Destination 0.02093638559760727
Age 0.020591280340503854
VIP 0.023352122397331185
RoomService 0.02082135051190613
FoodCourt 0.021051420683308408
ShoppingMall 0.02392729782583688
Spa 0.021051420683308408
VRDeck 0.021626596111814105
Name 0.023007017140227768
```

## 特徴量分布
### HomePlanet
![image](https://user-images.githubusercontent.com/38414956/170010403-cc16fd38-13e7-4e23-9f5c-bb53750caeae.png)

### CryoSleep
![image](https://user-images.githubusercontent.com/38414956/170010454-9a49f75e-9186-43d3-8151-2f18c7a83a66.png)

### Destination
![image](https://user-images.githubusercontent.com/38414956/170010541-c91eedb2-9884-49af-8f31-035d444f633a.png)

### VIP
![image](https://user-images.githubusercontent.com/38414956/170010588-da4ddf81-9486-4e4d-831a-39b29e9e4fb6.png)

### Age
```
最大： 79
最小: 0
平均: 28.8
中央: 27 
最頻: 24
```
![image](https://user-images.githubusercontent.com/38414956/170010619-b38efb4f-a768-4d41-b7c9-f8618ad24104.png)

### 