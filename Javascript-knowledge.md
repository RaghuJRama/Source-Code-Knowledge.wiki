## Check all characters are numeric in String

* Not starting with 0

``` javascript
function isAllCharactersAreNumeric(value) {
	return /^[1-9]\d*$/.test(value);
}
````

## Remove a property from an object

``` javascript
delete users[i].isAdmin
````