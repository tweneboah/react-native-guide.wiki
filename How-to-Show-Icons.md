```js

import React from 'react';
import { View, Text, StyleSheet } from 'react-native';
import { Feather } from "@expo/vector-icons";
// Feather is the name of the library we want and the name is the name of the icon
const SearchBar = () => {
    return (
        <View style={styles.background}>
            {/* name is the name of the icon */}
            <Feather size={20} style={styles.icon} name='search' />
            <Text style={styles.text}>Search Bar</Text>

        </View>
    );
}

```