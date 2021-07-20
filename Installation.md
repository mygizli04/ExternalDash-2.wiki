## Clone the repo
1. Go to [the repository page](https://github.com/mygizli04/ExternalDash-2).
2. Click the green "Code" button.
3. Choose your preferred way of downloading the repo. (If unsure, click "Download ZIP" and unzip it somewhere.)

## Install node.js
https://nodejs.org/en/

## Install dependencies
1. Open terminal/cmd
2. Navigate to the correct directory. (type "cd" and drag the folder into the window, then press enter)

ExternalDash 2 offers an optional username/password based authentication which can log you into minehut without any additional software/service/effort. This requires [puppeteer](https://github.com/puppeteer/puppeteer) which takes more storage space and slows down installation. You can choose not to install this package, but you will lose the ability to login with a username/password.

If you would not like username/password auth:
<code>npm install --no-optional</code>

If you would like username/password auth: <code> npm install </code>

## Profit
<code> npm start </code>