# Entity

## Static Methods
- async insert(entity)
- async remove(entity)
- async find(expresion)
- async findOne(expression)
- async findById(expression)

## Instance Methods
- select(...fields) - Creates new Object and copy selected fields
- async save() - Will save tracked changes

## Example
```javascript
const $um = require("unimapperjs");
const MySqlAdapter = require(...);
const type = $um.type;
const domain = $um.createDomain(MySqlAdapter, "mysql://test:test@localhost/test");

/**
 * Define User entity
 * @class User
 * @extends UniMapperEntity
 */
const User = domain.createEntity("User", {
	name: type.string.length(100),
	email: type.string.length(100).unique(),
	password: type.string.length(40),
	created: type.date.now(),
	deleted: type.boolean.default(false),
	income: type.number.decimals(2).default(0)
});

(async function() {
    var user = new User({
        name: "Jane",
        email: "jane@smith.com",
        password: "68d79gds4fv5sd4g645fgad6fg4"
    };

    await User.insert(user);
    console.log("Insert ID:", user.id);

    user.name = "Kate";
    await user.save(); // Will create "update User SET name = 'Kate' where id = ...;" Only changed properties are sent

})().catch(function(err) {
    console.error(err);
}).then(function() {
    domain.dispose(); // End connection pool before exiting script
);
```