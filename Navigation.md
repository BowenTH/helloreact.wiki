# 一、页面跳转
## 首页
```javascript
import ChatScreen  from './App';
import { StackNavigator } from 'react-navigation';

class HomeScreen extends React.Component {
  static navigationOptions = {
    title: 'Welcome',
  };
  render() {
    const {navigate} = this.props.navigation;
    return (
    <View>
        <Text>Hello, Navigation!</Text>
        <Button title="go Chat" onPress={()=>navigate('Chat',{user:"Bowen"})}/>
      </View>
    );
  }
}
const myAndriod = StackNavigator({
  Home: { screen: HomeScreen },
  Chat: { screen: ChatScreen},
});

AppRegistry.registerComponent('myAndriod', () => myAndriod);
```
## Chat页面
```javascript
export default class ChatScreen extends React.Component {
  static navigationOptions = ({navigation})=>({
      title: `Chat with ${navigation.state.params.user}`,
  });
  render() {
    const {params} = this.props.navigation.state;
    return (
      <View>
        <Text>Chat with Lucy {params.user} </Text>
      </View>
    );
  }
}
```