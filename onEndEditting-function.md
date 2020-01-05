```js
import React from 'react';
import { View, Text, StyleSheet } from 'react-native';
import { Feather } from "@expo/vector-icons";
import { TextInput } from 'react-native-gesture-handler';
// Feather is the name of the library we want and the name is the name of the icon


const SearchBar = ({ term, onTermChange, onTermSubmit }) => {
    return (
        <View style={styles.backgroundStyles}>
            {/* name is the name of the icon */}
            <Feather style={styles.iconStyle} name='search' />
            <TextInput
                style={styles.inputStyle}
                placeholder='Search'
                value={term}
                onChangeText={(newterm) => onTermChange(newterm)}
                autoCapitalize='none'
                onEndEditing={() => console.log('Submitted')} //This is a function that calls when a user clicks on enter so we will pass a function from our parent so that this can call it and submit our data
            />

        </View>
    );
}

```