```js



import { createAppContainer } from 'react-navigation';
import { createStackNavigator } from 'react-navigation-stack'

import SearchScreen from './src/screens/SearchScreen';


//SET NAVIGATION


//createSwitchNavigator({}) 

//This is a function which accespts all the components/routes

const navigator = createStackNavigator({
  Search: SearchScreen
}, {
  //This is the default screen it will render
  initialRouteName: 'Search',
  //We use to customise the header's of different screen
  defaultNavigationOptions: {
    title: 'Hicotek Food App'
  }

});

export default createAppContainer(navigator)


```