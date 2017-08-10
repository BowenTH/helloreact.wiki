# 一、页面跳转
## 首页
```javascript
//1. 正常引用
import ChatScreen  from './App';
import { StackNavigator } from 'react-navigation';

class HomeScreen extends React.Component {
  //2. 添加标题等属性
  static navigationOptions = {
    title: 'Welcome',
  };
  render() {
    //3. 关键点 获取到navigate方法
    const {navigate} = this.props.navigation;
    return (
    <View>
        <Text>Hello, Navigation!</Text>
        //4. 跳转
        <Button title="go Chat" onPress={()=>navigate('Chat',{user:"Bowen"})}/>
      </View>
    );
  }
}
//5. 放到栈页面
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