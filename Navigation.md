# Installation
### This is for react-navigation 4
```js 
yarn add react-navigation
```
2. Run this as well

3. install this also
```js
react-navigation-stack
```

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

## Using the Navigation
* Return it in the App.js

```js
import React, { useState } from "react";
import { StyleSheet, Text, View } from "react-native";
import * as Font from "expo-font";
import { AppLoading } from "expo";
import MealsNavigator from "./navigation/MealsNavigator";

const fetchFonts = () => {
  Font.loadAsync({
    "open-sans": require("./assets/fonts/OpenSans-Regular.ttf"),
    "open-sans-bold": require("./assets/fonts/OpenSans-Bold.ttf")
  });
};

export default function App() {
  const [fontLoaded, setfontLoaded] = useState(false);

  if (!fontLoaded) {
    return (
      <AppLoading
        startAsync={fetchFonts}
        onFinish={() => setfontLoaded(true)}
      />
    );
  }
  return <MealsNavigator />;
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    backgroundColor: "#fff",
    alignItems: "center",
    justifyContent: "center"
  }
});

```
# NOTE:
* Any component renders by our Navigator or define in the createStackNavigator has important props

## Moving to Another Screen

```js
import React from "react";
import { View, Text, StyleSheet, Button } from "react-native";

const CategoriesScreen = (props) => {
  console.log(props);
  return (
    <View style={styles.screen}>
      <Text>Category Screen</Text>
      <Button
        title="Go To Meals"
        onPress={() => {
          props.navigation.navigate({ routeName: "CategoryMeals" });
        }}
      />
    </View>
  );
};

export default CategoriesScreen;

const styles = StyleSheet.create({
  screen: {
    flex: 1,
    justifyContent: "center",
    alignItems: "center"
  }
});

```
### Moving to another screen using push/navigate

#### Using push
```js
props.navigation.push("MealDetails")
```
#### Using navigate
```js
 props.navigation.push({ routeName: "MealDetails" });
```

## Redirecting user to the previous page after saving a document

```js
<Button title="Go back" onPress={() => props.navigation.goBack()} />
```

## Rendering Grid

* You can also render Grid using FlatList

## Passing Params from one Screen to another

```js
props.navigation.navigate({
            routeName: "CategoryMeals",
            params: { categoryId: itemData.item.id }
          })
```

## Extracting the params Id from the component it gets rendered

* Go to the Component it's get rendered
```js
 const catId = props.navigation.getParam("categoryId");
```
* The you can use this ID to find the specific data like this
```js
const selectedCategory = CATEGORIES.find((cat) => cat.id === catId);
```

## Ho to put the title of the data found into the header of the navigation

```js
import React from "react";
import { View, Text, StyleSheet, Button } from "react-native";
import { CATEGORIES } from "../data/dummy-data";

const CategoryMealsScreen = (props) => {
  //Extracting the params id
  const catId = props.navigation.getParam("categoryId");
  const selectedCategory = CATEGORIES.find((cat) => cat.id === catId);
  console.log(catId);
  return (
    <View style={styles.screen}>
      <Text>CategoryMeals Screen</Text>
      <Text>{selectedCategory.title}</Text>
      <Button
        title="Go To MealDetails"
        onPress={() => {
          props.navigation.navigate({ routeName: "MealDetails" });
        }}
      />
      <Button title="Go back" onPress={() => props.navigation.goBack()} />
    </View>
  );
};

CategoryMealsScreen.navigationOptions = (navigationData) => {
  //The arguement has a lot of functions. console.log(navigationData);
  const catId = navigationData.navigation.getParam("categoryId");
  const selectedData = CATEGORIES.find((cat) => cat.id === catId);

  return {
    headerTitle: selectedData.title,
    headerStyle: {
      backgroundColor: "red"
    }
  };
};

export default CategoryMealsScreen;

const styles = StyleSheet.create({
  screen: {
    flex: 1,
    justifyContent: "center",
    alignItems: "center"
  }
});


```

## Default Navigation Options and Config

* This helps us from the repetition of certain things like setting header colors, dynamic header title

* When setting up navigations we have two options

### 1. Direct mapping
 ```js
const MealsNavigator = createStackNavigator({
  Category: CategoriesScreen,
  MealDetails: MealDetailsScreen,
});
```
### 2. Using Object
 ```js
const MealsNavigator = createStackNavigator({
  CategoryMeals: {
    screen: CategoryMealsScreen,
  },
});
```

* One advantage of using the object is you can pass default settings to it as background color.... like so
```js
const MealsNavigator = createStackNavigator({
  CategoryMeals: {
    // This option applies to this screen
    navigationOptions: {
      headerStyle: {
        backgroundColor: Platform.OS === "android" ? "red" : "green",
        headerTitle: 'Meals
      },

    },
  },
});
```

## Complete code for navigation options
```js
import { createStackNavigator } from "react-navigation-stack";
import { createAppContainer } from "react-navigation";
import { Platform } from "react-native";
//createStackNavigator: //This holds all the navigation configuration

import CategoriesScreen from "../screens/CategoriesScreen";
import CategoryMealsScreen from "../screens/CategoryMealsScreen";
import MealDetailsScreen from "../screens/MealDetailsScreen";

const MealsNavigator = createStackNavigator(
  {
    Category: {
      screen: CategoriesScreen,
      //Any Configuration you pass here override the one you defined in it's component eg: color
      navigationOptions: {
        headerTitle: "Meals Categories-V1",
        headerStyle: {
          backgroundColor: Platform.OS === "android" ? "green" : "black",
        },
      },
    },
    CategoryMeals: {
      screen: CategoryMealsScreen,
      // This option applies to to this screen
      navigationOptions: {
        headerStyle: {
          backgroundColor: Platform.OS === "android" ? "yellow" : "green",
        },
      },
    },
    MealDetails: MealDetailsScreen,
  },
  //This options applies to all component which don't have defined background color....
  {
    initialRouteName: "", //The initial route you want to render
    mode: "modal", //How to screen slide
    defaultNavigationOptions: {
      headerStyle: {
        backgroundColor: Platform.OS === "android" ? "pink" : "blue",
      },
    },
  }
);

export default createAppContainer(MealsNavigator);

```

# Background Image
* This is where we put text above image.  Note that you should put the text you want to render inside the ImageBackground Component from React Native

```js
<View style={styles.mealItem}>
      <TouchableOpacity onPress={props.onSelectMeal}>
        <View>
          <View style={{ ...styles.mealRow, ...styles.mealHeader }}>
            <ImageBackground
              source={{ uri: props.image }}
              style={styles.bgImage}>
              <View style={styles.titleContainer}>
                <Text style={styles.title} numberOfLines={1}>
                  {props.title}
                </Text>
              </View>
            </ImageBackground>
          </View>
          <View style={{ ...styles.mealRow, ...styles.mealDetail }}>
            <Text>{props.duration}m</Text>
            <Text>{props.complexity.toUpperCase()}</Text>
            <Text>{props.affordability.toUpperCase()}</Text>
          </View>
        </View>
      </TouchableOpacity>
    </View>
```

# How to put text or Button on the rigth side header eg Add to favourite

```js
import React from "react";
import { View, Text, Button, StyleSheet } from "react-native";
import { MEALS } from "../data/dummy-data";

const MealDetailScreen = (props) => {
  const mealId = props.navigation.getParam("mealId");

  const selectedMeal = MEALS.find((meal) => meal.id === mealId);

  return (
    <View style={styles.screen}>
      <Text>{selectedMeal.title}</Text>
      <Button
        title="Go Back to Categories"
        onPress={() => {
          props.navigation.popToTop();
        }}
      />
    </View>
  );
};

MealDetailScreen.navigationOptions = (navigationData) => {
  const mealId = navigationData.navigation.getParam("mealId");
  const selectedMeal = MEALS.find((meal) => meal.id === mealId);
  return {
    headerTitle: selectedMeal.title,
    headerRight: () => <Text>Fav</Text>,
  };
};

const styles = StyleSheet.create({
  screen: {
    flex: 1,
    justifyContent: "center",
    alignItems: "center",
  },
});

export default MealDetailScreen;

```
* With this approach, it's difficult to have a consistent style for all platform so we will use a package called
```js yarn add react-navigation-header-buttons```

## 1. Create a component for it

```js
import React from "react";
import { Platform } from "react-native";
import { HeaderButton } from "react-navigation-header-buttons";
import { Ionicons } from "@expo/vector-icons";

const CustomHeaderButton = (props) => {
  return (
    <HeaderButton
      {...props}
      IconComponent={Ionicons}
      iconSize={23}
      color={Platform.OS === "android" ? "white" : "yellow"}
    />
  );
};

export default CustomHeaderButton;

```

## Usage
```js
import React from "react";
import { View, Text, Button, StyleSheet } from "react-native";
import { HeaderButtons, Item } from "react-navigation-header-buttons";

import { MEALS } from "../data/dummy-data";
import HeaderButton from "../components/HeaderButton";

const MealDetailScreen = (props) => {
  const mealId = props.navigation.getParam("mealId");

  const selectedMeal = MEALS.find((meal) => meal.id === mealId);

  return (
    <View style={styles.screen}>
      <Text>{selectedMeal.title}</Text>
      <Button
        title="Go Back to Categories"
        onPress={() => {
          props.navigation.popToTop();
        }}
      />
    </View>
  );
};

MealDetailScreen.navigationOptions = (navigationData) => {
  const mealId = navigationData.navigation.getParam("mealId");
  const selectedMeal = MEALS.find((meal) => meal.id === mealId);
  return {
    headerTitle: selectedMeal.title,
    headerRight: () => (
      <HeaderButtons HeaderButtonComponent={HeaderButton}>
        <Item
          title="Favorite"
          iconName="ios-star"
          onPress={() => {
            console.log("Mark as favorite!");
          }}
        />
      </HeaderButtons>
    ),
  };
};

const styles = StyleSheet.create({
  screen: {
    flex: 1,
    justifyContent: "center",
    alignItems: "center",
  },
});

export default MealDetailScreen;

```

# Creating NavigationTabs

```js
import { createStackNavigator } from "react-navigation-stack";
import { createAppContainer } from "react-navigation";
import { Platform } from "react-native";
//createStackNavigator: //This holds all the navigation configuration
import { createBottomTabNavigator } from "react-navigation-tabs"; //tabs

import CategoriesScreen from "../screens/CategoriesScreen";
import CategoryMealsScreen from "../screens/CategoryMealsScreen";
import MealDetailsScreen from "../screens/MealDetailsScreen";
import FavouriteScreen from "../screens/FavouriteScreen";

const MealsNavigator = createStackNavigator(
  {
    Category: {
      screen: CategoriesScreen,
      //Any Configuration you pass here override the one you defined in it's component eg: color
      navigationOptions: {
        headerTitle: "Meals Categories",
        headerStyle: {
          backgroundColor: Platform.OS === "os" ? "green" : "green",
        },
      },
    },
    CategoryMeals: {
      screen: CategoryMealsScreen,
      // This option applies to to this screen
      navigationOptions: {
        headerStyle: {
          backgroundColor: Platform.OS === "android" ? "yellow" : "green",
        },
      },
    },
    MealDetail: MealDetailsScreen,
  },
  //This options applies to all component which don't have defined background color....
  {
    initialRouteName: "", //The initial route you want to render
    mode: "card", //How to screen slide
    defaultNavigationOptions: {
      headerStyle: {
        backgroundColor: Platform.OS === "android" ? "pink" : "blue",
      },
    },
  }
);

//CREATING
const MealsFavTabNavigator = createBottomTabNavigator({
  //you can use a screen or a stack navigator as well
  Meals: MealsNavigator,
  Favourites: FavouriteScreen,
});

//USAGE
//export the root navigator
export default createAppContainer(MealsFavTabNavigator);

```

# Tabs with Icons

```js
import React from "react";
import { createStackNavigator } from "react-navigation-stack";
import { createAppContainer } from "react-navigation";
import { Platform } from "react-native";
//createStackNavigator: //This holds all the navigation configuration
import { createBottomTabNavigator } from "react-navigation-tabs"; //tabs
import { Ionicons } from "@expo/vector-icons";
import CategoriesScreen from "../screens/CategoriesScreen";
import CategoryMealsScreen from "../screens/CategoryMealsScreen";
import MealDetailsScreen from "../screens/MealDetailsScreen";
import FavouriteScreen from "../screens/FavouriteScreen";

const MealsNavigator = createStackNavigator(
  {
    Category: {
      screen: CategoriesScreen,
      //Any Configuration you pass here override the one you defined in it's component eg: color
      navigationOptions: {
        headerTitle: "Meals Categories",
        headerStyle: {
          backgroundColor: Platform.OS === "os" ? "green" : "green",
        },
      },
    },
    CategoryMeals: {
      screen: CategoryMealsScreen,
      // This option applies to to this screen
      navigationOptions: {
        headerStyle: {
          backgroundColor: Platform.OS === "android" ? "yellow" : "green",
        },
      },
    },
    MealDetail: MealDetailsScreen,
  },
  //This options applies to all component which don't have defined background color....
  {
    initialRouteName: "", //The initial route you want to render
    mode: "card", //How to screen slide
    defaultNavigationOptions: {
      headerStyle: {
        backgroundColor: Platform.OS === "android" ? "pink" : "blue",
      },
    },
  }
);

const MealsFavTabNavigator = createBottomTabNavigator(
  {
    //you can use a screen or a stack navigator as well
    Meals: {
      screen: MealsNavigator,
      navigationOptions: {
        tabBarIcon: (tabInfo) => (
          <Ionicons name="ios-restaurant" size={30} color="white" />
        ),
      },
    },
    Favourites: {
      screen: FavouriteScreen,

      screen: MealsNavigator,
      navigationOptions: {
        tabBarLabel: "My Favourites",
        tabBarIcon: (tabInfo) => (
          <Ionicons name="ios-star" size={30} color="red" />
        ),
      },
    },
  },
  {
    tabBarOptions: {
      activeTintColor: "red", //This is the color when tabed
      activeBackgroundColor: "green",
      activeTintColor: "pink",
    },
  }
);

//export the root navigator
export default createAppContainer(MealsFavTabNavigator);

```
