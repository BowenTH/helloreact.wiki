## TabNavigator 做顶部tab
### 设置tabBarPosition可到底部
### 每个tab添加Button可调到对应页面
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
  Mine: { screen: Mine ,
    navigationOptions: {
      tabBarLabel: '我的',
      tabBarIcon:({tintColor,focused})=>(
        <Image style={{width:15,height:15}} source={require("./src/img/homed.png")}/>
      ),
    }
  },
},{
      animationEnabled: false, // 切换页面时是否有动画效果
      tabBarPosition: 'bottom', // 显示在底端，android 默认是显示在页面顶端的
      swipeEnabled: false, // 是否可以左右滑动切换tab
      backBehavior: 'none', // 按 back 键是否跳转到第一个Tab(首页)， none 为不跳转
      tabBarOptions: {
          activeTintColor: '#ff8500', // 文字和图片选中颜色
          inactiveTintColor: '#999', // 文字和图片未选中颜色
          showIcon: true, // android 默认不显示 icon, 需要设置为 true 才会显示
          indicatorStyle: {
              height: 0  // 如TabBar下面显示有一条线，可以设高度为0后隐藏
          }, 
          style: {
              backgroundColor: '#fff', // TabBar 背景色
              height: 55
          },
          labelStyle: {
              fontSize: 12, // 文字大小
          }
      }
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
`<Button
  onPress={() => this.props.navigation.navigate('Chat', { user: 'Lucy' })}
  title="Chat with Lucy"
/>
`