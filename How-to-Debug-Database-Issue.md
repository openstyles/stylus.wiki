Find out which database is activated
------------------------------------

For historical reason, Stylus uses two databases to store your data. When one is down, it switches to the other one automatically. When this happens, you will find that all your styles disappeared.

1. Open the style manager
2. Open the devtool by pressing <kbd>F12</kbd>
3. Switch to the `Console` tab
4. Copy-paste following commands and press <kbd>Enter</kbd> (Chrome or Firefox 64+):

    ```js
    console.log(
      localStorage.dbInChromeStorage,
      await chromeLocal.get(["dbInChromeStorage", "dbInChromeStorageReason"])
    );
    ```
  
5. If it says `true` then you are using `chromeStorageDB`, it may also come with a reason.

    If it says `false` then you are using `indexedDB`.

Check the content of indexedDB (Chrome)
---------------------------------------

1. Open the style manager
2. Open the devtool console by pressing <kbd>F12</kbd>
3. Switch to the `Application` tab
4. At the left panel, expand `IndexedDB` > `stylish` > `styles`

If the database contains data:  
![image](https://user-images.githubusercontent.com/1324510/82186647-c49dd200-991d-11ea-88ec-10b0e65ae9df.png)

Check the content of indexedDB (Firefox)
----------------------------------------

1. Open the style manager
2. Open the storage panel by pressing <kbd>Shift></kbd> + <kbd>F9</kbd>
3. At the left panel, expand `Indexed DB` > `moz-extension://...` > `stylish (default)` > `styles`

If the database contains data:  
![image](https://user-images.githubusercontent.com/1324510/82186992-4f7ecc80-991e-11ea-904f-1722ec4db73c.png)

Check the content of chromeStorageDB
------------------------------------

1. Open the style manager
2. Open the devtool console by pressing <kbd>F12</kbd>
3. Switch to the `Console` tab
4. Copy-paste the following command and press <kbd>Enter</kbd>:

    ```js
    (async () => {
      const result = await chromeLocal.get();
      const output = [];
      for (const key in result) {
        if (key.startsWith("style-")) {
          output.push(result[key]);
        }
      }
      console.log(output);
    })();
    ```
If the database contains data:  
![image](https://user-images.githubusercontent.com/1324510/82188618-b604ea00-9920-11ea-9c0f-cfa13bda96dd.png)

Switch the database
-------------------

Sometimes your data are still there but you can't see them because the wrong database is activated. In this case, you just have to switch the database.

1. Open the style manager
2. Open the devtool by pressing <kbd>F12</kbd>
3. Switch to the `Console` tab
4. Copy-paste the command and press <kbd>Enter</kbd>:

    * Switch to IndexedDB:
    
      ```js
      localStorage.dbInChromeStorage = "false";
      await chromeLocal.set({
        "dbInChromeStorage": false
      });
      ```
      
    * Switch to chromeStorageDB:

      ```js
      localStorage.dbInChromeStorage = "true";
      await chromeLocal.set({
        "dbInChromeStorage": true,
        "dbInChromeStorageReason": "switched manually"
      });
      ```

5. Restart the browser
