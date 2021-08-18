A Passport strategy for authenticating with a JSON Web Token.

### 1. Install
```javascript
$ npm install passport-jwt
```

### 2. Configure
Create file `src/lib/auth/passport-jwt.js`, with this configuration:
```javascript
const JwtStrategy = require('passport-jwt').Strategy
const ExtractJwt = require('passport-jwt').ExtractJwt;
const pool = require('../PgPool');

// At a minimum, you must pass the `jwtFromRequest` and `secretOrKey` properties
const options = {
    jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
    secretOrKey: process.env.SECRET, // secrect password string
    algorithms: ['RS256']
};

// app.js will pass the global passport object here, and this function will configure it
module.exports = (passport) => {
    // The JWT payload is passed into the verify callback
    passport.use(new JwtStrategy(options, function (jwt_payload, done) {
        // We will assign the `sub` property on the JWT to the database ID of user
        pool.query('select * from pxp."user1" where id=$1', [jwt_payload.sub])
            .then(({ rows }) => {
                const user = rows[0];
                if (user) {
                    done(null, user);
                } else {
                    return done(null, false);
                }
            })
            .catch(err => done(err, false));
    }));
}
```