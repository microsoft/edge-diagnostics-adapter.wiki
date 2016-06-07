# Getting Setup

## Prerequisites
 * Windows 10 Machine
 * **VS 2015** - There is a free download of [Visual Studio, the community edition](https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx). Make sure you select the Windows 10 SDK in the install options.
 * **Windows 10 SDK** - If you already have VS2015 then you can download [Windows 10 SDK Standalone installer](https://go.microsoft.com/fwlink/p/?LinkID=698771)
 * **Python 2.7** - Required for node-gyp compilation. Download [Python2.7](https://www.python.org/download/releases/2.7/) and add to PATH
 * **Node 6+** - Download [Latest Node](https://nodejs.org/en/download/current/) 

## Building

 1. `npm install` to install packages
 2. `npm install -g gulp`
 3. `npm install -g typings`
 4. `typings install` to get typescript definitions
 2. `gulp build`
 	* `gulp build --x64` or `gulp build --ia32` as per your environment

## Running
 1. If you are using a VM, install node on the VM
 2. copy the `built` directory to the VM
 3. `cd built\script`
 4. `node edgeAdapter.js`
