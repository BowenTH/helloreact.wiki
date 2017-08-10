# TabNavigator 做顶部tab
```javascript
const MainScreenNavigator = TabNavigator({
  Recent: { screen: RecentChatsScreen,
    navigationOptions:({navigation})=>({
    }),      
  },
  All: { screen: AllContactsScreen,
    navigationOptions:({navigation})=>({
        tabBareLabel:'AllScreen',
      }),    
   },
  HomeScreen: { screen: HomeScreen,
    navigationOptions:({navigation})=>({
      tabBareLabel:'HomeScreen',
    }),    
  },
});

MainScreenNavigator.navigationOptions = {
  title: 'My Chats',
}

const myAndriod = StackNavigator(
  {
    Home: { screen: MainScreenNavigator },//做修改
    Chat: { screen: ChatScreen},
  },
);

AppRegistry.registerComponent('myAndriod', () => myAndriod);
```