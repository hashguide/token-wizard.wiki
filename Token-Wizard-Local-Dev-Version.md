
For dev purposes you can build and run Token Wizard on your machine.

#### Prerequisites

Nodejs >= v.6.11.4

##### For Windows users:

```
npm install --global --production windows-build-tools
npm install --global node-gyp
```

restart CMD and run it `As Administrator`

#### Getting started

For Windows:

```
git clone https://github.com/poanetwork/token-wizard.git wiz
cd wiz
git submodule update --init --recursive --remote
npm install
npm run startWin
```


Others (macOS, Linux):

```
git clone https://github.com/poanetwork/token-wizard.git wiz
cd wiz
git submodule update --init --recursive --remote
npm install
npm start
```

Go to [localhost:3000](http://localhost:3000) and look around the app!
