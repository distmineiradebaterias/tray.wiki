### Compatibility

* :white_check_mark: 2.1 |:white_check_mark: 2.0 | :no_entry: 1.9 | [...](Roadmap)

### List Serial Ports

```js
qz.serial.findPorts().then(function(data) {
   var list = '';
   for(var i = 0; i < data.length; i++) {
      list += "&nbsp; " + data[i] + "<br/>";
   }

   displayMessage("<strong>Available serial ports:</strong><br/>" + list);
}).catch(displayError);
```

### Open and Close Ports

* Open a serial port: [`openPort(port, bounds)`](https://qz.io/api/qz.serial#.openPort)

   ```js
   var delims = {
       start: '\x02',
       end: '\x0D',
       width: null
   };

   // WARNING:  Since 2.0.7 baud properties should be set here in openPort()
   qz.serial.openPort('COM1', delims).then(function() { // or '/dev/ttyUSB0', etc
       displayMessage("Serial port opened");
   }).catch(displayError);
   ```

* Close a serial port [`closePort(port)`](https://qz.io/api/qz.serial#.closePort)

   ```js
   qz.serial.closePort('COM1').then(function() {  // or '/dev/ttyUSB0', etc
       displayMessage("Serial port closed");
   }).catch(displayError);
   ```

### Send Data
1. Send data to the open serial port via [`sendData(port, data, properties)`](https://qz.io/api/qz.serial#.sendData)

 **Note:** The default [`sendData()`](https://qz.io/api/qz.serial#.sendData) settings must be changed for [Mettler Toledo](#mettler-toledo) scales

   ```js
   var data = 'hi, serial port\n';

   var properties = {
      baudRate: 9600,
      dataBits: 8,
      stopBits: 1,
      parity: 'NONE',
      flowControl: 'NONE'
  };

   // WARNING:  sendData() properties are deprecated in 2.0.7.  Baud properties should be set in openPort() instead.
  qz.serial.sendData('COM1', data, properties).catch(displayError);
  ```

 #### Mettler Toledo

 The default settings need to be changed for serial communication to work with Mettler Toledo scales.

   ```js
   var data = 'W\n';   // <--- Weight command - Also works with 'W\r'

   var properties = {
      baudRate: 9600,
      dataBits: 7,     // <--- Changed from 8
      stopBits: 1,
      parity: 'EVEN',  // <--- Changed from NONE
      flowControl: 'NONE'
   };

   // WARNING:  sendData() properties are deprecated in 2.0.7.  Baud properties should be set in openPort() instead.
   qz.serial.sendData('COM1', data, properties).catch(displayError);
   ```

### Process Results

1. Use a callback for processing the data retured from the serial port.

   ```js
   qz.serial.setSerialCallbacks(function(evt) {
      if (evt.type !== 'ERROR') {
         console.log('Serial', evt.portName, 'received output', evt.output);
       } else {
          console.error(evt.exception);
       }
   });
   ```

#### Troubleshooting

##### Linux Permission Denied

If no ports will list or if you receive `Permission denied` in Linux ([bugs.launchpad.net#949597](https://bugs.launchpad.net/ubuntu/+source/gtkterm/+bug/949597))

```
Error: Port name - /dev/ttyUSB0; Method name - openPort(); Exception type - Permission denied.
```

1. Run the following command:

   ```bash
   sudo usermod -a -G dialout "$USER"
   ```
1. Log out of the desktop (or reboot)
1. Log in to the desktop, try again

