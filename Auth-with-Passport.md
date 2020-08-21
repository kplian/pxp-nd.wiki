## Passport
Passport is Express-compatible authentication middleware for Node.js. Passport's sole purpose is to authenticate requests, which it does through an extensible set of plugins known as strategies. Passport does not mount routes or assume any particular database schema, which maximizes flexibility and allows application-level decisions to be made by the developer.
For more information visit the [official Passport website.](http://www.passportjs.org)

## How use Passport?
### Install

```
$ npm install passport
```
Passport initialization should be done in your main app file. But previously, an <b>authentication strategy</b> must be configured. Below is the configuration for a <b>Local authentication.</b>

### Passport Strategy Local
Passport uses what are termed strategies to authenticate requests. Strategies range from verifying a username and password. Strategies, and their configuration, are supplied via the use() function.

#### 1. Install passport Local
 ```
$ npm install passport-local
```
#### 2. Configure Passport Local Strategy



