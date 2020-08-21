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
Create a file config `src/lib/auth/passport-local.js`, a complete example configuration is shown below:
```javascript
const passport = require('passport');
const LocalStrategy = require('passport-local').Strategy;

// Object fot connect to database
const pool = require('../PgPool');
const validPassword = require('./passwordUtils').validPassword;

const customFields = {
    usernameField: 'username',
    passwordField: 'password'
};

const verifyCallback = (username, password, done) => {
    pool.query('select * from pxp."user1" where username=$1', [username])
        .then(({ rows }) => {
            const user = rows[0];

            if (!user) { return done(null, false) }

            const isValid = validPassword(password, user.hash, user.salt);

            if (isValid) {
                return done(null, user);
            } else {
                return done(null, false);
            }
        })
        .catch((err) => {
            console.log('err', err);
            done(err);
        });
}

const strategy = new LocalStrategy(customFields, verifyCallback);

passport.use(strategy);

passport.serializeUser((user, done) => {
    done(null, user.id);
});

passport.deserializeUser((userId, done) => {
    pool.query('select * from pxp."user1" where id=$1', [userId])
        .then(({ rows }) => {
            const user = rows[0];
            done(null, user);
        })
        .catch(err => done(err))
});
```


