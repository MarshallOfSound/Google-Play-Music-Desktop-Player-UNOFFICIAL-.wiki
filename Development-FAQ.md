# Getting Started

## Dependencies

### All Platforms

**Node.js:** `4.4.X`  
**NPM:** `3.X.X`

### Platform Specific

#### Windows
* C++ Compilers (Easiest way to get these working is to install [Visual Studio 2015](https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx)
* [Python 2.7](https://www.python.org/downloads/release/python-2710/)

#### OS X
* [NVM](https://github.com/creationix/nvm) *Not a requirement per say but it is very useful for getting `node`*

#### Linux
**There is a nice long list of dependencies here:**
**NOTE:** *Lots come standard and these are the dependency names for Ubuntu*
* rpm  
* fakeroot  
* dpkg  
* libdbus-1-dev  
* libglib2.0-dev  
* libexpat1-dev  
* libx32gcc-4.8-dev  
* libc6-dev-i386  
* gcc-4.8-multilib  
* g++-4.8-multilib  
* libdbus-1-dev:i386  
* libexpat1-dev:i386  
* build-essential  
* g++  

Or for lazy people  
```bash
sudo apt-get install rpm fakeroot dpkg libdbus-1-dev libglib2.0-dev libexpat1-dev libx32gcc-4.8-dev libc6-dev-i386 gcc-4.8-multilib g++-4.8-multilib libdbus-1-dev:i386 libexpat1-dev:i386 build-essential g++
```

## Getting the project running
```bash
git clone https://github.com/MarshallOfSound/Google-Play-Music-Desktop-Player-UNOFFICIAL-.git gpmdp
cd gpmdp
npm install
npm run build
npm start
```

That sequence of commands should get the app running.  If they don't head over to [Gitter](https://gitter.im/MarshallOfSound/Google-Play-Music-Desktop-Player-UNOFFICIAL-) and someone will try to help you out.

## Easy development process

We have a `watch` task that will constantly recompile certain parts of the app as you change the files.  To get this going you will need 2 command prompts / terminal windows.  

**Terminal 1**
```bash
npm run watch
```

**Terminal 2**
```bash
npm start
```

Then change whatever files you want and restart `npm start` in Terminal 2 whenever you want to see your changes