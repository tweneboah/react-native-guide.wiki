# 1: Create your components

## About page
```js
import React from 'react';
import { View, Text, StyleSheet } from 'react-native';

const AboutScreen = () => {
    return (
        <View>
            <Text style={styles.textStyles}>Welcome to Hicotek</Text>
        </View>
    );
}

const styles = StyleSheet.create({
    textStyles: {
        fontSize: 20,
        padding: 12,
    }
})

export default AboutScreen;

```

## List Of Friends page 

```js
import React from 'react';
import { Text, StyleSheet, FlatList } from 'react-native';

const ListScreen = () => {
    const friends = [
        { name: 'Friend 1' },
        { name: 'Friend 2' },
        { name: 'Friend 3' },
        { name: 'Friend 4' },
        { name: 'Friend 5' },
        { name: 'Friend 6' }
    ]
    return (
        <FlatList
            horizontal={true}
            showsHorizontalScrollIndicator={false}
            keyExtractor={(friend) => friend.name}
            data={friends}
            renderItem={({ item }) => {
                //The element is not the actual data but it's an object with additional properties since we only need the data and the data lies in an object we have to destructure it
                return <Text style={styles.textStyles}>{item.name}</Text>
            }} />
    );
}

const styles = StyleSheet.create({
    textStyles: {
        marginVertical: 50
    }
})

export default ListScreen;

```

# 2: Import all these components to react Stack Navigation page

```js
import { createStackNavigator, createAppContainer } from 'react-navigation';
import HomeScreen from './src/screens/HomeScreen';
import ListScreen from './src/screens/ListScreen';
import AboutScreen from './src/screens/AboutScreen';

const navigator = createStackNavigator(
  {
    Home: HomeScreen,
    List: ListScreen,
    About: AboutScreen
  },
  {
    initialRouteName: 'Home', //This will run first so we will represent this as menu component or homePage
    defaultNavigationOptions: {
      title: 'HicoTek'
    }
  }
);

export default createAppContainer(navigator);

```


# 3: Create a menu /Homepage where the user will click and go to the relevant page

* Since it's the react stack navigator who renders this component it imposes a lot of functions to this component therefore we have access to a function that will render a particular page as a props

```js
import React from 'react';
import { Text, StyleSheet, Button, View, TouchableOpacity } from 'react-native';

const HomeScreen = (props) => {
  console.log(props.navigation)
  return (
    <View>
      <Button
        title='Go to Component Demo'
        onPress={() => props.navigation.navigate('List')} /> //You pass in the name of the component to this function

      <Button
        title='Go to About Page'
        onPress={() => props.navigation.navigate('About')}
      />

      <TouchableOpacity
        onPress={() => console.log('List pressed')}>

        <Text>Go To List Demo</Text>
      </TouchableOpacity>
    </View>
  )
};


```