Thanks to @chrmod for this in #144:

```javascript
function loadDatomish() {
  var global = {
    datomish: null,
    require: function (moduleName) {
      var module;
      switch (moduleName) {
        case 'chrome':
          module = {
            Components,
          };
          break;
        case 'sdk/timers':
          module = {
            setTimeout,
          }
          break;
      }
      return module;
    }
  };
  Services.scriptloader.loadSubScript("path-to/datomish.js", global);
  return global.datomish;
}
```