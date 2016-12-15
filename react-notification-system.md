### Install

```
npm install --save react-notification-system
```

### Set up

```js
import NotificationSystem   from 'react-notification-system';

class RussianDoll extends Component {

  render() {
    const notificationStyles = {
      NotificationItem: { // Override the notification item
        DefaultStyle: { // SearchPagelied to every notification, regardless of the notification level
          zIndex    : 10,
          fontSize  : '20px',
          background: 'rgba(22, 82, 124, 0.8)',
          color     : 'rgb(202,178,161)'
        }
      }
    };

    return (
      <div>
        <NotificationSystem
          ref="notificationSystem"
          style={notificationStyles}
        />

      </div>
    );
  }

  //...

  componentDidMount() {
    // Set up the notification system.
    this._notificationSystem = this.refs.notificationSystem;
  }

  _addNotification(message, level='success') {
    this._notificationSystem.addNotification({message, level});
  }

  //...
```

### Usage

```js
  /**
   * http://stackoverflow.com/a/32562118/3837223
   * https://facebook.github.io/react/docs/events.html#mouse-events
   */
  _handleAllEvents = (event) => {
    const eventType   = event.type;
    const targetClass = event.target.classList[0];

    // Ignore notification-system elements
    var r = new RegExp("notification")
    if (r.test(targetClass)) { return true; }

    this._addNotification( `${targetClass} was ${eventType}ed` );
  }
```