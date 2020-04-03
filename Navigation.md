# Installation
```js 
yarn add react-navigation
```
2. Run this as well

```js
expo install react-native-gesture-handler react-native-reanimated react-native-screens react-native-safe-area-context @react-native-community/masked-view
```
```js
import { createStackNavigator } from "react-navigation-stack";
import { createAppContainer } from "react-navigation";

//createStackNavigator: //This holds all the navigation configuration

import CategoriesScreen from "../screens/CategoriesScreen";
import CategoryMealsScreen from "../screens/CategoryMealsScreen";
import MealDetailsScreen from "../screens/MealDetailsScreen";
import { createAppContainer } from "react-navigation";

const MealsNavigator = createStackNavigator({
  Category: CategoriesScreen,
  CategoryMeals: {
    screen: CategoryMealsScreen
  },
  MealDetails: MealDetailsScreen
});

export default createAppContainer(MealsNavigator);

```





