In order to attach the Visual Studio debugger to node-serialport on Windows, perform the following steps:

### Download and build a stable version of node.js, both debug and release builds

```
git clone node
cd node
git checkout v0.10.21
vcbuild debug nosign
vcbuild release nosign
```

Substitute your target version of node for the v0.10.21 below.  Note if you don't check out a specific version, you get the latest checkin on the unstable branch -- bad!

We build the debug version because a node.lib is required to build the node-serialport and we want a matching debug .lib file.  We build the release version because you want to use a release build of node.exe to execute your test code.

### Download and build a debug version of node-serialport

```
cd ..
git clone node-serialport
cd node-serialport
```

In theory, you can install node-gyp and call:
```
npm install -g node-gyp
node-gyp configure
node-gyp build --debug
```
but this did not work for me, so I used the workaround below where I run npm install and then copy the full path to node-gyp that it uses and then append --debug to the end of it.

```
npm install
node "c:\Data\node\Release\node_modules\npm\bin\node-gyp-bin\\..\..\node_modules\node-gyp\bin\node-gyp.js" rebuild --debug
```

Now you can start a node-serialport session and then open the vcxproj (~\node-serialport\build\serialport.vcxproj) in Visual Studio and then use Debugger -> Attach To Process -> node.exe.  Symbols will load automatically and you can start adding breakpoints and inspecting variables while you run your test code in the node.exe window.

To make it easier to manually test, I use [fibrous](https://github.com/goodeggs/fibrous) to add sync method calls like this:

```
npm install -g fibrous
fibrous
> var ports = serialport.sync.list();
```