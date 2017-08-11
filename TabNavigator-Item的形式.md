## TabNavigator

```javascript
export default class myAndriod extends Component {  
  constructor(props){
    super(props);
    this.state = {
      selectedTab : 'home'
    }
  }
  render() {
    return (
        <TabNavigator>
          <TabNavigator.Item
            selected={this.state.selectedTab === 'home'}
            title="首页"
            renderIcon={() => <Image style={{width:20,height:20}} source={require('./src/img/home.png')}/>}
            renderSelectedIcon={() => <Image style={{width:20,height:20}} source={require('./src/img/homed.png')} />}
            badgeText="1"
            onPress={() => this.setState({ selectedTab: 'home' })}>
            <Home/>
          </TabNavigator.Item>
          <TabNavigator.Item
            selected={this.state.selectedTab === 'profile'}
            title="我的"
            badgeText="5"
            renderIcon={() => <Image style={{width:20,height:20}} source={require("./src/img/home.png")} />}
            renderSelectedIcon={() => <Image style={{width:20,height:20}} source={require("./src/img/homed.png")} />}
            onPress={() => this.setState({ selectedTab: 'profile' })}>
            <Mine/>
          </TabNavigator.Item>
        </TabNavigator>
    );
  }
}
```
