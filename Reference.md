## Methods

### SerialPort(path, options, openImmediately, callback)

Create a new serial port on `path`.

**_path_**

The path to the serial port. For example, `/dev/tty` on Mac/Linux or `COM1` on Windows.

**_options (optional)_**

* `baudRate`
* `dataBits`
* `stopBits`
* `parity`
* `rtscts`
* `xon`
* `xoff`
* `xany`
* `flowControl`
* `bufferSize`
* `parser`
* `disconnectedCallback`
* `encoding`

**_openImmediately_ (optional)**

Attempts to open a connection to the serial port on `process.nextTick`. The default is `true`. Set to `false` to manually call `open()` at a later time.

**_callback_ (optional)**

Takes a function with the signature `function(error)`. See `open(callback)`.

## Events