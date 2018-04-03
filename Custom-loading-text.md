```js
          //Custom loading
          if (text.includes("Downloading data...")) {
            var res = text.match(/([0-9]+)\/([0-9]+)/)
            var loaded = Math.round((parseInt(res[1])/parseInt(res[2]))*100)
            statusElement.innerHTML = 'Loading '+loaded+'%';       
          } else {
            statusElement.innerHTML = text;
          }
```