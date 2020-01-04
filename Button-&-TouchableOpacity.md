```js
import React from 'react';
import { Text, StyleSheet, Button, View } from 'react-native';

const HomeScreen = () => {
  return (
    <View>
      <Text style={styles.text}>Hi There</Text>
      <Button
        title='Go to Component Demo'
        onPress={() => console.log('i was Pressed')} />
    </View>
  )
};

const styles = StyleSheet.create({
  text: {
    fontSize: 30
  }
});

export default HomeScreen;


//NAVIGATION BETWEEN COMPONENTS

//The use of primitive Button component in rn
//2. the use TouchableOpacity


//BUTTON: This is a very simple component for showing a button and detecting a press


//TouchableOpacity: Highly customizable component that can detect a press on just about any kind of element


//DEMO

/*
  const HomeScreen = () => {
  return (
    <View>
      <Button
        title='Go to Component Demo'
        onPress={() => console.log('i was Pressed')} />
    </View>
  )
};
 */

 //TouchableOpacity


```

## TOUCHABLE OPACITY

```js

import React from 'react';
import { Text, StyleSheet, Button, View, TouchableOpacity } from 'react-native';

const HomeScreen = () => {
  return (
    <View>
      <Text style={styles.text}>Hi There</Text>
      <Button
        title='Go to Component Demo'
        onPress={() => console.log('i was Pressed')} />

      <TouchableOpacity onPress={() => console.log('List pressed')}>
        <Text>Go To List Demo</Text>
      </TouchableOpacity>
    </View>
  )
};

const styles = StyleSheet.create({
  text: {
    fontSize: 30
  }
});

export default HomeScreen;


//NAVIGATION BETWEEN COMPONENTS

//The use of primitive Button component in rn
//2. the use TouchableOpacity


//BUTTON: This is a very simple component for showing a button and detecting a press


//TouchableOpacity: Highly customizable component that can detect a press on just about any kind of element


//DEMO

/*
  const HomeScreen = () => {
  return (
    <View>
      <Button
        title='Go to Component Demo'
        onPress={() => console.log('i was Pressed')} />
    </View>
  )
};
 */

 //TouchableOpacity

//You can put image inside and when a user clicks it can take them to other page
```