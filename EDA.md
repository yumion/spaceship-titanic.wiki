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

### RoomService
```
最大: 14327
最小: 0
平均: 224.7
中央: 0
最頻: 0
```
![image](https://user-images.githubusercontent.com/38414956/170012313-f0606d71-4d1f-4c7c-8940-3e5efa193074.png)


### FoodCourt
```
最大: 29813
最小: 0
平均: 458.1
中央: 0
最頻: 0
```
![image](https://user-images.githubusercontent.com/38414956/170012439-8731bd46-4e6a-4d5d-aa21-9599e06f53c1.png)


### ShoppingMall
```
最大: 23492
最小: 0
平均: 173.7
中央: 0
最頻: 0
```
![image](https://user-images.githubusercontent.com/38414956/170012530-8841dd2c-dc10-4760-87ef-11da1febddfd.png)

### Spa
```
最大: 22408
最小: 0
平均: 311.1
中央: 0
最頻: 0
```
![image](https://user-images.githubusercontent.com/38414956/170012638-6b510b1e-8c26-4d62-8202-6b823266bc61.png)


### VRDeck
```
最大: 24133
最小: 0
平均: 304.9
中央: 0
最頻: 0
```
![image](https://user-images.githubusercontent.com/38414956/170012749-e374fe86-2f4b-47c4-b5aa-ee55c8d87eff.png)


### Total Bill
```
最大: 35987
最小: 0
平均: 1440.9
中央: 716
最頻: 0
```
![image](https://user-images.githubusercontent.com/38414956/170012889-dc1725ce-f09d-4d2a-8437-9fb912a92ab8.png)

### CabinDeck
![image](https://user-images.githubusercontent.com/38414956/170013494-c121cad4-a8de-4c9a-adb5-ef227c696002.png)

### CabinSide
![image](https://user-images.githubusercontent.com/38414956/170013708-4bcb5e37-3775-424b-87f5-8ef56944823d.png)


### CabinNum
```
最大: 1894
最小: 0
最頻: 82
```
![image](https://user-images.githubusercontent.com/38414956/170013769-8e44f297-7fba-4aeb-972f-e7d51af9324a.png)
