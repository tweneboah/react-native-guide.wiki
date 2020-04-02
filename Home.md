## Project setup

* Create an account with expo
* Install node js
* Install Exp  ```npm install -g expo-cli```
* Create a project  **expo init rn-first-app**
* Select blank and the provide the name of your app
* This gives a platform for react and react-native
* start the app ```npm start```

## Connect to the android/ iphone device

* Start your app 

* Download expo client from playStore or iphone store
* Scan the code with your phone camera and click on the notification you will get
* That's all

# Launch

* Navidate to your project and run **yarn start**

# TextInput 
* It takes onTextChange() function to update the text input

# Button

* This takes any function you want to run

# Outputting List of data


```js

const App = () => {
  const [enterGoal, setenterGoal] = useState("Yes");
  const [courseGoals, setCourseGoals] = useState([]);

  const goalInputHandler = (text) => {
    setenterGoal(text);
  };

  const addGoalHandler = () => {
    setCourseGoals((prevState) => {
      return [...prevState, enterGoal];
    });
  };
  console.log(courseGoals);
  return (
    <View>
      <View style={styles.container}>
        <View>
          <TextInput
            style={styles.input}
            placeholder="Enter Goal"
            onChangeText={goalInputHandler}
            multiline={true}
            value={enterGoal}
          />
        </View>
        <View>
          <Button title="Add Goal" onPress={addGoalHandler} />
        </View>
      </View>
      {/* <View>
        <Text>{enterGoal}</Text>
        {list.map(() => {
          <View>
            <Text>YES</Text>
          </View>;
        })}
      </View> */}
    </View>
  );
};

export default App;

const styles = StyleSheet.create({
  container: {
    backgroundColor: "#fff",
    alignItems: "center",
    justifyContent: "center",
    flexDirection: "row",
    marginTop: 50
  },
  input: {
    borderWidth: 1,
    padding: 2,
    width: 200
  }
});

```
# Outputting List of data

```js
import React, { useState } from "react";
import {
  StyleSheet,
  Text,
  View,
  TextInput,
  Button,
  ScrollView,
  FlatList
} from "react-native";

const list = ["Node", "React"];

const App = () => {
  const [enterGoal, setenterGoal] = useState("Yes");
  const [courseGoals, setCourseGoals] = useState(["Yes", "No"]);

  const goalInputHandler = (text) => {
    setenterGoal(text);
  };

  const addGoalHandler = () => {
    setCourseGoals((prevState) => {
      return [
        ...prevState,
        { key: Math.random().toString(), value: enterGoal }
      ];
    });
  };

  return (
    <View>
      <View style={styles.container}>
        <View>
          <TextInput
            style={styles.input}
            placeholder="Enter Goal"
            onChangeText={goalInputHandler}
            multiline={true}
            value={enterGoal}
          />
        </View>
        <View>
          <Button title="Add Goal" onPress={addGoalHandler} />
        </View>
      </View>

      <View>
        <FlatList
          keyExtractor={(item, index) => item.id}
          data={courseGoals}
          renderItem={(itemData) => (
            <View>
              <Text>{itemData.item.value}</Text>
            </View>
          )}
        />
      </View>
    </View>
  );
};

export default App;

const styles = StyleSheet.create({
  container: {
    backgroundColor: "#fff",
    alignItems: "center",
    justifyContent: "center",
    flexDirection: "row",
    marginTop: 50
  },
  input: {
    borderWidth: 1,
    padding: 2,
    width: 200
  }
});


```


# Making it scrollable

* By default it doesn't scroll so you need to wrap   the entire View with **ScrollView** or you can wrap with a certain View of Data to make it scrollable. You can pass a prop to make it horizontal or vertical

# Working with state and Events

## 1.TextInput

* onChangeText => {(e)=> console.log(e)} This execute on every keystroke. e is the value

## Button Events
* onPress => {} For sending data


# FlatList

```js
. Data = array of data
2. renderItem = function that calls foreach item in your data and it should return a component
3. The arguemnt pass to the function contains a lot of functions and properties and we can our actual data as .item 
4 Even the .item is an object too 
*/}
      <View>
        <FlatList
          keyExtractor={(item, index) => item.id}
          data={courseGoals}
          renderItem={(itemData) => <GoalItem title={itemData.item.value} />}
        />
      </View>
```

# TouchableOpacity

* We want to find a way to delete an item but when use onPress on our custom component it won't work so we will use TouchableOpacity

* NOTE: View has a lot of functions on it
* You can wrap TouchableOpacity with any component and it has a lot of built in functions like onPress ..... therefore we can use this to delete an item by listening to event on it
* You can pass any custom function to it and it will trigger when a user presses it 


# Overlay

