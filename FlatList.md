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


// BUILDING LIST IN APP

//FlastList

//1. It turns and array into a list of elements
//We are required to pass in a props of data-array of data that we are going to create a bunch of elements out of it

//We also required to pass in a renderItem prop- it's a function that will turn each individual item into an element

//mapping = FlastList for RN


//KEY IN FLATLIST

//The key property represent the individual data so that we can apply any fucntions like delete, update and this enhances performance without rendering the entire data to update it without the key


//HOW TO SOLVE THE KEY ISSUE

//We have to provide a key variable with different value to the original data

//===METHOD 1=====
/**
 *
 *  const friends = [
        { name: 'Friend 1' key : '1' },
        { name: 'Friend 2' key : '2'},
        { name: 'Friend 3' key : '3' },
        { name: 'Friend 4' key : '4'  },
        { name: 'Friend 5'  key : '5'},

    ]
 */


//===METHOD 2: Add keyExtractor=====

//We apply the keyExtractor to the FlatList which will call with every element in an our array

/**
 *
 * const ListScreen = () => {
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
            keyExtractor={(friend) => friend.name}
            data={friends}
            renderItem={({ item }) => {
                return <Text>{item.name}</Text>
            }} />
    );
}

 */


 //FEW PROPS AROUND FLASTlIST

 //1. horizontal : Scrolling from left to right
 //2. showsHorizontalScrollIndicator : disabling scrollbar


```