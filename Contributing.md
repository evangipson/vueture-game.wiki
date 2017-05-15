Thank you for your interest in contributing to Vueture! You can [contribute code](/evangipson/vueture-game/wiki/contributing#code), and [contribute ideas](/evangipson/vueture-game/wiki/contributing#ideas)!

# Code

This section assumes you've read and understood the [Vueture local setup page](/evangipson/vueture-game/wiki/setup).

If you don't feel like reading that, you could just let me know about any issues you have by looking at the [issues with vueture](https://github.com/evangipson/vueture-game/issues), and creating a pull request containing your code so it can be reviewed be merged into the source! As a note, I will run all new javascript through [JSHint](http://jshint.com/) before merging into master.

If you'd like to avoid some time in peer review in your pull request, just follow these guidelines!

### Code Style Guidelines

#### Vue
- When writing an interactive database item, you're going to need to handle binding yourself (because I'm not using vuefire because I'm difficult), like so:
```html
...
<div>{{foo}}</div>
...
<script>
// We need our database for the firebaseInterface
import database from "../js/db";

export default {
    /* We can run the firebase stuff when the component gets "mounted"
     * in the vue lifecycle:
     * https://vuejs.org/v2/guide/instance.html#Instance-Lifecycle-Hooks */
    mounted: function() {
        /* Cast our instance of "this" to a scope that
         * firebase can understand. */
        var vm = this;
        database.firebaseInterface.db.ref("foo").on("value", function(snapshot) {
            vm.foo = snapshot.val();
        });
    },
    data() {
        return {
            // We'll fill this when the component is mounted
            foo: '',
        }
    }
  }
</script>
```

## Versioning
vueture is maintained using a 3-digit versioning system, represented by:
```
[Major Version].[Minor Version].[Update]
```
For instance, the first stable build of vueture will be 1.0.0.

## Authors
* **Evan Gipson** - *[Evan's Website](https://evangipson.com/)*
* **Aaron Case** - *[Aaron's GitHub](https://github.com/aacase)*

# Ideas
This section soon to come! List some files here that people can list data in without knowing how to read code. Business names, business types, employee types, etc.